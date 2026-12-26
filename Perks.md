# Perks

Perks are timed or conditional effects on an entity: immobilise, slow, bleed, the stun of a power
attack, food buffs. The server owns the list of active perks and sends it in the entity's
`clientperkcomponent`; the client applies the stat changes itself.

## Data (GeoData 36731)

| Table | Rows | Fields |
|---|---:|---|
| `Perks` | 180 | `Effects[].Effect`, `Stackable`, `SaveOnInstanceDisconnect`, `Tags` |
| `PerkEffects` | 379 | `EffectType` StatChange (377), PeriodicAction (1), ActionsOnEvent (1); `Condition`; `Category`; `Type` |
| `EntityActions` with `Category` ApplyPerkAction | 4 | `ApplyPerkAction.PerkEntries[].Value`: `Perk`, `Duration.DurationInSeconds`, `Duration.Condition` |

A StatChange effect has `Stat`, `Operation` (Add, Multiply, Override), `Value` and
`ApplyToCharacterFinalStat`. A PeriodicAction effect names an EquippedAction and
`IntervalSeconds`; the EquippedAction's `OnActiveWindowEntered` entity actions are what happens.

The four ApplyPerkActions:

| Entity action | Perks | Duration |
|---|---|---|
| `Immobilise` | `Perk_Action_Immobilise`, `Perk_Action_Immobilise_Bleed` | 0 s, until `Condition_OnEntityHitOrDeath` |
| `SpitterlingSpit` | `Perk_Action_Slow` | 10 s |
| `StampedeImpact` | `Perk_StampedeImpact` | 20 s |
| `SuperAttack_Stun` | `Perk_Vulnerable_Shield` | 1 s |

`Perk_Action_Immobilise` multiplies RunSpeed, SprintSpeed, SwimSpeed, WalkSpeed, RotationSpeed,
JumpHeight, DodgeDistance, DodgeSpeed and the four UseTime stats by 0.
`Perk_Action_Immobilise_Bleed` has one PeriodicAction: every 1 s the EquippedAction
`PerkEffect_Immobilise_Bleed` runs the entity action `Immobilise_Bleed`, an AlterHPAction of
30 HP, Negative.

`Condition_OnEntityHitOrDeath` is a ConditionOrList of `Condition_OnEntityDeath` (test
EventType, `EventTypeEnum` Death, SourceEntity) and `Condition_OnEntityHit` (EventType, Hit,
`NumOfHits` 2, SourceEntity).

Perks reach a target through the `OnImpactActions.EntityActions` of a projectile
(`ProjectileComponentData`). `Projectile_Immobilise` (Rawbone summoner level 4, action
`Launch_ImmobiliseAttack`) runs `ProjectileAttack` then `Immobilise`; the spitterling spit runs
`SpitterlingSpit` before `ProjectileAttack` in one of its two projectiles and after it in the other.

## clientperkcomponent

Binding lookup `FUN_00AEAAC0`, reader `FUN_00C86340` (switch on the binding index, flags at
component `-0xB0`).

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | additionalperklist | `List<PerkData, 10>`, reader `FUN_00C865E0` (below) |
| 1 | inherentperklist | `List<CRCValue, 10>` (`FUN_007E64C0`): count ranged max 10 with escape, per entry a presence bit and a u32 CRC |
| 2 | initialisedvariableperks | 1 bit |
| 3 | numberofnearbyplayers | full-width u32 (`FUN_00BCCF00`) |

740 entity types in `Entities.json` have the component, the player and creatures among them.

### additionalperklist

Count (`FUN_007D71D0`): ranged max 10 (4 bits); when it is 10, one bit, and when that bit is set a
full-width u32 with the real count. Then each `PerkData` (`FUN_00C86750`):

| Field | Encoding |
|---|---|
| PerkCRC | presence bit; u32 CRC of the perk name (`FUN_007EA4B0`) |
| PerkSource | ranged max 5 (3 bits) |
| ExpiryTime | 64 bits, `TimestampSavable` (`FUN_00C71680`): a server RakNet time in milliseconds, converted to the client's clock like realworldstarttime; 0 stays 0 |
| ExpiryCondition | presence bit; u32 CRC of the condition name; then 1 bit Invert (`FUN_00C634B0`) |

The type names come from the RTTI: `List<PerkData,10,0,1>`, `Enum PerkSource`,
`TimestampSavable`, `ConditionReference`. The client only copies PerkSource; the names of its
values are not in the client.

## Food

Eating is an `EatAction` in `AlwaysActions`, run by the item's EquippedAction `Eat_*`.

| Action | `HealthBoost` | `TemperatureBoost` | Food |
|---|---:|---:|---|
| `Eat_RawMeat` | 25 | 0 | `Animal_Meat_Raw` |
| `Eat_Cactus` | 50 | −5 | `Cactus_Pulp` |
| `Eat_Default` | 50 | 0 | `Midwinter_CandyCane` |
| `Eat_Fruit` | 75 | 0 | `Apple`, `Dates`, `Jungle_Fruit`, `Mushroom`, `Pumpkin` |
| `Eat_Warming` | 120 | 25 | `Animal_Meat` |
| `Eat_Juice` | 333 | −75 | `Juice_Bottle` |

The client does not heal on its own: its EatAction (`FUN_00A3D540`) only plays the animation
`Eat_Resource` and the sound `Play_fpPlayer_eat`. The server decides the health.

Materials carry the buffs, in `Materials[].PerksForConsumables`. Only 12 meat materials have one, a
perk with one StatChange: `FoodHealthBoostMultiplier`, Multiply.

| Perk | Multiplier | Materials |
|---|---:|---|
| `Perk_FoodHealthBoost_Buff1` | 1.8 | `Beetle_Meat`, `Fox_Meat` |
| `Perk_FoodHealthBoost_Buff2` | 2.0 | `Desert_Cat_Meat` |
| `Perk_FoodHealthBoost_Buff3` | 2.2 | `Chicken_Meat`, `Rabbit_Meat`, `Wolf_Meat` |
| `Perk_FoodHealthBoost_Buff4` | 2.5 | `Goat_Meat`, `Lamb_Meat`, `Pig_Meat`, `Tiger_Meat` |
| `Perk_FoodHealthBoost_Buff5` | 3.0 | `Bear_Meat`, `Dinosaur_Meat` |

Tested in game: cooked meat healed 360 and raw meat 45 with their materials.

**Emulator choice:** health = `HealthBoost` × the multipliers of the food's first
`NumPerkMaterials` materials (1 on all food), rounded. The perk has no duration in the data, so it is
treated as part of this one meal, not as a lasting buff, and it is not added to
`additionalperklist`. The server code that used this stat is not in the client, so this reading is not
confirmed. The player's own `FoodHealthBoostMultiplier` is 1.0 on all PhysicalProperties and is not read.
Example: `Animal_Meat` of `Bear_Meat` heals 120 × 3 = 360.

`TemperatureBoost` is ignored, as the temperature system is off in 36731, see [Temperature](Temperature).

The server takes the values from `Data/ActionListEat.txt` (`Tools/maps/make_action_list_eat.py`) and the
`materialperk` rows of `Data/Perks.txt`.

## In the emulator

- `Data/Perks.txt` (written by `Tools/maps/make_perks.py`): rows `perk`, `perkeffect` (statchange,
  periodic with the HP of the AlterHPAction, others by type), `applyperk <EntityAction>
  <perk>:<seconds>:<[!]condition|->...`, `perkcondition` (event or or-list) and
  `materialperk <material> <perk>`.
- `ClientPerkComponent` writes only additionalperklist. An empty list that was never sent is
  not written, so entities without perks sync as before.
- Applying an ApplyPerkAction adds one entry per perk: PerkCRC, PerkSource 0, ExpiryTime = now +
  duration (0 without a duration), ExpiryCondition = the condition's CRC and Invert. A perk that is
  not `Stackable` replaces its earlier entry. PerkSource 0 is a guess.
- A projectile that strikes an entity runs its impact entity actions in order; every
  ApplyPerkAction among them is applied to the struck entity.
- A perk ends when its duration is over, when the entity dies, or when its condition holds. Hit
  events count the hits the entity takes from creatures and players. The hit of an attack that runs
  before the ApplyPerkAction in the same impact counts as the first one, so `NumOfHits` 2 frees an
  immobilised player at the first hit after the projectile's. That reading of `NumOfHits` is the
  emulator's.
- PeriodicAction effects fire every `IntervalSeconds` from the moment the perk is applied. An
  AlterHPAction changes the health directly (no HitOccurred) and does not count as a hit.
- StatChange effects are not applied by the server. The client applies them to its own player,
  which is enough for movement; perks on creatures do not change their AI movement yet.
- Chat command `!perk <entity action>` applies an ApplyPerkAction to the player, `!perk clear`
  removes all perks.

Tested in game with `!perk Immobilise`: the player cannot move, jump or turn and loses 30 HP a
second until hit or dead.

## Perks of an item

`Resources[].PerkEntries` gives an item perks that hold while it is worn or in the hand. `Tools/maps/make_perks.py` writes them as `itemperk` rows.
The client reads the statistics itself; the server has to know them where it decides something.

| Statistic | Item | In the client | In the server |
|---|---|---|---|
| `AutoPlaceVoxels` (0x26) | boots | `ClientAutoPlaceVoxelsComponent` (vtable `0x0132939C`, tick `FUN_00A8C9B0`), not while flying | [RunActionList](Client-RPCs#29-runactionlist) comes without EntityPerformedAbility; the block is the one in the hand |
| `FreeFlySpeed` (0x12) | harness | `FUN_00DCDE10`: a double tap of Jump starts and ends flying (`FUN_00DCE320`, state 9, SetPlayerState `FreeFly`) | counts the state for the quest; it does not check the harness |
| `EnableBuildingGrid` (0x27) | goggles | key action `ToggleBuildingGrid`, "Grid View" | [BuildingGridActivated (258)](Client-RPCs#requests-the-server-can-ignore) |
| `DamageReduction`, Override 1 on fall damage | harness | | no damage in `EntityLanded` |

Settler mode, which these need, is on in a Build Off, on the home island with the right to edit, on a guild island with the right to build, in the blueprint studio and in the city.

Tested in the client: 40 blocks from the boots, flight, a fall of 33 blocks without damage, the grid.
The combat perks (`ArmourTier`, `ArmourBiome`, `Weapon_Level`, `Weapon_<Biome>`) are in the same list; [Health and Death](Health-and-Death) shows how a hit uses them.

## Random perks of an item

321 weapons and pieces of armour have `Resources[].VariablePerkEntries`, a list of `Set` names. The number of sets is the tier of the item: 1 for Heroic, up to 4 for Mythic.

- `VariablePerkSet[].Slots[].PerkTable` names a `WeightedPerkTable`; every set in 36731 has one slot.
- `WeightedPerkTable[].Perks[]` holds `Value` (the perk) and `Weight`; all weights are 1.
- One perk is rolled for each slot when the item is made, by crafting, loot, a shop or a reward. It stays with the item.

| Set | Perks in it |
|---|---|
| `LesserStatModify_*` (tier 1) | strength +1.6, defence +0.8, attack speed, movement speed +0.04, knockback resistance ×1.05, regeneration ×1.05, durability ×1.05 |
| `GreaterStatModify_*` (tier 2) | the same with +3.2, +1.6, +0.08 and ×1.1 |
| `StrengthCreature_<realm>`, `ResistanceCreature_<realm>` (tier 3) | strength +5 or defence +2.5 against one kind of creature of that realm (tag `Bear`, `BigCat`, `Insect`, `Colossaur`, `Raptor`, `Rawbone`, `Spittingplant`, `Wolf`, `Yeti`) |
| `Boost_*` (tier 4) | low health (at most 25 %): strength +8, defence +5, speed +0.25; other players near: strength +4, defence +4, speed +0.15, attack speed, range ×1.25; always: attack speed, range, dodge, jump +0.5 |

Which of them a set offers depends on the slot and on heavy, medium or light.

### In the protocol

The perks are the `additionalperklist` of the item entity: PerkSource 0, ExpiryTime 0, no expiry condition. `initialisedvariableperks` is set to 1. The client then does the rest:

- the tooltip lists them under "Gear Traits" with the values from the data. Without an entity, in a recipe or a shop, `FUN_008825A0` puts `Perk_Equipment_MysteryPerk` in every slot ("This item will have an additional, random property when crafted");
- `FUN_00C69810` works out the statistics of a character from the items in the equipment slots and their perks, so speed, attack speed, jump, dodge and range need nothing from the server.

`numberofnearbyplayers` of the player entity is what the `PlayersNearby` condition reads. GlobalConstants `PerkConstants`: NearbyRange 10 blocks, NearbyUpdateFrequency 2 seconds. Any other player counts, group or not (the data has no group condition).

### Which items count

`GlobalConstantsPhysicalProperties.PhysicalPropertyStats[stat].UseConfigurations` tells when an item adds to a statistic. For ArmourLevel, WeaponLevel and the knockback statistics it is `Clothing` Always and `Tool` OnlyDuringUse: armour always counts, a weapon or shield only for the action that uses it.

### Fractured items

Entries of loot lists have `Perks.PerkEntries`. The only perk used there is `Perk_Equipment_Brittle` (714 entries, among them the gear of humanoid enemies): Health ×0.03, so a chest piece with 1800 durability gets 54. Such an item still rolls its random perks. The perk has the tag `Durability_Brittle`, for which `GlobalConstantsUI.PerkItemStrings` changes the name to "Fractured {itemName}" and extends the description; the client does this by itself.

### In the emulator

`Tools/maps/make_combat_stats.py` writes `Data/ItemPerks.json` (the changes of each perk, the sets, the sets of each item); `make_loot_tables.py` writes `perks <names>` after the materials of an entry. `ItemPerks.Roll` rolls in `CreateInventoryItem` when no perks are given; DurabilityMax is the Health of the item after its perks. The perks are saved in `inventory_items.perks`, and with items in mail, chests and Mystery Box prizes. Items from before this change roll theirs when they are loaded.

Tested in the client on a home island: tooltips of a Mythic sword and a fractured helmet; a sword with +1.6 strength did 166 instead of 142. By command against `Arctic_Bear_Fighter_0`: strength against bears together with +1.6 (240), strength near others and alone (201 and 142), strength at 20 % health (260), defence against bears (104 instead of 115), defence at 24 % health (93), regeneration and durability. The perks were still there after a restart, after dropping and picking up, and in a chest after a restart. Not tested: the effect of the movement, jump, dodge, range and attack speed perks in the client, perks in mail and Mystery Boxes, a freshly crafted item.
