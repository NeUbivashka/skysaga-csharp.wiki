# Ore veins

Ore veins are deposits that drop `Keystone_Fragment` or `Metal_Ore` when mined. Every home island has 17 veins of three
blocks each, and mined veins come back when a player enters the empty island. Client build 36731, Alpha 10.

## How the original placed ore

The placement described on this page is the emulator's own, made for testing. It does not reproduce the original, and neither does the return of mined veins: that was added on request for testing and is to be removed.

**No ore block exists.** None of the 147 voxel types in GeoData is an ore, and no voxel's loot table is an ore table. Ore is only the entities `SparseTreeKeystoneOre` and `SparseTreeMetalOre`, whose `isvoxelowner` default is true. Their meshes `o_ore_Metal_Deposit` and `o_ore_Keystone_Deposit` are centred and about 1.25 voxels wide, slightly larger than the block they stand in.

**No shipped map exists.** The client holds no levels: the server sends chunks. The `FeatureLists` that the world generator used are not in GeoData, and `OreSeam` does not occur in any of the 129,318 extracted resource files. `Bundled/36731/Worlds` holds placeholders from the emulator's base, flat and without ore.

**The generator had an ore feature.** `OreSeam` is a feature type next to `Tree`, `Lake` and `Dungeon` (enum names at `0x01369048`). Its reader `FUN_00D80B60` gives the fields, but no values are available:

| Field | Type |
|---|---|
| `VoxelType` | voxel reference |
| `MinVoxelMiningToughness` | integer |
| `MinVoxels`, `MaxVoxels` | integer |
| `TreeType` | reference |
| `CreateOreEntity` | bool |
| `OreReplacementRule` | reference to `OreReplacementList` |
| `LootTable` | reference |
| `ItemSpec` | item |
| `AdditionalParameters` | string |

`OreReplacementList` in GeoData has two rows:

| Rule | `ValidReplacementVoxels` |
|---|---|
| `DefaultOre` | `Rock` |
| `Hexapus` | `Sand`, `Mud` |

**Inferred from these names, not traced in code:** a seam replaces blocks of the rule's voxels inside existing terrain, from `MinVoxels` to `MaxVoxels` of them. With `CreateOreEntity` it creates the ore entity of `TreeType` on them. Without it the seam is only plain blocks, which fits the `Hexapus` rule, as Hexapus is an ordinary voxel. So ore would sit in rock, including underground, rather than stand on the surface. Seam counts, sizes and depths are unknown. The generator code itself was not found in the client.

## What is from the client and what is an emulator choice

| Part | Source |
|---|---|
| Entity templates `SparseTreeKeystoneOre`, `SparseTreeMetalOre` | Client, `Entities.json` |
| Tree types `Keystone_Deposit`, `Metal_Deposit` | Client, `w_Trees` |
| Part type 0, the only part these tree types define | Client, `TreeDefinitionList` |
| Loot tables `OreSeam_Keystone_LootTable`, `OreSeam_Metal_LootTable` | Client, GeoData |
| Drop material taken from the vein's material list | Client loot data uses the entity material |
| Number of veins, their materials and their positions | Emulator choice |
| Voxel `Stone_Blue` (id 2) under each part | Emulator choice; the `DefaultOre` rule names `Rock` |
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

On `TestZoo`, with spawn (96,32,22) and a map of 192×128×192, all 51 blocks fit within radius 13 of a fresh island. That was measured before the map moved down to sea level, where the spawn is (96,7,22), and it was not measured again.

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

## Cave display

**Emulator choice:** islands get a small set of cave objects for tests and decoration. The original game's placement of
these objects on home islands is not known. Code: `SkySaga.Data/InitialCaveDisplay.cs`.

**When it runs**
- New island: `WorldCatalog` calls `AddOreVeins` with the display on.
- Existing island: `WorldManager` calls `WorldStore.EnsureCaveDisplay` before `LoadSavedEdits` on persistent worlds. It
  returns at once when `World.CaveDisplayPlaced` is true, so it runs once per island and does not come back when mined.
  The flag is set even if no space was found. Migration `20261101200904_CaveDisplayPlaced` adds the column.

**Vein crystals:** up to 4 `Cave_Crystal_Clump_A_Lit` go next to the middle block of the first veins, within 4 voxels,
with jewels from `Jewels`, unless the island already has an unowned one.

**Where the display goes**
- Search around the arrival point, the map's `Airship`, or the `Player` entity without one, at radius 7 to 32. The first
  corner that fits wins, and the server logs it.
- A corner fits when, in the whole 15 x 7 area and 5 voxels high: the blocks below are solid and the space is empty, it
  is more than 6 voxels from the arrival point on one axis, more than 2 voxels from a map entity, and more than 1 voxel
  from a vein or a vein crystal.
- Map entities with `onlyIn` for another world kind do not count, see [Test Maps](Test-Maps).

**Layout from the corner (x, y, z).** Everything is a placed device without an owner unless noted.

| Offset | Object | Materials |
|---|---|---|
| x, z | `Mushroom_Cave_A` | `Food_Green` |
| x+2, z | `Mushroom_Cave_B` | `Food_Green` |
| x+4, z | voxel 136 | |
| x+6, z | voxel 137 | |
| x+8+2i, z, i 0..3 | `Cave_Crystal_Clump_A_Lit` | Green, Orange, Purple, White jewel |
| x+2+3i, z+1, i 0..4 | `Cave_Crystal_Clump_A` | Green, Orange, Purple, White, Blue jewel |
| x+1+2i, z+3, i 0..6 | one Stone voxel at y+4, hanging from it `Stalactite_Small`, `_Medium`, `_Large`, `Stalactite_Ice_Small`, `_Medium`, `_Large`, `Cave_Crystal_Hanging_A` | `Stone_Blue` for stone, none for ice, `Jewel_White` + `Stone_Blue` for the crystal |
| x+2+3i, z+6, i 0..4 | `Cave_Crystal_Clump_Large` | White, Green, Orange, Purple, Blue jewel |

A hanging object's y is the ceiling minus its height in voxels (1, 2 or 3; the crystal 2), and its face is 3. Floor objects
use face 2. What they drop is in [Devices and Interaction](Devices-and-Interaction#what-a-device-drops).

Seen in game on one island: the objects appear and drop their loot. How the hanging objects sit against the ceiling was
not checked closely.
