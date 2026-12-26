# Adventure Quests

Alpha 10 (client 36731). The quest chain of an `AQ_*` adventure, and the landmarks it takes place at.

An adventure whose GeoData entry has a `PrimaryAdventureQuest` starts a chain of job challenges when a player arrives. The
steps are ordinary [job challenges](Jobs-and-XP): talk to somebody, find a place, take photos, open a chest, kill a boss. The
end of the chain completes the adventure.

The chains of the city that send the player into these adventures are on [Quest Chains and Medals](Quest-Chains).

## Data

| GeoData | Use |
|---|---|
| `Adventures[].PrimaryAdventureQuest` | first challenge of the chain |
| `Adventures[].RequiredFeatures` | map features the island must have |
| `JobChallenges[].Chain.NextChallengeInChain` | next step |
| `JobChallenges[].CompleteQuestParams.SpecificQuests` | sub-quests of a `CompleteQuest` step; each of them is the start of its own chain |
| `JobChallenges[].MapGenerationData.RequiredFeatures` | features the step needs: a building, a chest, an NPC spawner |
| `JobChallenges[].MapGenerationData.FeatureOverrides.CreatureSet` | creatures of the building |
| `SharedLandmarkDatas` (269) | landmarks with a name; `NameStringID` is the text of the banner |
| `Biomes[].XPForCompletingAdventure` | 75 |

The buildings themselves are not in the client: the feature names lead nowhere. So the original server built the islands from
data that is lost, and an emulator has to build its own.

A `CompleteQuest` step is complete when the last challenge of **every** sub-chain is complete.

### Actions of the steps

| Action | Completed by |
|---|---|
| `CompleteNarrative` | the client's NarrativeCompleted (105), by the name of the narrative, or of the whole narrative list when `SpecifyEntityNarrativeList` is set |
| `DiscoverLandmark` | entering the landmark `LandmarkCheck.BelongsToLandmark`; `IncludeSubLandmarks` accepts a landmark nested in it; with `TriggerEveryTime` a place the player already knows counts too, also when they stand in it as the step starts |
| `Possess` with `DropInChests` | the quest item from a chest |
| `Possess` with `DropFromKills` | the quest item dropped by a creature (`NumberToDrop`, `PercentChanceToDrop`) |
| `Kill` | `KillCheckParams`: `EntityFilter` (one entity or a tag) and `EntityFromLandmark` |
| `TakePhoto` | see [quest photos](Photos#quest-photos) |
| `TravelAMetre` | metres walked |
| `FindChest` | opening a chest |

A step without an NPC is told by phone (the Farhailer): the client shows the call by itself when the challenge starts and
opens the dialogue with `L`. The server only gets the NarrativeCompleted at the end.

## WorldComposition: clientadventurequestscomponent

| Parameter | Encoding |
|---|---|
| `primaryquestdata` | presence bit, full-width u32: CRC of the challenge name |
| `secondaryquestlist` | escaped count, escape 0x100, then each presence bit and full-width u32 |

## Landmark_FeatureGroup

One entity per landmark. It has no look; it is a box with a name.

### clientlandmarkcomponent

Registration `FUN_00ABE9D0`, reader `FUN_00ACE970`, constructor `FUN_009D1F70`.

| Parameter | Encoding | Meaning |
|---|---|---|
| `landmarktype` | ranged, max 5 | 0 island, 1 primary, 2 secondary, 3 other, 4 hidden: no banner |
| `bannertheme` | ranged, max 5 | colour and icon of the banner; from 4 on no banner |
| `discoveredbylist` | escaped count, escape 8, full-width u32 each | entity ids of the players who were there |
| `landmarkname` | string | a raw name, used when there is no `landmarkdata` |
| `theme` | ranged index, table of 17 | `BiomeThemes` index + 1, 0 = none |
| `creatureset` | ranged index, table of 46 | `CreatureSets` index + 1, 0 = none |
| `isnested` | 1 bit | inside another landmark |
| `isdiscoverable` | 1 bit | default true |
| `landmarkdata` | ranged index, table of 270 | `SharedLandmarkDatas` index + 1, 0 = none |
| `numberoftimesdiscovered` | full-width u32 | the banner is not shown when the value is above 1 (game mode 0) |

### customboundscomponent

`boundsmin` and `boundsmax`, relative to the position of the entity. Each is X, Y, Z as fixed point: `value * 64 + limit`, ranged
max `2 * limit`, with a limit of 0x10000 for X and Z and 0x3FC0 for Y.

### Links

| Component | On | Parameter |
|---|---|---|
| `clientlandmarklinkcomponent` | creatures, chests, NPCs and landmarks | `landmarkentityid`, full-width u32: the landmark this entity belongs to. For a nested landmark, the outer one |
| `clientdynamiclandmarklinkcomponent` | the player | `landmarkentityidlist`: escaped count, escape 0x400, full-width u32 each |

The **banner** comes from the player's list. When a new id appears in it, `FUN_00B27F40` calls `FUN_008DD640`, which shows the name
of the landmark, except for type 4 and for a landmark that contains one already in the list. No RPC is needed.

## Locked chests

`DropInChests.LockChestWithKeyItem` names a key item. It is sent per player in the chest's
`clientinteractioncomponent.questkeyrequirementlist`: an escaped count (escape 0x20), then for each player the UUID, the
[item reference](Items#item-reference), the number of items as a full-width u32 (reader `FUN_00C04130`) and the bit `KeyItemIsConsumed`. The client then shows "requires Scholar's Key" and marks
whether the player has it. The server checks again when the chest is opened.
The data has no number for the key, the emulator sends 1. The lock applies only while the quest of the chest is active.

## XP

| Source | XP |
|---|---|
| a named landmark, once per player and visit | 15 x rank multiplier, [read from recordings](Jobs-and-XP#other-sources) |
| completing the adventure | `XPForCompletingAdventure` x rank multiplier x difficulty multiplier, challenge `Grinder_CompleteAdventure` |

[XPGained](Jobs-and-XP#xpgained-91) carries the landmark in `LandmarkEntityID`; the client shows "Discovered {name}".

## Quest items

The items a chain needs (`Quest_Item_*`) are removed when the player enters another world, except those that a challenge outside
of the adventures also asks for. Examples are the Arden relics and Agnes' Farhailer, which `QC_ForestMastery_*` wants delivered in the hub.
That a player loses the others is an emulator choice.

A quest item goes to the backpack. When it is full, the item stays on the ground and can be picked up with `E` once there is room.

Side quests of the NPCs on the map: [Adventure NPC Quests](Adventure-NPC-Quests).

## Emulator

`Tools/maps/make_adventure_quests.py` walks every chain and writes `Data/AdventureQuests.json`: 38 adventures, 263 steps, 132
landmarks, 53 quest items to remove. For each landmark it lists what the steps need there: chests, NPCs, creatures, bosses, crates. An
adventure without a chain in the data gets no landmarks.

| Kind of landmark | Built as |
|---|---|
| Arrival | the place where the airship lands |
| Surface | a flat place 24 blocks wide, walls or huts by its name: village, fort, camp or ruin |
| Nested | a smaller box inside a surface landmark |
| Entrance | a stone square with stairs down |
| Room | an underground room behind the stairs, with four braziers |

The next landmark lies about 62 blocks from the last one. The style, the distance, the number of guards and the rooms are emulator choices: these
are simple stand-ins, not the original buildings.

Rules:

- A chest prepared for a step gives items for that step only, and only while the step is active. Each player gets their own.
- Creatures of a landmark come back 60 s after their death, creatures of the terrain after 360 s ([respawn delays](Creature-AI#respawn)).
  A boss killed before its step was active must be waited for.
- A landmark has 5 guards, 3 in a room or next to a boss. A step that wants more kills gets one guard for every two kills needed (a 33% drop
  counts as three kills), at most 12.
- The state of the chain belongs to the island, not to the character. A player who reconnects continues at the same step. A new island starts again.
- `WithinLandmark` is not checked.

### Tested

All 38 adventures were completed on a test server by a command that moves the player, strikes the creatures, opens the chests and hands the items
in through the same server code as the packets of a client. This proves that every chain can be finished, not that every step looks right in the game.
A second client followed the player during the last runs and stayed connected.

By hand in the client:

- `AQ_Forest_Mastery_01` from start to end, with a reconnect in the middle; `AQ_Forest_Mastery_04` and `AQ_Desert_Mastery_01`; a part of `AQ_Forest_Mastery_07`.
- The locked chest of `AQ_Desert_Mastery_01_Step_06`: closed and "Ornate Key 0/1" without the key, opens with it.
- The two finals `AQ_Forest_Mastery_10` and `AQ_Jungle_Mastery_10`, on [maps of their own](Terrain-Generation#mastery-finals).
- A quest item is gone after the player leaves the adventure, an ordinary item stays.

Not tested: two players on one chain, another player picking up a quest item, a reconnect with an open locked chest, crates broken by hand,
the distance step on foot, the 360 s respawn of terrain creatures.
