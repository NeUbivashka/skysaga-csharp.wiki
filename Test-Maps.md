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
| `biomeName`, `gameMode` | world settings |
| `voxels` | `x`, `y`, `z`, `block` (voxel type), `meta`, optional `health` for an already damaged block, see [Voxel Damage](Voxel-Damage#adding-damaged-blocks-to-a-map) |
| `entities` | `name` (entity type from `Entities.json`), `x`, `y`, `z`; optional `items` (container contents), `yaw` (degrees, 0 faces +z, 180 faces -z) and `mentalState` (Normal, Stun, Dazed, Sleep, Resting, Immobilised, Vulnerable), `spawnParams` (a GeoData `SpawnParams` name for [creature AI](Creature-AI) wandering and home range; default `GenericFeatureSpawner`) |

`onlyIn` on an entity limits it to one world kind (`Island`, `Hub`, `Adventure`, `Ftue`, `CharacterCreation`, as
`WorldKind` names): in other worlds the server skips it, and it does not block the island's ore veins or cave display.
The test zoo uses this for a row of objects near the airship in adventures: mushrooms and crystals at z 71, a hanging
crystal and a stalactite at z 74 at height 34, without a ceiling, a large crystal, a barrel and an anvil at z 77.

`seaLevel` and `seaFloorLevel` on an entity named `SeaLevel` set the [sea](Water#in-a-map). Voxel type 50 is a [water](Water) block.

A `yaw` on a device also turns the voxels it occupies, see [Position and rotation](Devices-and-Interaction#position-and-rotation).

`treeType` and `seed` on an entity make it a tree, see [Trees](Trees).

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
