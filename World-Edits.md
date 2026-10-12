# World Edits

## PartialChunkEditsSync

RPC 14, wire id `94`, server to client. Reader `FUN_007F8A60`. Sets voxels inside one chunk.
A chunk is 32 × 32 × 32 voxels.

| Field | Bits | Encoding |
|---|---:|---|
| chunk X | 6 | ranged max 32 (`FUN_007D6A30`, the same reader as ChunkSync) |
| chunk Y | 3 | ranged max 7 |
| chunk Z | 6 | ranged max 32 |
| edit count | 4 | escaped count, escape 8 (`FUN_007E79B0`) |
| edits | varies | see below |
| unknown | 1 | |

### Edit

Reader `FUN_007EA150`, coordinates `FUN_007E6910`.

| Field | Bits | Encoding |
|---|---:|---|
| voxel | 8 | the new voxel type. 255 is air |
| coordinate count | 4 | escaped count, escape 8 |
| per coordinate | 18 | X, Y, Z inside the chunk, ranged max 0x20 each (`FUN_007D6B20`) |

Removing one voxel takes 15 + 4 + 8 + 4 + 18 + 1 = 50 bits, 8 bytes with the id.

## Digging

The client sends [RunActionList](Client-RPCs#29-runactionlist) for each swing and draws the
cracks on its own. It removes the block only when PartialChunkEditsSync sets it to air.

Block durability and tool strength come from GeoData:

| Source | Field | Example |
|---|---|---|
| `SharedVoxelDatas` | `Durability`, `MiningToughnessTier` | Dirt: 160, tier 2 |
| item `EquippedAction` → `PhysicalProperties.Stat` | `VoxelStrength`, `MiningPowerTier` | `Tool_Explorer_Generic_Pickaxe_0` (`Tool_Basic_SharpRock`): 75, tier 4 |

So the starter pickaxe breaks dirt on the third hit. The server currently uses these two dirt
and pickaxe values for every block.

The UpdateVoxelDamage (32) and RemoveVoxelDamage (33) RPCs exist, but the client does not need
them to break a block.
