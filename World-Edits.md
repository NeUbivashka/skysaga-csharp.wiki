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
cracks on its own. It removes the block only when PartialChunkEditsSync sets it to air, so the
server must apply the same rules as the client to decide when a block breaks.

The client's per-hit check is `FUN_00A7EC50`, the damage step is `FUN_00D2FD90`. Per-voxel-type
values live in the voxel table at `[0x01487BCC]`, one u32 or float per voxel type `t`:

| Offset | Field | GeoData source |
|---|---|---|
| `+0x8A7C + t*4` | Durability | `SharedVoxelDatas.Durability` |
| `+0x8E7C + t*4` | MiningToughnessTier | `SharedVoxelDatas.MiningToughnessTier` |
| `+0x927C + t*4` | Resistance | `SharedVoxelDatas.Resistance` |

The tool side comes from the item's `EquippedAction` → `PhysicalProperties.Stat`:
`VoxelStrength` and `MiningPowerTier`. The client combines the character, the action and the
equipment with `ActionTimesCharTimesEquipment`; the character and armour multiply by 1, so the
tool's own values are the result. An empty hand has strength 1 and tier 1.

One hit:

1. If the tool's `MiningPowerTier` is below the voxel's `MiningToughnessTier`, the hit does
   nothing.
2. Otherwise damage = `LUT(VoxelStrength - Resistance)`. The LUT is the action's `DamageLUT`
   (`Dig_NoCancel`: −20 → 0, 0 → 10, 40 → 50), linearly interpolated between points and clamped
   at the ends (`FUN_00DB9090` over the table at `obj+0x60`).
3. Damage accumulates per voxel. The voxel breaks when the total reaches its Durability.

Example: the starter `Tool_Explorer_Generic_Pickaxe_0` (`Tool_Basic_SharpRock`, strength 75,
tier 4) on Dirt (durability 160, resistance 5, tier 2): `LUT(70)` clamps to 50, so the fourth
hit breaks it. On stone (tier 5) the same tool does nothing.

Many higher pickaxes have `VoxelStrength` 0 in `PhysicalProperties`, so their real strength
comes from somewhere else that has not been found yet.

Blocks broken this way go straight into the player's inventory. The item is the first resource
of the voxel's loot: GeoData `Voxels[].LootTable` → `LootTables[].Entries[].LootTableOrList` →
`LootLists[].Entries[].ItemSpec.Resource`. Examples: Dirt and Dirt_Path give Dirt, Grass_Lime
gives Grass, every Stone_* and Rock_* gives Stone, Bark_Brown gives Wooden_Log.

### Placing

A placement swing arrives as the same RunActionList, with the hit voxel and the hit normal. The
new block goes at the hit voxel plus the rounded normal. The block type is the one the item in
hand stands for: the voxel with the same name as the resource (Dirt is voxel 0, Ice 8), otherwise
the lowest voxel whose loot is that resource (Stone is Stone_Blue 2, Wood is Wood_Brown 5, Grass is
Grass_Lime 1).

### Air is 255

Voxel type 0 is Dirt, so a world store must not use 0 for air. The emulator keeps the client's
encoding everywhere: 255 is air in chunk data, in PartialChunkEditsSync and on disk.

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

The emulator does not send UpdateVoxelDamage or RemoveVoxelDamage by default
(`SKYSAGA_VOXEL_DAMAGE=1` turns them on). Even with exact voxel corners the client still
crashes on them, and the cause has not been found. Without them the client draws its own
cracks from its own damage, which already match the rules above.
