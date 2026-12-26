# Loot Chests

Alpha 10 (client 36731). The chests of an adventure: they do not open a window, their loot bursts out of them, and every
player gets their own.

## Status in the emulator

Done and checked in game with two players: the prompt, the lid, the loot of a minor, a major and the big chest, loot per player,
a player who arrives later and still sees it closed, a full inventory, the quests "Open 3 different chests" and a quest item in
a chest, the XP message, a chest hit with a pickaxe.

Chests locked with a quest item (`LockChestWithKeyItem`) are on [Adventure Quests](Adventure-Quests#locked-chests).

Not done: the key chest `Chest_Big_Titan` in a map (the lock itself works, see [End-Game Dungeons](End-Game-Dungeons#chests-and-keys)). Not tested in game: `Chest_Golden`, the PvP chest, the Titan kinds,
trying an emptied chest again after leaving the island and coming back.

## Storage chest or loot chest

Both are the same entities. Three parameters decide what the client does with one:

| Parameter | Storage chest | Loot chest |
|---|---|---|
| `clientinteractioncomponent.islootchest` | false | true |
| `clientperuserinventorystorecomponent.islootfountain` | false | true |
| `clientinteractioncomponent.owneronly` | true, with `clientownercomponent.owner` | false |

`FUN_00BC69A0` is the test: `islootchest` (interaction component `+0xD0`, bit 1) and `islootfountain` (store `+0x78`). When it is
true, `FUN_006FAFD0` does not open the chest window (screen 0xE) and only the action is sent.

The defaults in `Entities.json` are `islootfountain` true for every chest, but `islootchest` true and `owneronly` false only for
`Chest_Big`, `Chest_Big_Titan`, `Chest_Adventure_End`, `Chest_EndGame` and `ChestMinorLootPvP`. For the others the server has to
send the two values.

## State per player

`UserInventoryStateList` (binding 1 of `ClientPerUserInventoryStoreComponent`, `FUN_00AE5920`) tells each client whether its player
has emptied the chest:

| Field | Encoding |
|---|---|
| count | escaped count, escape 0x20 |
| `UserUUID` | presence bit, then four full-width u32 (the same as `clientownercomponent.owner`) |
| `IsEmpty` | 1 bit |

`FUN_00BC68F0` looks the player up with the UUID of the player's own `OwnerComponent` and returns 0 (not in the list), 1 (in the
list, not empty) or 2 (empty). What the client does with it:

| State | Prompt "Open …" (`FUN_00C45400`) | Look (`FUN_00866D10`) | Compass and map (`FUN_008E8B20`) |
|---:|---|---|---|
| 0 | yes | closed (entity event 0x51) | chest icon |
| 1 | yes | open (entity event 0xF) | another icon |
| 2 | no | open | open chest icon |

So one player sees a chest open while another still sees it closed.

`HasBeenOpened` is a single bit of the interaction component; its use in the client was not found. The binding `UserList` (the
items of every player) is not among the synced parameters of a chest, so it was server data.

## Opening

1. The player looks at the chest and presses E. The client sends `ExecuteEntityAction` with `InteractAction`; there is no
   `EndInteractionWithEntity` for a loot chest.
2. The server checks the distance and the state, and adds the player to `UserInventoryStateList` with `IsEmpty` true. The client
   plays the lid and its effects from this.
3. The server rolls the loot table and creates one [pickup](Resource-Pickups) per roll above the chest, assigned to the player
   (`owningentity`). The client flies them to the player and sends `FinalizeCollectionResourcePickup` for each. Without room in the
   inventory a pickup stays above the chest without an owner, and any player can take it with E.
4. `Grinder_FindChest` gives 15 XP (`GrinderAwards.Experience`) with the text "Found Chest" ([XP](Jobs-and-XP)).

What the server did in steps 2 and 3 is not in the client. The limit of 8 blocks is an emulator choice.

## Loot tables

GeoData has no link from a chest to its table. The names match, and the emulator uses that:

| Chest | Table |
|---|---|
| `Chest_<Major or Minor>_<Kind>` | `LootChest_<Major or Minor>_<Kind>`, kinds Cotton, Gunpowder, Knots, Metal, Pelt, Sand, Stone, Wax, Wood |
| `Chest_<Major or Minor>_<Kind>s_Titan` | `LootChest_<Major or Minor>_Titan_<Kind>`: Arrow, Bomb, Catalyst, Component, Food |
| `Chest_<Major or Minor>_Knots_Titan` | the table of the normal Knots chest (guess, there is no Titan one) |
| `Chest_Big`, `Chest_Golden` | `LootChest_Big`, `LootChest_Golden` |
| `Chest_Adventure_End` | `LootChest_Adventure` (guess) |
| `Chest_EndGame` | `Loot_Chest_MasterTier`, [three keys](End-Game-Dungeons#chests-and-keys) |
| `ChestMinorLootPvP` | `ChestMinorLootPvP_LootTable` |

The biome, the world type and the difficulty of the map filter the entries as in every [loot table](Resource-Pickups). Each roll is a pickup of its own, as in
recordings of the original (several "Gathered ... Iron Chunks" messages after one chest). The emulator joins rolls of the same item
when there are more than 10: a Knots chest rolls its list 1250 times.

## Quests

| Parameter of a job challenge | Meaning |
|---|---|
| `FindChestParams.ChestCheck` (action `FindChest`, 8 challenges) | an opened chest counts |
| `PossessParams.DropInChests` (149 challenges with `NumberToDrop` above 0) | the chest also holds `NumberToDrop` of the quest's item while the quest is not complete |

`ChestCheck.ChestTag` limits the chest; the numbers are the challenges of `DropInChests`:

| Tag | Challenges | Chests in the emulator |
|---|---:|---|
| empty, `Chest` | 119 | any |
| `MajorChest`, `MinorChest` | 3, 0 | `Chest_Major_*`, `Chest_Minor_*` |
| `LargeChest`, `QuestChest` | 24, 3 | `Chest_Big` |
| `GoldenChest` | 0 (2 of `FindChest`) | `Chest_Golden` |

The tags were on the map features, which are not in the client, so the last column is an interpretation. `ChestInLandmark` names
the building the chest had to stand in. For the steps of an [adventure quest](Adventure-Quests) the emulator checks it: a chest that was
placed for one step gives items for that step only. For other quests it is ignored, because the island may not have that building:
otherwise these quests could not be finished.

## Where they stand

In a [generated island](Terrain-Generation): one `Chest_Big` at the creature pack that is farthest from the airship, up to six major
chests in all with it at the next packs, and eight minor chests anywhere on even ground. The limits 6 and 8 are
`MapGeneratorGlobalConstants.MapGeneration.Chests`; the places, the random kind and a golden chest on every fourth island (in the
place of one major chest) are emulator choices.

A chest named in a map file becomes a loot chest when the world is an adventure and the map gives it no items. A loot chest cannot
be destroyed or picked up.
