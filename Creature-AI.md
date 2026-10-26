# Creature AI

Alpha 10 (client 36731). What the client expects from the server so that creatures move, notice
players and attack. The server decides everything; the client only plays what it receives.

## Status in the emulator

Every creature with a `clientenemyaicomponent` runs a server-side brain, driven only by the data
below (`Tools/maps/make_creature_ai.py` → `Data/CreatureAi.txt`). Tested in the zoo: the
skitterling notices the player, runs to them and bites (125 damage on an unarmoured player);
chickens flee when hit.

| Step | What the server does |
|---|---|
| Notice | A player within `AggroCloseRangeDistance` inside `AggroCloseRangeAngle`, or within `AggroSeenDistance` inside `AggroSeenMinAngle`, angles centred on the creature's yaw. The reaction is the relationship description's `OnCloseRange` or `OnSight`. |
| Hit | The `OnHit` reaction, and the target is kept for `HuntTimeAfterHitInSeconds`. |
| Keep target | While inside `AggroSeenDistance` or the hunt time. |
| Alert | On noticing a player as Aggressive, an ability tagged `EmoteAlert` plays first, for the `AIAnimStates` `AlertTime` of the capability's `AnimState`. |
| Aggressive | The attack is chosen by the fighting ability's selection table ([Ability selection](#ability-selection)): when an attack is ready the creature picks one ability from the selected pool at random, then runs to its reach (3D distance) and uses it. Next attack after `NextAttackMinTime` to `NextAttackMaxTime`. |
| Taunt | When the target cannot be reached (behaviour Taunt) the creature stands and faces it and makes one taunt: an ability of the pool that reaches (for example `Launch_Rock`), otherwise an `EmoteTaunt` ability for the anim state's `TauntTime`. When the taunt ends it ignores that player for `IgnoreAfterTauntTime` (persistence trait; 5 s for the bandit, 10 s for the skitterling): it drops the target, plays `EmoteLost`, does not see or hear that player, and takes it again only when hit or after the time. |
| Combat idle | Once per wait for the next attack, standing within reach, an `EmoteCombatIdle` ability; the next attack cuts it (it is sent with the remaining wait as its time). |
| Lost | When the target is dropped, an `EmoteLost` ability plays (`LostTime`, or the ability's own time when it is 0). |
| Victory | When the target player dies, an `EmoteVictory` ability plays and the target is dropped. |
| Scared | Run away from the target at `RunSpeed`. |
| Hearing | Players make sensory events: footsteps from their `characterstateid` (Walk → WalkingFootsteps, Run → RunningFootsteps, Sprint → SprintingFootsteps, Swim), Attack (an action list with an attack), Dig, Build (block or device placed), Land. `GlobalConstants.SensoryEventLoudness` gives each event's loudness; the hearing trait gives the range per loudness (`Awake1QuietRange` 4, `Awake2NormalRange` 8, `Awake3LoudRange` 20 for the skitterling). An event in the `OnHearing` event list within range triggers the `OnHearing` reaction. |
| Movement type | Chasing uses the movement trait's `ToAttack` type when an attack is ready and `ToTarget` otherwise (Walk, Run or Sprint speed; Run when the trait has no such state). |
| Back off | Creatures whose movement trait has `BackOffAfterAttack` (bears, wolves, some bipeds) move away after a melee attack, turned by `MinAngleOffset` to `MaxAngleOffset` to a random side, until `NearRangeMin` or the next attack. `LookAtTarget` keeps them facing the target. |
| Low health | Below `RunFromTargetHealthThreshold` × max health a creature with a target flees (chickens 0.9). |
| Sleep | Without a target, a creature whose time slot's sleep trait `CanSleep` falls asleep after `MinTimeIdleToSleepInSeconds` to `Max…` and sleeps `MinTimeToSleepInSeconds` to `Max…` (mental state Sleep). The slot is `TimeSegmentDefault`, or a `TimeSegment` covering the time of day (`StartTime` 0.75 to `EndTime` 0.25 is night). It wakes on timeout, a player within `WakeFromSleepDistance`, a hit, or a sound within the `Sleep*Range`. Asleep it does not see. Tested: a zoo chicken slept 5 minutes. Creatures given a mental state by the map never sleep (they still wander). |
| Wander | Without a target, awake, a creature waits `MinTimeToIdleInSeconds` to `Max…` of its time slot's restlessness trait (`Default_Restlessness`, 3 to 16 s), then walks at `WalkSpeed` to a random point within `MaxDistanceFromSpawnPosition` of its spawn point. |
| Home range | A creature with a target further than `HomeRange` from its spawn point drops the target and returns at its `ToTarget` speed until within `MaxDistanceFromSpawnPosition`. |
| Friendly, Ignore | Nothing. |
| Movement | Position and yaw on `smoothedtransformcomponent`. The ground is the first solid voxel below the creature (searched from `JumpHeight` above it when stepping); a step higher than `JumpHeight` stops it. Above empty space it falls at 20 m/s² (the player's measured fall acceleration) and acts only after landing. `inputmovementdirection`/`inputmovementspeed` and `characterstateid` (Run 4, Idle 0) are synced as well. |
| Attack | [EntityPerformedAbility](Client-RPCs#77-entityperformedability) to all players (see below). The hit is checked at charge + `BeginFactor` × active time: the target must be within reach. |
| Damage | `GlobalConstantsCombat.CreatureVersusPlayerDamage` at creature WeaponLevel + action WeaponLevelModifier − player armour. |

Only bipeds (40 ability sets) have alert, lost and victory emotes. Tested with
`Forest_Human_Fighter_0`: alert, two sword attacks, lost after the player ran away.

In the game, creatures come from spawners (`TerrainSpawnerMax2` to `4`, `GenericFeatureSpawner`
and others) whose GeoData `SpawnParams` hold `HomeRange` (20 for the terrain spawners) and
`MaxDistanceFromSpawnPosition` (5). The emulator places creatures one by one from the map, so
each map entity names its spawn params (`spawnParams`, default `GenericFeatureSpawner`) and the
spawn point stands in for the spawner. Reading `MaxDistanceFromSpawnPosition` as the wander
radius and `HomeRange` as the chase limit is the emulator's interpretation of the names; the
original server code is not available. The flock zones (`CanWalkaboutInFlockZone` is false for
`Default_Restlessness`) do not exist on emulator maps.

Times: action `UseTime*` × creature `UseTime*` × `UseTime_Default`. Reach: action `Reach` ×
creature `Reach` (skitterling bite 0.8 × 2.2 = 1.76).

Relationship to a player: the table's row with `BlueprintName` `Player`, else its row with no
blueprint and no entity types, following `BaseTable`. Of the 689 creatures, 657 are
FightOnSight-like (Aggressive on sight and close range).

Not implemented: near/far range zones, squads (`SquadAttackScoring`, `SquadLeaderValues`), dodging (`DodgeProbability`), broadcasts (`EmoteBroadcast`, `BroadcastTime`, `BroadcastDelay`), summoning, teleporting, immobilising, blocking, player knockback from creature hits, homing projectiles, `InstantResponseToHearingEventList`.
Whether the creature animates from `inputmovement*` or from the position updates is not yet
known.

## Performers

An entity's ActionComponent keeps its performers in a sorted map (keys at `+0x40`, values at
`+0x54`, lookup `FUN_00B4CAB0`, insert `FUN_00B4C2F0`). The performer constructor
`FUN_00C72C50` takes the key; RPC 77 names the performer by that key in the first optional u32 of
the action context. Keys are `CalculateHash` of a name:

| Created in | Name | Key |
|---|---|---|
| `FUN_00B4BB50` (ActionComponent setup) | `Default Performer` | `0x29485EFC` |
| `FUN_00CEF9B0` | `Projectile Performer` | `0xC370169B` |
| `FUN_00D19550` (equip location) | `%s Equip Location Performer` | LeftHand `0x159EA33C`, RightHand `0x61E66FB0`, Legs `0x3C15640D` |

Location names come from the table at `0x0140C63C`: LeftHand, RightHand, Head, Torso, Legs,
Arms, Special, Backpack. The player's sword and dagger swings use the hand performers, its kick
the Legs one. Creatures use `Default Performer`.

For a creature attack the server sends: entity = the creature, item = 0, performer = Default
Performer, properties = CRC of the action's PhysicalProperties, position and direction of the
creature towards its target, power 32, target flag 1 with zeros, action = CRC of the
EquippedAction name, the bit 1, slot 0. The client plays the attack animation.

The client ignores RPC 77 while the performer is still busy (`FUN_00C73780`).

## Data

Every creature's `clientenemyaicomponent` names its `EnemyAIComponentData` through
`constantdata` (for example `wolf_fighter`). From there:

| GeoData | Field | Meaning |
|---|---|---|
| `EnemyAIComponentData` | `AICapabilities`, `EntityTypes`, `RelationshipTable` | the creature's AI profile |
| `AICapabilities` | `AIFightingAbility`, `AwarenessTrait`, `AIHearingTrait`, `AIPersistenceTrait`, `MovementTrait`, `AvoidanceRange`, `TerritorialType`, `TimeSegmentDefault` | traits |
| `AIAwarenessTraits` | `AggroSeenDistance`, `AggroSeenMinAngle`, `AggroCloseRangeDistance`, `AggroCloseRangeAngle`, `WakeFromSleepDistance` | when a player is noticed |
| `AIHearingTraits` | quiet, normal and loud ranges, awake and asleep | |
| `AIPersistenceTraits` | `HuntTimeAfterHitInSeconds`, `IgnoreAfterLostTime`, taunt values | how long a target is chased |
| `AIFightingAbilities` | `AbilitySelectionTable`, `AttackTime` (next attack 1.5 to 3 s and others), near and far range zones, `DodgeProbability`, `IsRangedFighter`, squad values | how it fights |
| `AbilitySelectionTable` → `AbilitySelectionList` | rules: a condition (`Condition_AiInMeleeRange`, `Condition_AiIsInMeleeBehaviour` and others) selects actions by tag (`ActionMelee`, `ActionSwipe`, `ActionProjectile`, `ActionKick`) | which attack |
| `Abilities` | the entity's `defaultactions` (for example `abilities_wolf`) lists its EquippedActions (`Ai_Bear_Claw`, `Ai_Bear_Swipe`) | the attacks it has |

Example, `Forest_Skitterling_Fighter_0`: `Skitterling` → `Ai_Beast_Spider`; awareness
`Awareness_Prey` (seen within 12, angle 270, close range 2); persistence 15 s after a hit;
fighting `FightingSkill_Spider` (next attack 1.5 to 3 s, near zone 4 to 7, far zone 7 to 10),
selection table `Beast_withMelee` → list `HasMeleeAttacks` while
`Condition_AiCanPathToTarget` holds.

## Ability selection

Each `AIFightingAbilities` row names an `AbilitySelectionTable` (28 tables; for example
`Biped_Fighter`, `Beast_withMelee`, `Beast_withMeleeAndRanged`). `GlobalConstants.AIAbilityConstants`
names the tag of each ability role: `MeleeAbilityTags` ActionMelee, `RangedAbilityTags`
ActionProjectile, `TauntAbilityTags` EmoteTaunt, `CombatIdleAbilityTags` EmoteCombatIdle,
`AlertAbilityTags` EmoteAlert, `LostAbilityTags` EmoteLost, `VictoryAbilityTags` EmoteVictory,
`BroadcastAbilityTags` EmoteBroadcast, `BlockAbilityTags` ActionBlock, `ShieldBreakerAbilityTags`
ActionShieldBreaker, `SpawnAbilityTags` ActionSpawn, ActionSpawn_Attack, ActionSpawn_Defence,
`TeleportAbilityTags` ActionTeleport, `ImmobiliseAbilityTags` ActionImmobilise.

**Table.** `AbilityTableSelectionRule[]`: `{AbilitySelectionList, Condition {Condition, Invert}}`.

**List.** `AbilitySelectionRule[]`: `{ActionTagList, Condition {Condition, Invert}, SelectIfTrue,
Frequency}` (Frequency is 0 or 1 in 36731).

Example, `Biped_Fighter` (the forest bandit):

| Table rule | List | List rules |
|---|---|---|
| `Condition_AiCanPathToTarget` | `HasMeleeAttacks` | ActionMelee if `Condition_AiIsInMeleeBehaviour`; ActionMelee if `Condition_AiHasMeleeActionInRange`; ActionProjectile if `Condition_AiIsInRangedBehaviour` |
| `Condition_AiHasProjectileActionInRange` | `HasRangedAttack` | ActionProjectile, ActionMelee if `Condition_AiIsInMeleeBehaviour`; ActionProjectile if `Condition_AlwaysTrue` |

The conditions are ordinary `Conditions` rows with AI tests:

| Test | Arguments | Meaning |
|---|---|---|
| `Ai_IsInBehaviour` | `Behaviour`: Melee, Ranged, Taunt, CloseRange, SensoryEventResponse, Immobilise, Teleport, Spawn | the creature's current behaviour |
| `Ai_HasActionInRange` | `ActionTagList` | one of its abilities with one of the tags reaches the target |
| `Ai_CanPathToTarget` | | the creature can walk to the target |
| `Ai_IsEntityUsingAbilityTag` | `ActionTagList`, `EntityType` TargetEntity | the target is using an ability with one of the tags (attacking, or ActionBlock) |
| `Ai_HasImmobilisedPlayer` | | |
| `Ai_HasEnoughSpawnBudget`, `Ai_TimeSinceLastSummonIs` | | summoning |
| `ConditionAndList`, `ConditionOrList` | references with `Invert` | for example `Condition_AiShouldUseRanged` = Ranged or Taunt behaviour, or (not `Condition_AiCanPathToTarget` and `Condition_AiHasAnyActionInRange`) |
| `Constant` | `True` | `Condition_AlwaysTrue` |

The selection runs on the server; the client only receives the chosen action
([77](Client-RPCs#77-entityperformedability)). How the original server applied the tables is not
known, so these rules are the emulator's:

1. **Pool.** For each table rule whose condition holds, in order, take its list; for each list rule
   whose condition result equals `SelectIfTrue`, add every creature ability having **any** of the
   rule's tags. "Any" follows the name `Condition_AiHasAnyActionInRange` (tags ActionProjectile,
   ActionMelee) and is used for selection rules too.
2. **Behaviour.** SensoryEventResponse on the first decision after a sound picked the target;
   Ranged when `IsRangedFighter`; Taunt when the target cannot be reached; Melee otherwise.
   "Cannot be reached": a step on the way is higher than `JumpHeight`, or a melee ability reaches
   the target horizontally but not in 3D (the target stands above). CloseRange, Immobilise,
   Teleport and Spawn are never set.
3. **Target state.** `Ai_IsEntityUsingAbilityTag` is false: the server does not track yet what the
   player is using.
4. **Choice.** When an attack is ready, one ability of the pool is planned at random and kept until
   used; a planned ability out of reach makes the creature run to it. A bandit with two swords and
   `Launch_Rock` (reach 12) in its pool therefore sometimes throws from range and sometimes runs in.
   Abilities without ActionMelee or ActionProjectile (emotes such as `Howl`) count as in reach.
5. Unsupported tests are false.

Data: `selectiontable`, `selectionlist` and `condition` lines in `Data/CreatureAi.txt`, and the
creature fields `selection`, `ranged` (`IsRangedFighter`), `taunt` (`AIAnimStates.TauntTime`) and
`ignoretaunt` (`AIPersistenceTraits.IgnoreAfterTauntTime`).

## RPCs for creature actions

The client registers handlers for these (see [RPC Ordinals](RPC-Ordinals#client-handlers)).
All of them need net `+0x1C` bits 5 and 6 and look the entity up, then its ActionComponent.

| RPC | Handler | Effect |
|---|---|---|
| 77 EntityPerformedAbility | `FUN_007D1430` | the entity performs an action: action context (position, direction, target), the action looked up by the optional u32 (`FUN_007D8540`), started through `FUN_00C67550` |
| 78 EntityStartedSequentialCombo | `FUN_007D1730` | starts a sequential combo (`FUN_007D8620`, `FUN_00B4CBF0`) unless the ActionComponent says no (virtual `+0x44`) |
| 79 SetEntityActionState | `FUN_007D1610` | moves a running action to another state (`FUN_00B46A50`) |
| 80 EntityActionRecovery | `FUN_007D16A0` | recovery for a running action (`FUN_00C740F0`, value × `DAT_0125A69C`) |

The server-to-client payload of 77 (reader `FUN_007F21E0`) has the same fields as the
client's own [EntityPerformedAbility](Client-RPCs#77-entityperformedability): entity, a second
u32 (the handler looks it up as an entity, `FUN_00C73080`), the action context
(`FUN_007E80E0`), an optional u32 (the action), one bit and a value ranged max 8; field meanings
on [Client RPCs](Client-RPCs#77-entityperformedability). Readers of
78, 79 and 80: `FUN_007F2A70`, `FUN_007FEDC0`, `FUN_007F0C60`.

### Fields of 78 to 80

All three start with the entity (full-width u32) and an optional u32 (`FUN_007EA4B0`: one bit, then
a full-width u32 when the bit is set; absent means "none", `DAT_01437418`), the same encoding as
the performer key of [77](Client-RPCs#77-entityperformedability).

| RPC | Fields after the entity | Client effect |
|---|---|---|
| 78 EntityStartedSequentialCombo (`D4`) | optional u32 combo CRC; 1 bit | looks the combo up in the entity's combo map (`FUN_00C833F0`, `FUN_007D8620`) and starts it with the bit (`FUN_00B4CBF0` → `FUN_00D4F380`); skipped while the ActionComponent's virtual `+0x44` returns true |
| 79 SetEntityActionState (`D5`) | optional u32 performer key; phase, ranged max 4 (3 bits) | finds the performer (`FUN_00B4CAB0`); unless the entity is locally controlled (`FUN_00C73780`), the performer already is in that phase or has no action (`+0xC`), sets the phase (`FUN_00B46A50`) |
| 80 EntityActionRecovery (`D6`) | optional u32 performer key; recovery kind, ranged max 3 (2 bits); time, ranged max 0xA00 (12 bits) × 1/256 s (`DAT_0125A69C`), so 0 to 10 s | if the performer has an action, stores the kind at performer `+0xE0` and puts the action into phase Recover for that time (`FUN_00C740F0` → `FUN_00B469D0(3, time)`) |

Phases (enum names at `0x01401948`): 0 Idle, 1 Charge, 2 Active, 3 Recover; 4 is the count.
Entering Active from Charge computes the charge strength (`FUN_00B46790`).

Recovery kind, read by `FUN_00851C60` when it chooses the phase animation (`FUN_00851CE0`,
four phase animations of 0x10 bytes per action):

| Kind | Animation during Recover |
|---|---|
| 0 | the action's normal Recover animation |
| 1 | the action's alternative recover animation (`FUN_00852A40`, table at `+0x10`); the client sets this kind itself when an action is interrupted (`FUN_00C73F50`) |
| 2 | the Idle phase animation |
| 3 | as 0 |

Example, 80 for entity 42 with the default performer `0x29485EFC`, kind 1, 0.5 s (128): bytes
`D6 00 00 00 2A`, then the bits `1`, `0x29485EFC` (32), `01` (2), `000010000000` (12).

The emulator sends none of 78 to 80: a creature attack is one 77 and the client plays the
action's charge, active and recover times itself. When the original server sent them (combo
creatures, a server-side stagger or block) is not known.

## Projectiles

Ranged abilities (`ActionProjectile`) run an AlwaysAction of category `LaunchProjectileAction`
(for example `Launch_Rock`: `Projectile_NPC_Generic_Rock`, `MaxProjectileSpeed` 20,
`GravityFactor` 1.15, inaccuracy 1 to 10 degrees). The projectile is its own entity with
`clientprojectilecomponent` and `movingtransformcomponent`. The selection table decides when a
creature throws: `Biped_Fighter` uses `HasMeleeAttacks` while `Condition_AiCanPathToTarget`
holds and `HasRangedAttack` (projectiles) only when it does not.

`clientprojectilecomponent` (reader `FUN_00CF1340`, SyncData vtable `0x0135621C`, name lookup
`FUN_00B012E0`, registration `FUN_00AF4BC0`):

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | gravity | ranged max 0x10000 (17 bits), `v * 32 + 0x8000` |
| 1 | owningentityid | full-width u32 (`FUN_00BCCF00`) |
| 2 | launcherentityid | full-width u32 |
| 3 | projectilecomponentdata | index into `ProjectileComponentData`, `16 - lzcnt16(count - 1)` bits (`FUN_00CF1150`) |
| 4 | homingprojectilemaxangle | ranged max 0x6400 (15 bits), `v * 32 + 0x3200` (`FUN_007D6510`) |

Encoding note: the ProjectileComponentData ref is written as table index + 1 in a range of
count + 1 (0 is the null ref; `FUN_00CF0650` force-crashes with "Null GeoRef" on 0).

`movingtransformcomponent` (constructor `FUN_00DDF8C0`, SyncData vtable `0x01374B8C`, reader
`FUN_00DDFC40`, binding lookup `FUN_00C99E90`):

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | position | the transform reader (`FUN_00BF88F0`): X 17, Y 15, Z 17 bits |
| 4 | velocity | `FUN_00C4A1D0`: 3 × ranged 0xFFC0, `v * 32 + 0x7FE0` (as resource pickup velocities) |

Indices 1 to 3 (YawDegrees, PitchDegrees, Scale) belong to the transform base
(`FUN_00C9A270`); the projectile blueprints bind only position and velocity.

### In the emulator

When a creature uses an `ActionProjectile` ability (only when it cannot reach its target, see
above), the server creates the projectile entity at the ability's hit time (charge time plus
`BeginFactor` × active time): position = the creature plus the transform offsets
(`OffsetX` sideways, `OffsetY`, `OffsetZ`), direction = towards the target turned by
`OffsetYaw`/`OffsetPitch` and scattered by `MinInaccuracyAngle` to `MaxInaccuracyAngle`, speed
`MaxProjectileSpeed`. The item name and materials (`Data/Materials.txt`) go into
`inventoryitemcomponent` and `materialcompositioncomponent`; without materials the rock is drawn
purple. `gravity` is sent as the `GravityFactor`. The server flies the projectile with
`GravityFactor` × 20 m/s²; it hits a player inside a 1 × 2 × 1 box above the player's position
(aimed at its middle) or a solid voxel, then sends ProjectileImpacted and EntityRemoved. Damage
uses `CreatureVersusPlayerDamage` with the impact PhysicalProperties' `WeaponLevelModifier`.
Lifetime from `ProjectileComponentData.Lifetime`. The box, the aim height and the gravity
meaning are the emulator's assumptions. Tested: the bandit throws stone-coloured rocks that hit for 125.

RPC 286 ProjectileImpacted (handler `FUN_007D25B0`): entity and a position in 1/64 units;
the client calls the projectile's impact (virtual `+0x48`) there.

