# End-Game Dungeons

The four realm dungeons (Forest, Desert, Jungle, Ice) are cooperative runs for 3 to 6 players: rooms one after another, a sealed door
between them, a run time and a chest that takes three keys. Client side from build 36731, data from its GeoData.

**Server status:** all four dungeons can be played from the queue to the chest. The room layouts are a reconstruction, see
[Layout](#layout). What was tried is under [Checks](#checks).

## Way in

| Dungeon | Queue | Adventure | Goal quest | Name in the menu |
|---|---|---|---|---|
| Forest | `EndGame_Forest` | `EndGame_Adventure_Forest` | `EndGameObjective_Forest` | `AdventureRotation_EndGame_Forest` |
| Desert | `EndGame_Desert` | `EndGame_Adventure_Desert` | `EndGameObjective_Desert` | `AdventureRotation_EndGame_Desert` |
| Jungle | `EndGame_Jungle` | `EndGame_Adventure_Jungle` | `EndGameObjective_Jungle` | `AdventureRotation_EndGame_Jungle` |
| Ice | `EndGame_Arctic` | `EndGame_Adventure_Mountain` | `EndGameObjective_Arctic` | `AdventureRotation_EndGame_Mountain` |

The ice realm is called Arctic in the queue and the quest, and Mountain in the adventure and the rotation.

World map (N) → Adventures → Realm dungeons → GAME QUEUES → Group Play. The leader of a [group](Groups) starts it, every member
gets an invite. Limits (3 / 5 / 6 players, 60 s) are in [PvP and Game Queues](PvP-and-Game-Queues).

The queue is `FeatureLocked` until `Condition_QC_<realm>Mastery_Complete` holds, that is until the last link of the
[mastery chain](Quest-Chains) of the realm is complete. The server sends the queue list again when a quest completes, so the button
unlocks at once.

The tooltip of the menu shows, from the data: Nighttime, medium size dungeon, high threat, Rawbone, "Cannot join mid Adventure",
"Only open to groups of 3-6 players", "respawn at the checkpoint doors", "Respawns delayed 10 seconds", Keys Required 3.

## The `EndGame` entity

The world type and the game mode are both `EndGame` (6). The server creates one entity `EndGame` with `ClientEndGameComponent`:

| Parameter | Encoding | Meaning |
|---|---|---|
| `currentstate` | ranged, max 5 | 0 WaitingForPlayers, 1 Begin, 2 InGame, 3 Failed, 4 Complete |
| `leaderboarduuid` | client UUID with a presence bit | the board of the dungeon; the HUD shows the "Best Time" of the player from it |
| `runstarttime`, `runendtime` | u64 | RakNet time in ms; the HUD timer counts from the start and stands still when the end is set |
| `timerexpirytime` | u64 | RakNet time at which the state ends, 0 for none |

In state 0 the client shows the panel "DUNGEON - Waiting for more Heroes..." with the players, their keys and "Leave Lobby".

| State | Ends |
|---|---|
| WaitingForPlayers | when all invited players are in, or after 90 s with at least 3; after 90 s with fewer it becomes Failed |
| Begin | after 5 s; back to WaitingForPlayers when somebody leaves and fewer than 3 are left |
| InGame | when a living player stands in the last chamber |
| Complete | after 300 s, then everybody is sent home |
| Failed | after 15 s, then everybody is sent home |

The times are emulator choices; the data has none.

`GameModeProperties[EndGame]`: `AutoRespawn` after 10 s, `LoseGainedInventoryItemsOnDeath` true, `MaximumCraftingTime` 0,
`PlayersCanDamageDevices` false.

- **Death:** the player comes back in front of the last opened checkpoint door (at the start before the second door opens) and loses
  what was gained during the run. The server counts the items of each kind on arrival and takes the surplus.
- **Building:** blocks can be placed in the opened rooms and only placed blocks can be dug. 4 blocks around a door are free
  (emulator choice). Devices cannot be damaged, except the crystals.

## Doors

`Door_Stone_Double_5x8_Checkpoint`, five per dungeon. The interaction component has three values that matter:

| Door | `sealed` | `arbitrarilysealed` | `enabled` | Text on the door |
|---|---|---|---|---|
| next one | true | false | true | `HUD_INTERACTION_SEALED_DEFEAT_ENEMIES` "Defeat all enemies to proceed" |
| further ones | false | true | true | `HUD_INTERACTION_SEALED_ARBITRARY` |
| opened | false | false | false | none, the players cannot close it |

When a room is cleared the server opens the door and sends RPC 169 `SealedDoorOpenedNotification` (no payload). The client writes
"The way forward is now clear!" into the chat. The entity also has `autoopenonunseal`; the server opens the door itself.

## Spawn points

GeoData has a `SpawnParams` table for these rooms:

| Spawn params | Total | At once | Delay, s | After all dead | Player range | Scatter |
|---|---:|---:|---|---|---:|---:|
| `EndGame_Finite_Room1_Spawner1` | 5 | 5 | 2 | no | any | 4 |
| `EndGame_Finite_Room1_Spawner2_Middle` | 7 | 7 | 5 | no | any | 4 |
| `EndGame_Finite_Room2_Spawner1` | 6 | 6 | 5 | yes | 15 | 2 |
| `EndGame_Finite_Room2_Spawner2` | 6 | 6 | 2 | no | 15 | 2 |
| `EndGame_Finite_Room2_Spawner3` | 6 | 2 | 5 | no | 15 | 2 |
| `EndGame_Finite_Room3_Spawner1` | 2 | 2 | 5 | no | any | 3 |
| `EndGame_Finite_Room3_Spawner2_Archers` | 2 | 2 | 5 | no | any | 1 |
| `EndGame_Finite_Room3_Spawner3_Ambush` | 4 | 4 | 5 | no | 6 | 2 |
| `EndGame_Finite_Room3_Spawner4` | 5 | 5 | 5 | no | 20 | 4 |
| `EndGame_Finite_Room3_Spawner7_Drowners` | endless | 1 | 8 | no | 5 | 15 |
| `EndGame_Finite_Room8_Spawner_Cacti` | endless | 1 | 10 to 20 | no | any | 8 |
| `EndGame_Finite_Room8_Spawner_Scarabs` | 3 | 3 | 2 to 5 | no | 10 | 2 |
| `EndGame_Finite_Room8_Spawner_Spitters` | 1 | 1 | 0 | no | any | 0 |
| `EndGame_Finite_Room9_Spawner_Colossaurs` | 1 | 1 | 2 to 5 | no | any | 3 |
| `EndGame_Finite_Room9_Spawner_Colossaur_Boss` | 5 | 5 | 2 to 5 | no | any | 3 |
| `EndGame_Finite_Room9_Spawner_Raptors` | 5 | 5 | 4 | no | any | 3 |
| `EndGame_Finite_Room9_Spawner_Raptor_Boss` | 6 | 6 | 4 | no | any | 3 |
| `EndGame_Finite_Room9_Spawner_SpittingPlants` | endless | 1 | 10 to 20 | no | 10 | 8 |
| `EndGame_Finite_Room9_Spawner_Wolves` | 1 | 1 | 2 to 5 | no | any | 3 |
| `EndGame_Finite_RoomBoss_Spawner1_Boss` | 1 | 1 | 5 | no | any | 8 |
| `EndGame_Finite_RoomBoss_Spawner2` | endless | 4 | 5 | no | any | 5 |
| `EndGame_Finite_RoomBoss_Spawner3_Archers` | 1 | 1 | 5 | no | any | 3 |
| `EndGame_Finite_RoomBoss_Spawner4` | 1 | 1 | 5 | no | any | 5 |
| `EndGame_Finite_RoomBoss_Spawner5` | 3 | 3 | 5 | no | any | 5 |
| `EndGame_Finite_RoomHive_Spawner1_Boss` | 1 | 1 | 0 | no | any | 0 |
| `EndGame_Finite_RoomHive_Spawner2` | 4 | 4 | 5 | no | any | 5 |
| `EndGame_Finite_Spawner_3` | 9 | 4 | 2 | no | any | 4 |

- **Total** creatures are made, never more than **At once** alive; a new one comes **Delay** after a death.
- *After all dead*: the next wave waits until the last one is gone.
- *Player range*: the point starts when a player is this near, and then keeps running.
- The members come from the creature groups. In these lists `SpawnFrequency` is an exact count, not a weight: a group with a
  frequency of 2 archers has two archers. `_BOSS` creatures are part of a group in the same way.
- An endless point stops when its crystal (`Spawner_PortalRift_Rawbones`) is destroyed. Endless points without a crystal do not hold
  the door.
- A room is cleared when all finite points have made all their creatures and these are dead, and all crystals are broken.

## Layout

The rooms were made by map features that are not in the client. The data has the size of the map (9 x 7 x 9 chunks), the root feature
`EndGameDungeonMapFill`, the names of the pieces with their size in cells, and which pieces each dungeon uses:

| Dungeon | Rooms in order |
|---|---|
| Forest | Landmark_1, Landmark_2, Landmark_3, Landmark_Boss |
| Desert | Landmark_12, Landmark_8, Landmark_3, Landmark_Boss_Hive |
| Jungle | Landmark_1, Landmark_13, Landmark_9, Landmark_Boss |
| Ice | Landmark_UGC, Landmark_2, Landmark_7, Landmark_Boss |

| Piece | Cells | Piece | Cells |
|---|---|---|---|
| Landmark_1 | 4 x 5 | Landmark_12 | 5 x 6 |
| Landmark_2 | 3 x 4 | Landmark_13 | 5 x 4 |
| Landmark_3 | 5 x 7 | Landmark_UGC | 3 x 3 |
| Landmark_7 | 3 x 3 | Landmark_Boss | 3 x 8 |
| Landmark_8 | 3 x 6 | Landmark_Boss_Hive | 7 x 5 |
| Landmark_9 | 3 x 5 | corridors | 1 x 1 |

**Reconstruction, not original:** a cell of 8 blocks, the rooms in a straight line, everything inside a room, the places of the spawn
points, the lamps, the grass on the walls, which spawn params go into Landmark_12, _13, _7 and _UGC, and the last chamber. The look
(walls `Stone_Black`, green fog in the forest, wall lamps) follows the official video of the Forest Dungeon.

`Tools/maps/make_dungeons.py` writes `Data/Dungeon_<Forest, Desert, Jungle, Mountain>.json.gz` and `Data/EndGame.json`:

| Dungeon | Room | z | Spawn points (params at x, y, z) |
|---|---|---|---|
| Forest | Landmark_1 | 34 to 74 | `Room1_Spawner1` 144, 96, 46; `Room1_Spawner2_Middle` 144, 96, 61 |
| Forest | Landmark_2 | 84 to 116 | `Room2_Spawner1` 144, 96, 93; `Room2_Spawner2` 144, 97, 101; `Room2_Spawner3` 144, 98, 110 |
| Forest | Landmark_3 | 126 to 182 | `Room3_Spawner1` 144, 96, 133; `Room3_Spawner2_Archers` 128, 100, 150; `Room3_Spawner2_Archers` 160, 100, 150; `Room3_Spawner3_Ambush` 144, 96, 166; `Room3_Spawner7_Drowners` 137, 90, 151; `Room3_Spawner7_Drowners` 151, 90, 151; `Room3_Spawner4` 144, 96, 175 |
| Forest | Landmark_Boss | 192 to 240 | `RoomBoss_Spawner4` 144, 96, 201; `RoomBoss_Spawner5` 144, 96, 209; `RoomBoss_Spawner3_Archers` 135, 100, 222; `RoomBoss_Spawner3_Archers` 153, 100, 222; `RoomBoss_Spawner2` 138, 96, 217 (crystal); `RoomBoss_Spawner2` 150, 96, 230 (crystal); `RoomBoss_Spawner1_Boss` 144, 96, 233 |
| Desert | Landmark_12 | 34 to 82 | `RoomBoss_Spawner5` 144, 96, 44; `RoomBoss_Spawner2` 134, 96, 60 (crystal); `RoomBoss_Spawner2` 154, 96, 72 (crystal) |
| Desert | Landmark_8 | 92 to 140 | `Room8_Spawner_Scarabs` 144, 96, 102; `Room8_Spawner_Scarabs` 144, 96, 116; `Room8_Spawner_Scarabs` 144, 96, 130; `Room8_Spawner_Spitters` 136, 96, 122; `Room8_Spawner_Spitters` 152, 96, 122 |
| Desert | Landmark_3 | 150 to 206 | `Room3_Spawner1` 144, 96, 157; `Room3_Spawner2_Archers` 128, 100, 174; `Room3_Spawner2_Archers` 160, 100, 174; `Room3_Spawner3_Ambush` 144, 96, 190; `Room3_Spawner7_Drowners` 137, 90, 175; `Room3_Spawner7_Drowners` 151, 90, 175; `Room3_Spawner4` 144, 96, 199 |
| Desert | Landmark_Boss_Hive | 216 to 256 | `RoomHive_Spawner2` 132, 96, 230; `RoomHive_Spawner2` 156, 96, 230; `RoomHive_Spawner1_Boss` 144, 96, 246 |
| Jungle | Landmark_1 | 34 to 74 | `Room1_Spawner1` 144, 96, 46; `Room1_Spawner2_Middle` 144, 96, 61 |
| Jungle | Landmark_13 | 84 to 116 | `Spawner_3` 144, 97, 100; `RoomBoss_Spawner4` 144, 98, 110 |
| Jungle | Landmark_9 | 126 to 166 | `Room9_Spawner_SpittingPlants` 136, 96, 138; `Room9_Spawner_SpittingPlants` 152, 96, 138; `Room9_Spawner_Raptor_Boss` 144, 96, 141; `Room9_Spawner_Colossaur_Boss` 144, 96, 158 |
| Jungle | Landmark_Boss | 176 to 224 | `RoomBoss_Spawner4` 144, 96, 185; `RoomBoss_Spawner5` 144, 96, 193; `RoomBoss_Spawner3_Archers` 135, 100, 206; `RoomBoss_Spawner3_Archers` 153, 100, 206; `RoomBoss_Spawner2` 138, 96, 201 (crystal); `RoomBoss_Spawner2` 150, 96, 214 (crystal); `RoomBoss_Spawner1_Boss` 144, 96, 217 |
| Arctic | Landmark_UGC | 34 to 58 | `Room3_Spawner1` 144, 96, 44; `Room3_Spawner1` 144, 96, 52 |
| Arctic | Landmark_2 | 68 to 100 | `Room2_Spawner1` 144, 96, 77; `Room2_Spawner2` 144, 97, 85; `Room2_Spawner3` 144, 98, 94 |
| Arctic | Landmark_7 | 110 to 134 | `Spawner_3` 144, 97, 122 |
| Arctic | Landmark_Boss | 144 to 192 | `RoomBoss_Spawner4` 144, 96, 153; `RoomBoss_Spawner3_Archers` 135, 100, 174; `RoomBoss_Spawner3_Archers` 153, 100, 174; `RoomBoss_Spawner2` 138, 96, 169 (crystal); `RoomBoss_Spawner2` 150, 96, 182 (crystal); `RoomBoss_Spawner1_Boss` 144, 96, 185 |

## Sky and fog

`WorldComposition.TerrainType` selects the sky and fog. It must be the `DefaultTerrainType` of the adventure: 5 (Enclosed) for the
dungeons, 2 (Surface) for 89 adventures, 0 (Sky) for 47. With a wrong value the sky has no texture and shows magenta and black stripes.
The server reads it from the `TerrainTypes` rows of `Data/MapSpecNames.txt`.

## Chests and keys

| Chest | Table | Lock |
|---|---|---|
| `Chest_EndGame` "Grand Titan Chest" | `Loot_Chest_MasterTier` | key requirement `EndGame_End_Chest`: 3 `Key_EndGame`, consumed, `PerPlayerOnceOnly` |
| `Chest_Adventure_End` "Grand Explorer's Chest" | `LootChest_Adventure` | none |
| `Chest_Minor_Food_Titan`, two at the start | `LootChest_Minor_Titan_Food` | none |

The lock is `keyrequirementcrc` of the interaction component: a presence bit and the CRC of the requirement name. The client then
writes "This Grand Titan Chest requires the following to Open: Dungeon Chest Key" with the count. It lets the player press E in any
case, so the server has to refuse. After payment the character goes into `keyrequirementspaidby` (escaped count, escape 0x400, then
client UUIDs). `Data/KeyRequirements.json` (`Tools/maps/make_key_requirements.py`) has all requirements with their scope:

- `PerPlayerOnceOnly`: each player pays once.
- `GlobalOnceOnly`: one player pays for all.
- `PerPlayerRepeated`: each time.

Only the first one is done, the others belong to meat altars that no map of the server has.

The keys come from `Master_Key_LootList`: the expert quests of Kentigern (`Daily_Master_Quest_LootTable`), the
[daily rewards](Daily-Rewards) of days 17 and 24, `Lootchest_Retention_End_LootTable` and the amber of Tao Ying.

## Run time and rewards

On Complete every player in the dungeon

- completes `EndGameObjective_<realm>`, which counts for the [medal](Quest-Chains) of the realm;
- gets the time on the [leaderboard](Leaderboards-and-Races) of the dungeon, when it is better than the old one. The board is
  ordered from the smallest time. `Leaderboard_EndGame` at the start shows it.

## Loot filters

Entries of a [loot table](Resource-Pickups) can ask for a biome, a world type (`EndGame` for `Loot_Chest_MasterTier`), an adventure and a difficulty.
The server passes the place of the world: biome, world type, adventure and its difficulty. Mail, mystery boxes and quest
rewards have no place; for them only the biome is used.

## RPCs

| # | Name | Direction | Payload |
|---:|---|---|---|
| 169 | SealedDoorOpenedNotification | S -> C | empty |
| 324 | InstanceOpenForMatchmakingNewPlayersState | S -> C | see [PvP and Game Queues](PvP-and-Game-Queues#rpcs) |
| 325 | GroupOpenInstanceForMatchmakingNewPlayers | C -> S | empty, from the leader in the lobby: other players of the queue may join |

## Checks

In the client, with two players and the minimum lowered to 2 on the test server: lock and unlock of the queue, the way through the menu,
invite, lobby, countdown; all rooms, doors and bosses of all four dungeons, the enemies killed with a test command; crystals; death and
respawn at the start and at a checkpoint; loss of gained items; end, medal, goal quest; Best Time on the second run; the chest with
three keys and its refusal without; the Explorer's Chest; return home; Failed after a player left the lobby; the sky, a chest and the
creatures of an ordinary adventure.

Not tested: three or more real players, a run fought by hand from start to end, opening the lobby to other players (325, 324), the
button "Leave Lobby" (its RPC is not traced), building and digging in the rooms, the look of the board at the start.

The group panel shows the rank of the viewer for every member; that is a bug of the client, see [Groups](Groups). Fractured gear from the loot tables is described in [Perks](Perks#fractured-items).
