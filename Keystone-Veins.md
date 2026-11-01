# Keystone veins

Keystone veins are ore deposits that drop `Keystone_Fragment` when mined. The server adds them to
new home islands. Client build 36731, Alpha 10.

## What is from the client and what is an emulator choice

| Part | Source |
|---|---|
| Entity template `SparseTreeKeystoneOre`, tree type `Keystone_Deposit` | Client, `Entities.json` and `w_Trees` |
| Part type 0, the only part `Keystone_Deposit` defines | Client, `TreeDefinitionList` |
| Loot table `OreSeam_Keystone_LootTable`, list `Ore_Keystone_Loot` | Client, GeoData |
| Fragment material taken from the vein's material list | Client loot data uses the entity material |
| Four veins of three blocks each near the player start | Emulator choice |
| Voxel `Stone_Blue` (id 2) under each part | Emulator choice |
| Facing value 2 | Emulator choice |
| Mining through the normal dig path, with stone durability | Emulator choice |

## Placement

`InitialKeystoneVeins.AddToNewIsland` runs when `WorldCatalog.HomeIsland` creates an island, so existing islands do not
get veins.

1. Read the template's `voxels`, `entities` and `mapSizeChunks`. A chunk is 32 blocks.
2. Find the `Player` entity. Without one no veins are added.
3. Walk square rings around the start, radius 6 to 32. A candidate is three blocks in a row along +X at the start's
   height.
4. Every candidate block must:
   - be empty, with an empty block above it and a solid block below it;
   - be more than 2 blocks from every template entity on each axis (a block fails when it is within 2 on all three);
   - not touch a vein already chosen on the same Z row.
5. Stop at 12 blocks. With fewer than 12, nothing is added and the server logs it.

The materials go in order, one per vein: `Forest`, `Desert`, `Jungle`, `Mountain`.

## Storage

Each block makes two rows in one transaction with the new world:

| Table | Columns | Notes |
|---|---|---|
| `voxel_edits` | `world_id, x, y, z, block` | `block` is 2 |
| `keystone_veins` | `world_id, x, y, z, material` | Key is `world_id, x, y, z`; `material` is the name's CRC; rows cascade with the world |

## Entity on the wire

On world load, `WorldManager.LoadKeystoneVeins` spawns one entity per row, only if the voxel at that position is still 2.

`ClientSparseTreeComponent` fields:

| Parameter | Encoding | Value |
|---|---|---|
| `description` | Escaped count (escape 65535), then parts | One part |
| `treetype` | Presence bit, u32 | CRC of `Keystone_Deposit` |
| `partsdestroyed` | Escaped count (escape 65535), one bit each | `false` |
| `trunkloottable`, `decorationloottable` | Ranged index, 640 tables | Not sent |
| `highlightduringftue`, `isclimbable`, `climbfromanyangle`, `isvoxelowner` | One bit each | `isvoxelowner` true |

Each part is:

| Field | Encoding | Value |
|---|---|---|
| Position and size profile | u32: profile in bits 26-31, packed coordinates in bits 0-25 | Profile 0 |
| Part type | Ranged, max 56 | 0 |
| Facing | Ranged, max 7 | 2 |
| Is decoration | 1 bit | false |
| Original voxel type | 8 bits | 2 |

Packed coordinates are `((y * dimZ + z) * dimX + x) & 0x03FFFFFF`. Profile 0 has `dimX` and `dimZ` of 192. Profile 30
writes no coordinates. The dimensions for each profile are the `SizeProfiles` table in `ClientSparseTreeComponent`.

The material list holds one optional u32: the vein's material CRC.

## Mining

The client's swing arrives as [RunActionList](RPC-Ordinals) with the vein's entity as the target and the block in the
voxel fields. The server treats it as a dig when the target is a vein and the voxel flag is set, not as an attack:

1. Build access, tool tier, durability and dig damage work as for any voxel, using the stats of voxel 2.
2. When the block breaks, the voxel becomes air and `voxel_edits` stores it.
3. `ResourcePickups.SpawnFromVoxel` calls `TakeKeystoneVein`, which removes the `keystone_veins` row.
4. The entity is removed and `EntityRemoved` is broadcast.
5. `OreSeam_Keystone_LootTable` is rolled. Entity-material slots get the vein's material. The block's own stone does
   not drop.

## Implementing this

1. Add the table and the placement step to island creation.
2. Spawn the entities after the voxel edits are applied.
3. Register the sparse tree component so the four template parameters above sync.
4. Route swings with a vein target into the dig path.
5. Replace the block's normal drop with the vein loot.
