# Test Maps

The emulator loads the map named by `SKYSAGA_MAP` from `Data/`. Without it, it loads the test
zoo, `TestZoo.json`; `SKYSAGA_MAP=WorldMap.json` loads the old default island. Player edits are
saved per map to `Data/Saves/voxel_edits_<map>.json`.

The original developers' engine is called **Meandros**. Their own test worlds had names such
as `w_creature_test_zoo`: flat islands with one of every creature placed on them.

## Test zoo

`Tools/maps/make_test_zoo.py` writes `Data/TestZoo.json`:

- 6 × 4 × 6 chunks, with a grass floor at y = 6 and dirt from y 0 to 5. The height follows sea level 5, the Forest biome's value ([Water](Water#in-a-map)): maps are built up from the sea level.
- A gallery of two-block pillars, one for every diggable voxel type from
  `Data/VoxelStats.txt` except type 0.
- A `Player` marker just past the gallery. The server ignores it: players arrive at the airship.
- Creatures and NPCs stand in rows behind the spawn, 6 voxels apart. By default a small set of
  12; with `--all`, one of every enemy type (every entity type with a
  `clientenemyaicomponent`, one per name with its trailing `_N` removed) plus every
  `HUB_NPC_*`.
- The small set for 36731 is the four hub NPCs, `Forest_Chicken` and
  `Forest_Skitterling_Fighter_0`, the only hostile creature. With [creature AI](Creature-AI) on,
  the skitterling stands apart from the rest, at x 80, z 20.
- One empty chest of every item whose name starts with `Chest` and that has an entity (49 in 36731), in rows at z 26, 34 and 40, 3 voxels
  apart, sorted by name. `Chest_Christmas_Minor` is left out because of its sounds, and its place stays empty. Items for tests come from `!give`.
- In the small set, `Forest_Chicken` stands two voxels from where the skitterling's column
  starts, with six more chickens in a row towards the NPCs, one voxel apart, one per mental state from
  Stun to Vulnerable. All creatures and NPCs of the small set face the spawn (yaw 180).
- An airship on the ground at x 23, z 64.
- Two rows of seven damaged Stone blocks, x 14 to 26 in steps of 2, y = 7, z = 50 and 54, health 219 down to 31
  ([Voxel Damage](Voxel-Damage#status-in-the-emulator)).
- Sea from z 104 to the map end: dirt up to y 2, water voxels from y 3 to 5, and stone steps at x 28 to 32. A `SeaLevel` entity draws the sea beyond the map edge.
- A pond (x 14 to 18) and a pit (x 22 to 26) at z 82 to 86, with water at y 4 and 5.
- Six trees, one of each kind that grows properly.
- Rotated decorations: `Window_Stone_A` at z 90 and `Vine_Jungle_A` at z 94, each with yaw 0, 90, 180 and 270, and a `Barrel_A` with yaw 45.
- A stone wall at z 100, x 12 to 63, y 7 to 14, with [vines and ivy](Trees#vines-and-ivy): ivy on it at y 8, vine parts in front of it at y 10 and 12, and climbable vine columns at x 16 and 20. Single stone blocks at y 9 (z 85, 88, 91) carry every ivy part.
- The [block property](Block-Properties#test-row) row at x 14 to 31, z 57 to 60.
- A rock wall at x 32 to 43, y 7 to 11, z 60, block 56, where islands get their [ore veins](Ore-Veins#placement).
- Five [`Damaged_Stone_Voxel`](Voxel-Damage#damaged_stone_voxel) entities at x 46 to 54 in steps of 2, z 57, in Stone_Blue, White, Red, Black and Yellow.

With `--broken` the creatures stand in centred rows, one row per group: all `HUB_NPC_*`, then
one row each for Underking (`Arctic_HumanA_*`), Wasteland (`Arctic_Human_*`), Dervish
(`Desert_Cat_*`), Outlaw (`Forest_HumanA_*`), Brigand (`Forest_Human_*`) and Ronin
(`Jungle_Lizard_*`), and a last row of others. Number 1 of each row is on the right, seen from
the spawn point. The script prints the row lists.

Dirt (voxel type 0) stands as the last column of the gallery, so the other columns keep their
places.

## Map file

| Field | Meaning |
|---|---|
| `mapSizeChunks` | size in 32-voxel chunks |
| `biomeName`, `region`, `palette`, `timeOfDayPreset`, `timeOfDayPresetList` | settings of the map in adventures, see [Map settings](#map-settings) |
| `gameMode` | not read; the game mode follows the world kind |
| `voxels` | `x`, `y`, `z`, `block` (voxel type), `meta`, optional `health` for an already damaged block, see [Voxel Damage](Voxel-Damage#adding-damaged-blocks-to-a-map) |
| `entities` | `name` (entity type from `Entities.json`), `x`, `y`, `z`; optional `items` (container contents), `yaw` (degrees, 0 faces +z, 180 faces -z) and `mentalState` (Normal, Stun, Dazed, Sleep, Resting, Immobilised, Vulnerable), `spawnParams` (a GeoData `SpawnParams` name for [creature AI](Creature-AI) wandering and home range; default `GenericFeatureSpawner`) |

`onlyIn` on an entity limits it to one world kind (`Island`, `Hub`, `Adventure`, `Ftue`, `CharacterCreation`, as
`WorldKind` names): in other worlds the server skips it, and it does not block the island's ore veins or cave display.
The test zoo uses this for a row of objects near the airship in adventures: mushrooms and crystals at z 71, a hanging
crystal and a stalactite at z 74 at height 34, without a ceiling, a large crystal, a barrel and an anvil at z 77.

`seaLevel` and `seaFloorLevel` on an entity named `SeaLevel` set the [sea](Water#in-a-map). Voxel type 50 is a [water](Water) block.

A `yaw` on a device also turns the voxels it occupies, see [Position and rotation](Devices-and-Interaction#position-and-rotation).

`treeType` and `seed` on an entity make it a tree, see [Trees](Trees). Some entity names are
handled by the server instead of being spawned:

| Name | What the server does |
|---|---|
| `Airship` | The landing pad players arrive on. Without one the server places an airship on its own, about 30 % in from a random map edge. |
| `Player` | The start point. Players start at the `Player` entity (nearest ground within 16 voxels, `yaw` is the facing) when the map has no `Airship`, and always in Ftue worlds, where the airship is the goal at the end of the level. A map with a `Player` and no `Airship` gets no airship at all. Respawns without a checkpoint use the same point. |
| `TimeOfDay` | Skipped; the server creates its own. |
| an entity spawner | See below. |

### Entity spawners

GeoData has no spawner table: spawners exist only as entity names used by `TriggerEntitySpawner`
actions (`AlwaysActions`, `OnEntityType` `SpecificEntity`). Each action names the spawner
(`EntitySpawnerName`), the entity it spawns (`SpawnedEntity.EntityName`) and `Spawn` or `Despawn`.
In 36731 there are two:

| Spawner | Entity | Actions |
|---|---|---|
| `OldCity_GladiatorSpawner_1` | `HUB_NPC_Gladiator_OldCity` (Eva Icestrider) | Despawn |
| `OldCity_GladiatorSpawner_2` | `HUB_NPC_Gladiator_OldCity` | Spawn, Despawn |

Item spawners (`PickupEntitySpawner` with an item spec, used by `OldCity_SharpRock_Spawn`) and
`TriggerEntitySpawnOnSource` are not covered.

Emulator: `Tools/maps/make_entity_spawners.py` writes `Data/EntitySpawners.txt`
(`<spawner> <entity> start|triggered`). A spawner that no data action ever spawns must spawn at
map start, otherwise its Despawn action could never apply; a spawner with a Spawn action starts
empty. A spawner placed in the map is not created as an entity; the server remembers its position
and yaw, spawns the entity there at start when the table says `start`, and spawns or removes it
on demand (`WorldManager.TriggerEntitySpawner`, chat command `!spawner <name> spawn|despawn`).

Test map: `Tools/maps/make_ftue_test_map.py` writes `Data/FtueOldCityTest.json` (4×4×4 chunks: start courtyard with `Player`, spawner 1 and the Old City Explorer and Crafter, a chest with `Tool_Explorer_Generic_Pickaxe_0`, a bridge, spawner 2, a city guard, Rawbones, checkpoints, a jump to a higher ledge, `Hub_Beam_OldCity` and the `Airship` at the end). `Data/WorldTemplates.txt` uses it for Ftue worlds; chat `!ftue` sends the player into a new Ftue instance. Emulator test content, not an original map.
Running the `TriggerEntitySpawner` actions from animated sequences is not done yet.

### FTUE start in the Old City

How the original FTUE placed the player and Eva, from GeoData:

1. `Videos[0]` `CGIntro_Video1` ends with a transition to the animated sequence `Eva_Intro`
   (`TriggerOnType` Player).
2. `Eva_Intro` has `AdditionalPropData` `EntityInLocation` `HUB_NPC_Gladiator_OldCity`,
   `RelocateType` `ControllerToProp`, `SelectionMethod` `Nearest`: the player is moved to the
   nearest Eva. `RepositionToLastFrameAtEnd` leaves the player where the animation's last frame
   puts them. The screen starts black (`FadeSettings.InitialState`), the sequence is skippable
   and local to the player.
3. It then opens the narrative list `OldCity_Gladiator_Start_A` (speaker Eva), whose transition
   plays `Eva_Leads_Player` (also relocated to Eva).
4. `Eva_Leads_Player` ends with `OldCity_Gladiator_1_HideNode`,
   `OldCity_GladiatorSpawner_1_Despawn`, `OldCity_GladiatorSpawner_2_Spawn`,
   `Trigger_Eva_Leads_Player_Part2_OnEntities` (Eva plays `Eva_Leads_Player_Part2`, synced) and
   `Unlock_OldCity_Tutorial_Move` (activates job challenge `OldCity_Tutorial_Move`).
5. The rescue sequences (`AnimatedSequences` 9 and 10) end with `OldCity_GladiatorSpawner_2_Despawn`.

So the player's start is not authored: a map needs Eva's spawners, and the player start only has
to be near spawner 1. The airship is reached at the end of the level, not placed at the start.
The RPCs that run these sequences (107, 108, 268 to 272) are not decoded yet.

## Region maps

Every card with a region opens the map of that region, `Data/Adventure_<Region>.json.gz`, for example `Adventure_DesertRegion1`. There is one for each of the 24 regions, written by `Tools/maps/make_adventure_maps.py`. Cards with the feature `Adventure_Terrain` take only the creature names from it and build their own island, see [Terrain Generation](Terrain-Generation). The rest of this section is about the other cards and the files themselves. Cards without a region (the `EndGame_Adventure_*` cards and `FTUE_Adventure`) and a region with no such file open the Adventure template, `TestZoo`.

| Part of the map | Where it comes from |
|---|---|
| `biomeName`, `region` | the region's row in GeoData `Regions` |
| Palette, time of day | not in the file, so the card's values stay; one region has up to two cards with different palettes |
| Surface, under layer, rock | the card's palette: `ExposedTopLayer`, `TopLayer`, `Rock_1`, through [`genericVoxels`](#generic-voxels). Yellow sand for `BiomePalette_Desert_Traditional`, blue for `BiomePalette_Desert_Blue_Sands`. The region's own `Palette` field is not used, it can differ from the card's |
| Height | the floor is at the biome's `SeaLevel` + 1, per [sea level](Water#in-a-map) |
| Creatures | three first-tier creatures, two of each, from the region's terrain creature set: its permanent set (for regions set per difficulty, the Hard one), otherwise one of the biome's valid terrain sets, fixed per region and limited to creatures named after the biome (emulator choice; the original picks one each day or adventure) |
| Trees | emulator choice per biome: DesertCactus, ForestTree, PalmTree and BambooTree, MountainTree |
| Rock outcrops, positions | emulator choice, seeded by the region's name |

The maps are 6 × 4 × 6 chunks, the tested size. The cards say `MapSize_12x4x12` ("Large size"), and the map size slot is replaced with the map's size, so the tooltip promises more than these maps have.

## Generic voxels

A map block has a fixed colour, while one map can open from cards with different palettes. `genericVoxels` makes a block follow the palette, the way the palette's `GenericVoxels` slots describe terrain in GeoData:

```json
{
  "genericVoxels": { "201": "ExposedTopLayer", "202": "TopLayer", "203": "Rock_1" },
  "voxels": [ { "x": 0, "y": 6, "z": 0, "block": 201, "meta": 0 } ]
}
```

- The key is a placeholder block number used in `voxels` (emulator format). Real voxel types end below 150, so use numbers above that.
- The value is a slot of the world's palette: `ExposedTopLayer`, `TopLayer`, `CoastFloor`, `Bedrock`, `Rock_1` to `3`, `Stone_1` to `3`, `Wood_1` to `3`, `Metal_1` to `3`, `Glass`, `Ice`, `Water`, `Path`, `RiverBank`, `RiverBed`, `HighAltitudeTopping`, `Fantasy_1`, `Fantasy_2`, `Biome_1`, `Biome_2`.
- The server replaces the placeholder when it loads the map. A slot the palette lacks logs `[MapSettings] Palette ... has no voxel` and places dirt.
- The table is in `Data/MapSpecNames.txt` (`Palette<wire index> <slot> <voxel>`).
- Every world kind reads this field, with the palette of its own MapSpec.

## Map settings

An adventure gets its [MapSpec](Worlds-and-Travel#mapspec-slots) from the card the player chose, and the client takes the look of the world from it. A map can declare what it is:

```json
{
  "mapSizeChunks": { "x": 6, "y": 4, "z": 6 },
  "biomeName": "Forest",
  "region": "ForestRegion1",
  "palette": "BiomePalette_Forest_HomeIsland",
  "timeOfDayPreset": "Home_Island"
}
```

| Field | MapSpec slot | Values | When left out |
|---|---|---|---|
| `biomeName` | 0 `biome` | GeoData `Biomes`: Desert, Forest, Jungle, Mountain, NPCfriend | the card's value |
| `region` | 1 `region` | GeoData `Regions`, for example ForestRegion1 | none when `biomeName` is set, otherwise the card's value |
| `palette` | 4 `palette` | GeoData `BiomePalettes` | the card's value |
| `timeOfDayPreset` | 8 `timeOfDayPreset` | GeoData `TimeOfDayPresets` | the card's value, or none when `timeOfDayPresetList` is set |
| `timeOfDayPresetList` | 9 `timeOfDayPresetList` | GeoData `TimeOfDayPresetLists` | the card's value, or none when `timeOfDayPreset` is set |

- A value in the map wins over the card (emulator choice: the real adventure terrain is generated from the card, which the emulator cannot do yet, so the map decides what the world is). A map opened from a card of another biome, such as `TestZoo` from `EndGame_Adventure_Desert`, therefore looks like the map and not like the card.
- These fields are read only for adventures. Islands, the hub, FTUE and character creation keep their fixed specs.
- The card's adventure, difficulty, creature sets, terrain generator, entry cost and feature name stay.
- Names are case sensitive. An unknown name logs `[MapSettings] Unknown ...` and the card's value stays. The names and their indices are in `Data/MapSpecNames.txt`, written by `Tools/maps/make_adventure_rotation.py`.
- The sea is not one of these. `SeaLevel` on the `SeaLevel` entity sets it ([Water](Water#in-a-map)); keep it equal to the biome's `SeaLevel` (Desert 0, Forest, Jungle and Mountain 5, NPCfriend 10).
- The slots are sent to the client, but the server's own day clock still starts at the same hour in every world. A time of day preset does not move that clock yet.

The test zoo uses Forest, ForestRegion1, `BiomePalette_Forest_HomeIsland` and `Home_Island`, the same palette and time as the home island.

## Map size limits

A map has to use one of the client's fixed sizes. `MapDefinition` carries no dimensions, only the map
size slot of the [MapSpec](Worlds-and-Travel).

**Client table.** `0x013FA9F8` has rows of 24 bytes: chunks X, Y, Z, then voxels X, Y, Z, indexed by the enum
listed in [Voxel Damage](Voxel-Damage). Rows 0 to 29 are the real sizes. Row 30 is 100 x 100 x 100 chunks and
is the same value as the "no voxel" marker in a packed voxel id, so it is not a level size.

| Largest of each kind | Chunks | Voxels |
|---|---|---|
| Largest level, widest | `MapSize_17x2x17` | 544 x 64 x 544 |
| Tallest level | `MapSize_9x7x9` | 288 x 224 x 288 |
| Longest with normal height | `MapSize_16x4x8`, `MapSize_8x4x16` | 512 x 128 x 256 |
| Largest overall, editor only | `VoxelModelEditor`, 12 x 8 x 12 | 384 x 256 x 384 |

**Checks in the client**

| Where | Check |
|---|---|
| `FUN_007D0B00`, MapDefinition handler | The enum of the GeoData map size (`+0x10`) above 30 writes to a null address, a deliberate crash. |
| `FUN_0082C6C0`, called from `FUN_007D1060` | A voxel outside the enum's voxel size writes to a null address as well. |
| `FUN_00829250`, chunk lookup | A chunk outside the map's chunk size (map `+0x08`, `+0x0C`, `+0x10`) returns null. |
| `FUN_007D6A30`, chunk coordinates | X and Z are 6 bits, 0 to 63; Y is 3 bits, 0 to 7. The reader does not compare them with a maximum. |
| `FUN_00835160`, packed voxel id | 26 bits for the position: 67,108,864 voxels, 2048 chunks. |

**Not traced:** where the client fills the map's chunk size and the enum at `+0x54`. What a size outside the
table does in the client has not been tested.

**In the emulator:** `WorldMapLoader` clamps `mapSizeChunks` to 1..32, 1..7, 1..32, which is the emulator's own limit
and rules out `VoxelModelEditor`. A size missing from `MapSpec.MapSizeWireIndex` loads with the warning
`No GeoData MapSize`, and the spec keeps its previous slot. Use a listed size.
