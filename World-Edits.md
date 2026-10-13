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

The client's dig step for one voxel is `FUN_00D23BF0` (the `Dig` voxel action, `DigAction`).
Per-voxel-type values live in the voxel table at `[0x01487BCC]`, one u32 or float per voxel
type `t`:

| Offset | Field | GeoData source |
|---|---|---|
| `+0x8A7C + t*4` | Durability | `SharedVoxelDatas.Durability` |
| `+0x8E7C + t*4` | MiningToughnessTier | `SharedVoxelDatas.MiningToughnessTier` |
| `+0x927C + t*4` | Resistance | `SharedVoxelDatas.Resistance` |

The tool side comes from the performer's combined stats. Stat ids are the indices of the stat
name table at `0x01404A28` (5 MiningPowerTier, 7 VoxelStrength, 0x34 DigLevel). How the
action, character and equipment values combine is set per stat in
`GlobalConstantsPhysicalProperties.PhysicalPropertyStats`:

| Stat | CalculationType | Tool counts |
|---|---|---|
| DigLevel | ActionPlusCharPlusEquipment | only during use |
| MiningPowerTier | ActionTimesCharTimesEquipment | only during use |

One hit:

1. If the combined `MiningPowerTier` (stat 5) is below the voxel's `MiningToughnessTier`, the
   hit does nothing.
2. Otherwise strength = combined `DigLevel` (stat 0x34) × the swing power, and damage =
   `LUT(strength - Resistance)` (`FUN_00C571A0` → `FUN_00DB9090`).
   - The swing power is the float at `[ctx+4]+0x30` (`FUN_00D1D420`). For a replicated action
     the client sets it to the action packet's 0..32 value × 1/32 (`FUN_007D1430`); the
     player's own RunActionList carries the same field, ranged max 0x20, after the direction.
     It was 32 on every swing logged. Other action sources set it to 1.0.
   - The LUT is `GlobalConstantsCombat.VoxelDamage` (`+0x60` of the GlobalConstantsCombat
     object, reader `FUN_00C56D90`): −20 → 5, −10 → 13, 0 → 38, 10 → 63, 20 → 125, 40 → 500,
     linearly interpolated and clamped at the ends. `Dig_NoCancel.DamageLUT` is not used here.
   - `DigAction.ForceZeroDamage` makes the damage 0.
3. Damage accumulates per voxel. The voxel breaks when the total reaches its Durability.

`VoxelStrength` (stat 7) is not used by this step. The pickaxes' `DigLevel` values: Pickaxe_0
(`Tool_Basic_SharpRock`) 5, Pickaxe_1 (`Tool_Basic_Pick`) 10, Pickaxe_2 (`Tool_Light_Pick`) 20;
the player's own (`Creature_Player`) is 0. The pickaxe actions add 0 to `DigLevel` and multiply
the tier by 1.

Example: the sharp rock (DigLevel 5) on Dirt (resistance 5, durability 160): `LUT(0)` = 38, so
the fifth hit breaks it, which matches the client's crack animation. The emulator builds
`Data/ToolStats.txt` (combined DigLevel and tier per tool) with `Tools/maps/make_tool_stats.py`.

`FUN_00A7EC50` and `FUN_00D2FD90` use the same damage rule for the volume build tool
(`Tool_Settler_Generic_VolumeBuild`, `FUN_00D2F4D0`).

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
