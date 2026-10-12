# Test Maps

The emulator loads the map named by `SKYSAGA_MAP` from `Data/` (for example
`SKYSAGA_MAP=TestZoo.json`). Without it, it loads the default map. Player edits of a named map
are saved to `world_edits_<map>`, so they do not mix with the default map's edits.

The original developers' engine is called **Meandros**. Their own test worlds had names such
as `w_creature_test_zoo`: flat islands with one of every creature placed on them.

## Test zoo

`Tools/maps/make_test_zoo.py` writes `Data/TestZoo.json`:

- 6 × 4 × 6 chunks with a grass floor at y = 31.
- A gallery of two-block pillars, one for every diggable voxel type from
  `Data/VoxelStats.txt` except type 0.
- The player spawns just past the gallery.
- Creatures and NPCs stand in rows behind the spawn, 6 voxels apart. By default a small set of
  12; with `--all`, one of every enemy type (every entity type with a
  `clientenemyaicomponent`, one per name with its trailing `_N` removed) plus every
  `HUB_NPC_*`.
- An airship in the far corner.

Voxel type 0 (Dirt) cannot be placed: the server's world store uses 0 for air.

## Map file

| Field | Meaning |
|---|---|
| `mapSizeChunks` | size in 32-voxel chunks |
| `biomeName`, `gameMode` | world settings |
| `voxels` | `x`, `y`, `z`, `block` (voxel type), `meta` |
| `entities` | `name` (entity type from `Entities.json`), `x`, `y`, `z` |
