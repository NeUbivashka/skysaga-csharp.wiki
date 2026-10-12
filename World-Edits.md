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

## UpdateVoxelDamage

RPC 32, wire id `A6`, server to client, reader `FUN_00801C20`. Shows the cracks on a voxel.

| Field | Bits | Encoding |
|---|---:|---|
| damageId | 32 | full-width u32, chosen by the server; RemoveVoxelDamage refers to it |
| amount | 15 | ranged max 0x7FFF, the total damage so far |
| entityId | 32 | full-width u32 |
| sourceId | 32 | full-width u32, the attacker |
| position | 49 | X 17, Y 15, Z 17 (see [Packet Format](Packet-Format#fixed-point-values)) |
| timestamp | 64 | big-endian (`FUN_00C715B0`) |

Total 224 bits, 29 bytes with the id.

The client keeps a damage record per voxel. It divides `amount` by the voxel type's durability
(`[0x01487BCC] + 0x8A7C + type * 4`) and plays the `cMorphPlayback` crack animation at that
fraction (`FUN_00A52390`).

**The position must be the exact voxel corner.** The record stores integer voxel coordinates,
and when it is cleaned up (`FUN_00A524F0`) the client looks up the chunk at those coordinates
(`FUN_007653A0`) and dereferences it without a check. Sending the voxel centre (x + 0.5)
rounded into the next voxel, landed in a chunk the client did not have, and crashed it with an
access violation at `0x0082CDE3` reading `0x3C0`.

RemoveVoxelDamage, RPC 33, wire id `A7`: one full-width u32, the damageId.
