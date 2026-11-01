# Ore veins

Ore veins are deposits that drop `Keystone_Fragment` or `Metal_Ore` when mined. Every home island has 17 veins of three
blocks each, and mined veins come back when a player enters the empty island. Client build 36731, Alpha 10.

## What is from the client and what is an emulator choice

| Part | Source |
|---|---|
| Entity templates `SparseTreeKeystoneOre`, `SparseTreeMetalOre` | Client, `Entities.json` |
| Tree types `Keystone_Deposit`, `Metal_Deposit` | Client, `w_Trees` |
| Part type 0, the only part these tree types define | Client, `TreeDefinitionList` |
| Loot tables `OreSeam_Keystone_LootTable`, `OreSeam_Metal_LootTable` | Client, GeoData |
| Drop material taken from the vein's material list | Client loot data uses the entity material |
| Number of veins, their materials and their positions | Emulator choice |
| Voxel `Stone_Blue` (id 2) under each part | Emulator choice |
| Facing value 2 | Emulator choice |
| Mining through the normal dig path, with stone durability | Emulator choice |
| Veins returning on entry, rows kept after mining | Emulator choice |
| Adding veins to existing islands when they load | Emulator choice |

`Carbon_Deposit` is also in `w_Trees`, but the client has no entity template or loot table for it, so it is not placed.

## Vein list

`InitialOreVeins.Veins` assigns the veins in this order. Materials are stored as the CRC of the name.

| Kind | Entity | Tree type | Materials |
|---|---|---|---|
| `Keystone` (0) | `SparseTreeKeystoneOre` | `Keystone_Deposit` | `Forest`, `Desert`, `Jungle`, `Mountain` |
| `Metal` (1) | `SparseTreeMetalOre` | `Metal_Deposit` | `Metal_Black`, `Metal_Blue`, `Metal_Brown`, `Metal_Cyan`, `Metal_Green`, `Metal_Grey`, `Metal_Lime`, `Metal_Orange`, `Metal_Pink`, `Metal_Purple`, `Metal_Red`, `Metal_White`, `Metal_Yellow` |

## Placement

Two calls run `InitialOreVeins.AddToIsland`:

- `WorldCatalog.HomeIsland`, when it creates an island.
- `WorldCatalog.EnsureOreVeins`, when an island world loads and has no `ore_veins` rows. A client can enter an island by
  its saved world id without going through `HomeIsland`, so this call is what covers existing islands. It reads the
  template version the island was created from.

The steps are:

1. Read the template's `voxels`, `entities` and `mapSizeChunks`. A chunk is 32 blocks. Block 255 is air.
2. Apply the island's `voxel_edits` to the voxel set: block 255 removes a voxel, any other block adds one.
3. Add the positions of the island's `placed_devices` to the entity positions.
4. Find the `Player` entity. Without one no veins are added.
5. Walk square rings around the start, radius 8 to 48. A candidate is three blocks in a row along +X at the start's
   height.
6. Every candidate block must:
   - be inside the map;
   - be empty, with an empty block above it and a solid block below it;
   - be more than 2 blocks from every entity on at least one axis (a block fails when it is within 2 on all three);
   - be more than 4 blocks from every chosen vein block on X or Z (a block fails when it is within 4 on both).
7. Stop at 51 blocks. With fewer than 51, nothing is added and the server logs it. An island in that state is tried again
   on its next load.

On `TestZoo`, with spawn (96,32,22) and a map of 192×128×192, all 51 blocks fit within radius 13 of a fresh island.

## Storage

Each block makes two rows, saved together:

| Table | Columns | Notes |
|---|---|---|
| `voxel_edits` | `world_id, x, y, z, block` | `block` is 2; an existing edit at that position is updated |
| `ore_veins` | `world_id, x, y, z, kind, material` | Key is `world_id, x, y, z`; `kind` is 0 or 1; `material` is the name's CRC; rows cascade with the world |

Migration `OreVeins` renames the earlier `keystone_veins` table and adds `kind` with default 0, so existing rows stay
keystone veins.

## Spawning and returning

`WorldManager.RestoreOreVeins` reads the world's rows and calls `SpawnOreVein` for every position that has no live entity.
It runs in two places:

- When the world loads, after saved voxel edits and devices are applied.
- In `WorldInstance.Join`, when the world has no connections, before the joining player is added. Chunks and entities are
  sent later, so that player receives the restored state in the first sync.

Veins do not return while a player is on the island.

`SpawnOreVein` looks at the voxel at the vein's position:

| Voxel | Result |
|---|---|
| Air, no device at this position | Set to block 2 through `SetVoxel`, which saves the edit over the stored air, then spawn |
| Block 2 | Spawn |
| Any other block, or air with a device | No entity. The position is checked again on the next restore |

So a player block in a mined hole keeps the vein away until the block is removed and the player enters again.

## Entity on the wire

`ClientSparseTreeComponent` fields:

| Parameter | Encoding | Value |
|---|---|---|
| `description` | Escaped count (escape 65535), then parts | One part |
| `treetype` | Presence bit, u32 | CRC of the tree type |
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

Voxel 2 has durability 250, resistance 10 and tier 5. `Tool_Explorer_Generic_Pickaxe_0` is tier 4 and cannot mine it;
`Tool_Explorer_Generic_Pickaxe_1` is tier 5 and can.

The client's swing arrives as [RunActionList](RPC-Ordinals) with the vein's entity as the target and the block in the
voxel fields. The server treats it as a dig when the target is a vein and the voxel flag is set, not as an attack:

1. Build access, tool tier, durability and dig damage work as for any voxel, using the stats of voxel 2.
2. When the block breaks, the voxel becomes air and `voxel_edits` stores it.
3. `ResourcePickups.SpawnFromVoxel` calls `TakeOreVein`, which forgets the live entity. The `ore_veins` row stays.
4. The entity is removed and `EntityRemoved` is broadcast.
5. The loot table is rolled: `OreSeam_Keystone_LootTable` for `SparseTreeKeystoneOre` (`Keystone_Fragment`), otherwise
   `OreSeam_Metal_LootTable` (`Metal_Ore`). Entity-material slots get the vein's material. The block's own stone does
   not drop.

## Implementing this

1. Add the table and the placement step to island creation, and run placement on load for islands with no rows.
2. Spawn the entities after the voxel edits and devices are applied.
3. Register the sparse tree component so the parameters above sync.
4. Route swings with a vein target into the dig path.
5. Replace the block's normal drop with the vein loot.
6. Keep the rows when a vein is mined, and restore missing veins when a player joins an empty world.
