# Test Maps

The emulator loads the map named by `SKYSAGA_MAP` from `Data/`. Without it, it loads the test
zoo, `TestZoo.json`; `SKYSAGA_MAP=WorldMap.json` loads the old default island. Player edits are
saved per map to `Data/Saves/voxel_edits_<map>.json`.

The original developers' engine is called **Meandros**. Their own test worlds had names such
as `w_creature_test_zoo`: flat islands with one of every creature placed on them.

## Test zoo

`Tools/maps/make_test_zoo.py` writes `Data/TestZoo.json` (floor four voxels deep, y 28..31, see [Health and Death](Health-and-Death#hanging-over-the-void)):

- 6 × 4 × 6 chunks with a grass floor at y = 31.
- A gallery of two-block pillars, one for every diggable voxel type from
  `Data/VoxelStats.txt` except type 0.
- A `Player` marker just past the gallery. The server ignores it: players arrive at the airship.
- Creatures and NPCs stand in rows behind the spawn, 6 voxels apart. By default a small set of
  12; with `--all`, one of every enemy type (every entity type with a
  `clientenemyaicomponent`, one per name with its trailing `_N` removed) plus every
  `HUB_NPC_*`.
- The small set for 36731 is the four hub NPCs, `Forest_Chicken` and
  `Forest_Skitterling_Fighter_0`, the only hostile creature. With [creature AI](Creature-AI) on,
  the skitterling stands 20 voxels further from the spawn than the rest.
- In the small set, `Forest_Chicken` stands two voxels from where the skitterling's column
  starts, with six more chickens in a row towards the NPCs, one voxel apart, one per mental state from
  Stun to Vulnerable. All creatures and NPCs of the small set face the spawn (yaw 180).
- An airship on the ground behind the creature rows.
- Seven damaged Stone blocks near the airship, x 14 to 26 in steps of 2, y = 32, z = 54, health 219 down to 31
  ([Voxel Damage](Voxel-Damage#status-in-the-emulator)).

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

`treeType` and `seed` on an entity make it a tree, see [Trees](Trees).
