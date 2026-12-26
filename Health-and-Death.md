# Health and Death

## Maximum health

The client computes full health itself from the entity's PhysicalProperties `Health`
(Creature_Player 1000). The server does not send health until the first damage. Sending
`syncedfullhpvalues` earlier overrides the client's own value.

## syncedfullhpvalues (sync 150)

Writer `FUN_00BEE960`.

| Field | Bits | Encoding |
|---|---:|---|
| current HP | 15 | ranged max 0x7FFF |
| has second value | 1 | |
| second value | 15 | ranged max 0x7FFF, only when the bit is set |

`isdead` is 1 bit.

## Fall damage

See [EntityLanded](Client-RPCs#entitylanded-40). SafeFallHeight 5, DamagePerVoxel 66. Some blocks scale it, see [Block Properties](Block-Properties#soft-landing).

The server sends [HitOccurred](#hitoccurred-37) and [CombatResult](#combatresult-48) with the player as both source and target, so the damage number shows (an emulator choice, the data does not say how the original did it).

## Regeneration

GlobalConstants: BaseHealthRegenRate 12.5 per second, after HealthRegenPauseTime 7.5 seconds
without damage. The server regenerates and syncs once a second. Worn armour changes the rate: BaseHealthRegenRate has the calculation type `ActionTimesCharPlusEquipment`, so the values of the four pieces are added to 12.5 (heavy pieces are below zero, light ones above), after their perks. A broken piece does not count.

## Respawn

`RespawnDelay` and `AutoRespawn` come from `GameModeProperties[mode].GameplaySettings`. HomeIsland, SocialHub, BuildCompetition, BuildOff, DestinationSelection and GuildIsland wait 5 s; Adventure, BlueprintStudio and EndGame wait 10 s. A server that waits longer than the client leaves the player dead after the death screen has ended, and inputs then break the death cutscene.

With AutoRespawn true the death screen (tick `FUN_008FBB10`) counts down and the client does not send
RequestRespawn (ordinal 142, sender `FUN_00773AA0`). The server revives the player itself after the delay: full health, `isdead` false, and a PlayerSpawned (159) at the spawn point.
The modes with AutoRespawn false (CTF, Fortress, Lair, ShatteredFrontier, SoleSurvivor, Strike, TDM) were meant to respawn through RequestRespawn. In 36731 the client offers no way to send it while it follows another player, so the emulator respawns the player after the delay in every mode and also accepts RequestRespawn. See [PvP: death, spectating and respawn](PvP-and-Game-Queues#death-spectating-and-respawn).

The emulator reads the delay from `Data/GameModes.txt` (`Tools/maps/make_game_modes.py`). While the player is dead it drops SetInputMovement, PerformJump, RunActionList, ExecuteEntityAction and PerformVoxelActions and sets the movement speed to 0 (emulator choice).

Cutscenes open UI screen 0x57 when a sequence with `UseCutsceneUI` starts (`FUN_0095DA20`). No sequence is meant for death.

PlayerSpawned also works as a teleport.

## Spawn point

The Airship entity has a `landingpadcomponent` with `positionoffset` [0, 0, 2],
`yawoffsetdegrees` 0 and `isgenericlandingpad` false. Other landing pads in `Entities.json`:

| Entity | positionoffset | yawoffsetdegrees | isgenericlandingpad |
|---|---|---|---|
| HomeTeleporter | [0, 0, 3] | 0 | false |
| PVP_Post, PVP_Post_Builder | [0, 0, 1] | 180 | false |
| LandingPad, Team2LandingPad | none | 0 | true |

The client only has the component's data descriptors, so the landing logic ran on the server.
The emulator puts players at the airship pad on first login (no saved position), after death,
and after falling below y = −16. The offset is turned by the airship yaw, with forward
(sin yaw, 0, cos yaw), the same convention the server uses for creature facing. The player yaw is
the airship yaw plus `yawoffsetdegrees`. The point is then moved onto the nearest column within
16 voxels that has a solid voxel with two free voxels above it, searching down from 4 voxels
above the pad. Treating the offset as local to the entity is an assumption: PVP_Post's
180° yaw offset only makes sense that way.

## Combat damage

`GlobalConstantsCombat` (reader `FUN_00C56D90`) holds five damage tables plus the strength,
defence and critical hit settings:

| Offset | Field |
|---|---|
| +0x10 | PlayerVersusCreatureDamage |
| +0x24 | CreatureVersusPlayerDamage |
| +0x38 | PlayerVersusPlayerDamage |
| +0x4C | CreatureVersusCreatureDamage |
| +0x60 | VoxelDamage |
| +0x78, +0x7C | StrengthCalculation: StrengthMultiplier 7.2, MinStrength 65 |
| +0x84, +0x88 | DefenceCalculation: ArmourMultiplier 72, MinDefence 37 |
| +0x8C | CriticalHitMultiplier 2 |

`FUN_00C57130(attacker, attackerValue, target, targetValue)` returns
table(attackerValue − targetValue). An entity counts as a player when it has a
PlayerAspectsComponent. The table is PlayerVersusCreature for player on creature,
PlayerVersusPlayer for player on player, CreatureVersusPlayer for creature on player and
CreatureVersusCreature otherwise. Nothing in the client calls it: the server ran this code.

PlayerVersusCreatureDamage: −30 → 0, −20 → 20, −10 → 50, 0 → 142, 10 → 290, 20 → 460, 30 → 600,
40 → 710, 60 → 885, 80 → 975, 100 → 1000.

`FUN_007930A0` turns stats into the numbers the UI shows: WeaponLevel (0x2E) and
WeaponLevelModifier (0x2F) as 7.2 × x + 65, ArmourLevel (0x30) and ArmourLevelModifier (0x31) as
72 × x + 37. All four stats are ActionPlusCharPlusEquipment.

The emulator uses the attacker's WeaponLevel + WeaponLevelModifier and the target's ArmourLevel
\+ ArmourLevelModifier as the two values. That choice is an assumption, since the client never
calls the function. Each value is the sum over the character's PhysicalProperties, the weapon in
use, and the armour in the Head, Torso, Legs and Arms slots (`Data/CombatStats.txt`, written by
`Tools/maps/make_combat_stats.py`). The zoo creatures and the Royalist sword are all at level 0,
so a sword hit does 142 damage: 2 hits for a chicken (Health 150), 4 for a skitterling (500).
The Royalist dagger has WeaponLevelModifier −1.5 and does 128.

Item perks. An item's stats are its PhysicalProperties after the perks in its `PerkEntries`. For
armour the PhysicalProperties hold only the class modifiers; the armour level itself comes from
the tier perk. `Data/ItemCombatStats.json` holds every item's own stats and the StatChange
effects of its perks with their condition trees, and `ItemCombatStatTable` evaluates them for each
hit. The random perks of an item go into the same calculation, see [Perks](Perks#random-perks-of-an-item).

| Condition test | Evaluated against |
|---|---|
| `GameModeIs` | the game mode of the world |
| `BiomeIs` | the biome in the map spec (`Desert`, `Forest`, `Jungle`, `Mountain`; Arctic is `Mountain`) |
| `EntityHasTag`, `EntityType` SourceEntity | `taglist` of the attacker |
| `EntityHasTag`, `EntityType` TargetEntity | `taglist` of the entity that is hit |
| `PlayersNearby` | `numberofnearbyplayers` of the wearer |
| `CompareValue` of the HealthFraction | the health of the wearer, also for armour (the text says "Defence when low on health") |
| `ConditionOrList`, `ConditionAndList` | the nested references, each with its own Invert |

Changes are applied in the order Add, Multiply, Override. Weapon biome perks carry
`ApplyToCharacterFinalStat`: they multiply the sum of character, equipment and action, separately
for WeaponLevel and WeaponLevelModifier. The item tooltip shows the strength without them (a tier
1 sword, WeaponLevel 10, shows 137 = 7.2 × 10 + 65).

| Perk | Adventure or EndGame | Other modes (home island, hub) |
|---|---|---|
| `Perk_ArmourTier_0` | ArmourLevel +0.25 | nothing |
| `Perk_ArmourTier_1` to `_4` | ArmourLevel +2.5, +5, +7.5, +10 | ArmourLevel +1.25 (`PerkEffect_Armour_ArmourLevel_UGC`) |
| `Perk_ArmourBiome_None` | ArmourLevel × 0.2 | ArmourLevel × 0.2 |
| `Perk_ArmourBiome_<Biome>_tN` | × 0.2, and × 5 more (so × 1) when `Condition_Adventure<Biome>Armour` holds | nothing |

`Condition_Adventure<Biome>Armour` and `...Weapon` do not look at the world alone. They hold when
the enemy has the tag `NativeTo<Biome>`, or when the world has that biome and the enemy is
`Rawbone` or `Spittingplant`. So forest armour is weak against an arctic wolf even in a forest,
and it works against a forest creature anywhere in an adventure.

On a home island the starter `Armour_Explorer_Generic_Medium_1` set therefore gives armour 0, as
in the original data, and every biome armour piece of tier 1 or higher gives 1.25 plus its class
modifier (heavy torso +1.4, light torso −0.76).

Seen in game in a forest adventure, bitten by `Forest_Skitterling_Fighter_0` (level −8.7), four
pieces each:

| Set | Armour | Damage |
|---|---:|---:|
| none | 0 | 86 |
| `Armour_Forest_Royalist_Heavy_1` | 13.5 | 68 |
| `Armour_Arctic_Exile_Heavy_1` | 2.7 | 79 |

`Weapon_Forest_Royalist_Sword_1` with heavy tier 4 armour hit forest creatures with 11.6. `Weapon_Arctic_Exile_Sword_1` with tier 1 heavy armour hit a forest skitterling with 2.02.

**Defence shown in the item tooltip.** The tooltip shows 72 × ArmourLevel + 37 for each piece,
using the game mode from [MapDefinition](Connection#mapdefinition-8):

- Starter armour sent as Adventure showed 40.6, that is 72 × (0.25 × 0.2) + 37.
- On a home island it should show 37 (ArmourLevel 0); not yet checked in game.

The Speed line is the class perk's RunSpeed change (torso −0.2, other pieces −0.1). The client
moves the player itself, so the server does not need it.

Creature levels (emulator interpretation). A creature's strength is its CreatureLevel (0x32) +
CreatureLevelModifier (0x33) after its inherent perks: `perk_creature_level_N` adds CreatureLevel
(0 for level 0, 40 for level 4 together with DisplayLevel 40 and Health × 1.9), and the threat
perks add CreatureLevelModifier (`perk_creaturethreat01` −8.7, `08` +3.1, `09` +5.1). Attack
actions carry their own CreatureLevelModifier (`Ai_Bear_Claw` +0.5, `Ai_Bear_Swipe` −0.5,
`Ai_RawboneExplode` +5) and so do projectile impact PhysicalProperties. The emulator uses:

- creature on player: creature WeaponLevel + WeaponLevelModifier + CreatureLevel +
  CreatureLevelModifier (entity and action, or the projectile impact) − player armour;
- player on creature: player weapon level − (creature armour + creature level);
- creature on creature: attacker as above − (victim armour + victim level).

Without the creature level every creature hit 125 (table input 0). With it a skitterling fighter
(−8.7) does 86 and `Rawbone_Summoner_4` (43.1) hits the table's top value, 1050. The level columns
are the last column of `Data/CombatStats.txt` and of `Data/ActionStats.txt`, and `impactcreature`
of the projectile rows. Tested in game with the skitterling fighter.

Damage only comes from the entity actions of the action list in the RunActionList (see
[RunActionList](Client-RPCs#29-runactionlist)), from `Data/ActionListAttacks.txt`, written by
`Tools/maps/make_action_list_attacks.py`. Each AttackAction with ForceZeroDamage (Kick,
PropAttack_SpringTrap_NoDamage) does 0. With OverrideDamageLUT (Dig_NoCancel,
ProjectileAttack_DartTurret) its own DamageLUT replaces the GlobalConstantsCombat table.
Dig_NoCancel's table is −20 → 0, 0 → 10, 40 → 50.

For an item tagged `DiggingTool`, the client's stats panel (`FUN_00881140`) shows strength from
DigLevel (stat 0x34) in place of WeaponLevel + WeaponLevelModifier. The emulator uses the same
substitution in the damage formula: the sharp rock (DigLevel 5) does 15 per hit with
Dig_NoCancel, Pickaxe 1 (10) 20 and Pickaxe 2 (20) 30.

Creatures get their PhysicalProperties `Health` as maximum health, changed by the StatChange
effects of the entity's `inherentperklist` (Add, then Multiply, then Override; the order only
matters when one stat has several kinds). Forest_Skitterling_Fighter_0 has Perk_CreatureScale_075
(Health × 0.5), so its 500 becomes 250, the value the client shows. The threat perks
(Perk_CreatureThreat00..) add CreatureLevelModifier (stat 0x33): −10.9 for the chicken, −8.7 for
the sheep and the skitterling fighter, −6.5 for the spitter. How they enter the damage is above.
After the killing hit the
server sends KillOccurred and removes the creature and its items 5 seconds later (an emulator
choice).

## HitOccurred (37)

Wire id `AB`, reader `FUN_007F6010`, handler `FUN_007D4DC0`. The handler finds the target
entity and passes the hit to one of its components (vtable +0x54).

| Field | Bits | Encoding |
|---|---:|---|
| source entity | 32 | uint32 |
| target entity | 32 | uint32 |
| amount | 15 | ranged max 0x7FFF (`FUN_007D69B0`) |
| kind | 4 | ranged max 9 |
| unknown | 32 | uint32 |
| has extra | 1 | if set, a structure read by `FUN_007E8BA0` follows (`FUN_007E7E70`) |

HitOccurred does not show damage numbers; CombatResult does.

## HealOccurred (38)

Wire id `AC`, reader `FUN_007F5A60`, handler `FUN_007D4E50`. The handler needs net `+0x1C` bit 5,
finds the entity in the second field and calls its HealthComponent's vtable `+0x58` with the
amount as a float, the first field, the kind and the last u32.
Heals show no number: the damage number widget (`FUN_00702CB0`, called only from `FUN_00779750`) is
reached only from the CombatResult handler.

| Field | Bits | Encoding |
|---|---:|---|
| source entity | 32 | uint32 |
| target entity | 32 | uint32 |
| amount | 15 | ranged max 0x7FFF (`FUN_007D69B0`) |
| kind | 4 | ranged max 9 |
| unknown | 32 | uint32 |

## CombatResult (48)

Wire id `B6`, reader `FUN_007EE9C0`, handler `FUN_007D2240`. The payload is one combat result
(reader `FUN_007E8BA0`, field names from `FUN_00804DC0`). The handler plays block effects and
stun, then passes the result to the damage number widget (`FUN_00779750` → `FUN_00702CB0`,
`DamageNumber.%02u`), which shows each entry of DamageValuesList over the victim.

| Field | Bits | Encoding |
|---|---:|---|
| AttackerEntityID | 32 | uint32 |
| AttackWeaponEntityID | 32 | uint32 |
| AttackingItemSpec | varies | [InventoryItemRef](Items#item-reference) |
| Position | 49 | X 17, Y 15, Z 17 bits (`FUN_007D66A0`) |
| Direction | 24 | three values, each ranged max 0x80 storing value + 0x40 (`FUN_007D6590`) |
| IsVoxel | 1 | when clear, the victim entity is used |
| Victim | 32 + varies | uint32 entity, then the defending InventoryItemRef (`FUN_007E8FB0`) |
| Voxel | 8 + 30 + 3 | 8-bit type, position ranged 0x400 / 0xE0 / 0x400 (`FUN_007D6C10`), face ranged max 7 (`FUN_007E90B0`) |
| BlockResult | 3 | ranged max 4. 1 with flag 4 clear is a block: entity event 0x31 and a `Play_block` sound chosen by the weapon's and the shield's resources |
| StunStrength | 6 | ranged max 0x28 (`FUN_007D6290`) |
| Flags | 3 | three bits |
| DamageValuesList | 4 + 30 each | count ranged max 10 (at 10 a bit and a uint32); each entry two values ranged max 0x7FFF: the damage shown, then the blocked damage (`FUN_007E6F40`) |
| AttackerConditionalPerkEffectList | 4+ | count ranged max 10; each a presence bit and a uint32 CRC (`FUN_007E64C0`) |
| VictimConditionalPerkEffectList | 4+ | same |

## KillOccurred (36)

Wire id `AA`, reader `FUN_007F6960`, handler `FUN_007D4D00`.

| Field | Bits | Encoding |
|---|---:|---|
| source entity | 32 | uint32 |
| target entity | 32 | uint32 |
| item | varies | [InventoryItemRef](Items#item-reference) (`FUN_007E9440`) |
| kind | 4 | ranged max 9 |

The EDITzDev code wrote the target before the source in both RPCs.

### Death reasons

`kind` uses the same enum (table `0x01404D50`) as `lastkilledbydamagereason`, binding 5 of the health component (ranged max 9, reader `FUN_00BEF090`). Binding 4, `lastkilledbyid`, is a big-endian u32. The death text comes from `str_ui_strings.xlsx`:

| Value | Reason | Text for the local player | Server source |
|---:|---|---|---|
| 0 | Unspecified | "You died!" (`LOCAL_PLAYER_KILLED_BY_UNKNOWN`) | |
| 1 | Attack | not traced | creature hits |
| 2 | Fell | "You fell too far!" (`LOCAL_PLAYER_FELL_TOO_FAR`) | EntityLanded |
| 3 | Drowned | "You drowned!" (`LOCAL_PLAYER_DROWNED`) | [Water](Water) |
| 4 | TemperatureCold | "You got too cold!" (`LOCAL_PLAYER_KILLED_BY_COLD`) | none yet |
| 5 | TemperatureHot | "You got too hot!" (`LOCAL_PLAYER_KILLED_BY_HEAT`) | [magma](Block-Properties#touch-actions), an emulator choice |
| 6 | Debug | "You were killed by debug!" (`LOCAL_PLAYER_KILLED_BY_DEBUG`) | `!kill` |
| 7 | Item | not traced | none yet |
| 8 | SelfDestruct | not traced | [crumble block](Block-Properties#crumble-block) |

## Knockback and stun

`ApplyImpulse` (87, handler
`FUN_007D17C0`) takes an entity, a vector in 1/64 units and a strength multiplied by 0.25, and adds
the product to the entity's physics velocity (`FUN_00C6ABA0`). For the own player that is the whole push. The handler does the same for
creatures, although the server owns their position, and a creature that leaves the ground needs both:

- The server computes the flight and syncs `position` during it.
- One `ApplyImpulse` with the launch velocity is sent when the flight starts. The client does not place a remote character at the synced
  position: it drives the character's own controller, which has gravity and ground contact, towards a smoothed position (`FUN_00BF1970`,
  smoother `FUN_00DC7D90` and `FUN_00DC7F70`). In frame captures without the impulse, a chicken on a spring stayed on the ground for about
  0.66 s and then jumped up in steps. With it the rise, the arc and the landing are smooth.

A creature that slides (pitch 0) gets no impulse.

The inputs in 36731 GeoData:

- `PhysicalProperties` stats `KnockbackDistance`, `KnockbackStrength`, `KnockbackResistance` on
  creatures, tools, armour and actions. `GlobalConstantsPhysicalProperties` sums them as
  `CharPlusEquipment`, tools only during use. Actions carry values near 1 (`Action_Kick`:
  distance 1.5, strength 2). The player has distance 4, strength 18, resistance 20; the chicken has
  resistance 0.
- `GlobalConstants.Combat.KnockbackFormula`: CurveFactor 1, MaxKnockbackStrength 100.
- `EntityActions[].AttackAction`: `UseKnockbackOffset`, `KnockbackOffsetPitch` (Kick: 20),
  `KnockbackOffsetYaw`, `KnockbackPitchWithActionDirection`.

The client does not contain the server formula that combines them. It does contain the way back from speed to distance:
with the packet's flag set it computes distance = v² / 20 and gives the target `KnockbackRecoveryPerk` for 0.1 to 0.5 s
for 1 to 5 m (`FUN_00C84070`). The emulator therefore uses speed = √(distance × 20), sends direction × 64 and speed × 4, and sets the flag from
the action's `AppliesKnockbackRecoveryPerk`. With pitch 0 a creature slides along the ground.

Players are pushed with ApplyImpulse by creature hits, by projectiles (`ImpactKnockback*`) and by PvP hits. Tested: `Ai_Bear_Swipe` 0.07 m,
`Mace_Heavy_Defender` 0.69 m, `Ai_Bear_Claw` 1.2 m, a blocked hit 1.6 m; the player moved in the client. The PvP push is not tested.

A player in character state Dodge (7) is not hit, unless the attack has `HitDodgingEntities` (kick, super attacks). Not tested in game.

Bombs push away from the impact point and use the bomb's own stats:
[Player projectiles](Creature-AI#player-projectiles).

Player falls in the server logs accelerate at 20 m/s² (per-frame velocity step at 60 Hz, and real
time over a 49 m fall).

Stun comes with CombatResult: `StunStrength` (6 bits, max 40) times 0.25 is applied by the handler
(`FUN_007D2240`) when it reaches 1.0. The strength goes through the `StunTimes` table (`FUN_00B4A6D0`), which gives at most 0.1 s for
strength 3, and the Dazed state is disabled in the data, so a stun is hardly visible. The emulator sends 0.

## Hanging over the void

The character controller update (`FUN_00BF1970`) casts a ray 2.5 voxels down from the character every frame (`FUN_00C1A830` / `FUN_00C1AA70`, length at `0x0124E414`). If the ray hits nothing, the client treats the world below as not loaded and freezes the character. The freeze is not re-checked by the ray. It is lifted only by the controller's override paths, which in practice means player input. The same freeze happens wherever the player digs out the last voxel above empty space.
