# Trees

Alpha 10 (client 36731). How a tree reaches the client, how the emulator grows and cuts one, and what
is still missing.

## Status in the emulator

**This feature needs more work.** Trees appear in the world, can be placed in a map or with a chat
command, can be cut part by part and drop loot. Not every type has been checked in detail.

Known problems and gaps:

| Problem | Details |
|---|---|
| Growth rules are not the original ones | Heights, branch positions and the choice of parts are the emulator's own. The client data only says which parts exist. The original generator was not found. |
| Floating leaves on bamboo | Some leaf parts stand away from the stem. The part placement has not been checked against the client. |
| Roots and tree-type ivy do not grow properly | Their part tables are loaded, but `TreeGrowth.Grow` has no rules for them, so they go through the forest rules. Root has no parts in mesh slots 0 to 2, so nothing is placed. Ivy has them, so it would grow as a wrong trunk-like column. For vines and ivy on blocks see [Vines and ivy](#vines-and-ivy). |
| Trees do not fall | Cutting a part removes only that part. Everything above it stays in the air. |
| `!tree` is lost on restart | Only trees in the map file come back. |
| Fixed materials | All trees use `Wood_Brown` and `Plant_Green`, cactus `Plant_Green` and `Plant_Pink`, in every biome. |
| No regrowth | A cut tree stays cut. |

## Adding a tree to a map

Add an entity named `Tree` with `treeType` and `seed` to the map's `entities`
(see [Test Maps](Test-Maps#map-file)):

```json
{ "name": "Tree", "x": 36, "y": 32, "z": 54, "treeType": "ForestTree", "seed": 11 }
```

| Field | Meaning |
|---|---|
| `x`, `y`, `z` | The root block, the first free block above the ground |
| `treeType` | `ForestTree`, `MountainTree`, `PalmTree`, `BambooTree` or `DesertCactus` |
| `seed` | Any whole number; the same seed gives the same tree. Without it, 0 |

A tree in a map is placed without checking for free space, and replaces what is there. Check the
room yourself: a forest tree can be 16 blocks high and has branches.

`!tree [type] [seed]` grows one at the block you look at. It is refused if a block is in the way.
Without arguments it is a `ForestTree` with a random seed.

## Client data

The part tables come from the client's scene `w_Trees`, the `TreeDefinitionList` record. A copy of the
scene is in `Bundled/36731/w_Trees.d`. `Tools/maps/make_trees.py` writes `Data/Trees.txt`, read by
`TreeTable`:

```
treetype <name> <crc> <part>:<mesh slot>:<mesh name>:<rotation x>:<rotation y>:<rotation z> ...
```

| Type | CRC | Parts | Entity template |
|---|---|---:|---|
| ForestTree | `1ECED691` | 40 | `Tree` |
| DesertCactus | `40A2C416` | 27 | `Tree` |
| MountainTree | `7FDFD891` | 7 | `Tree` |
| PalmTree | `D18D9772` | 43 | `Tree` |
| BambooTree | `B3D5E812` | 38 | `Tree` |
| Vine | `FB39ED26` | 36 | `TreeVine` |
| Root | `19D64D2A` | 42 | `Tree` |
| Ivy, Ivy_Jungle, Ivy_Arctic, Ivy_Desert | `143CEAA8`, `D4F64247`, `1007CB9D`, `4E5C93AE` | 18 each | `TreeIvy` |
| Metal_Deposit | `601FA5C1` | 1 | `TreeMetalOre` |
| Keystone_Deposit | `A09AD0E6` | 1 | `TreeKeystoneOre` |
| Carbon_Deposit | `1E43814C` | 1 | none |

The type names are hashed with the same CRC as item names. The ore deposits in the game use the
sparse component instead, see [Ore Veins](Ore-Veins).

## Vines and ivy

Neither is a block effect. Both are parts of a tree entity. GeoData has no placement rules for them, only `SharedVoxelData.IsValidForIvy` (true for Bark, BedRock, Glass_Voxel, Rock, Stone, Teleporter_Base, Wood), so the original generator decided where they go.

| Entity | Component | `isclimbable` default | `climbfromanyangle` default | `isvoxelowner` default |
|---|---|---:|---:|---:|
| `TreeVine` | `clienttreecomponent` | true | true | |
| `TreeIvy` | `clienttreecomponent` | true | false | |
| `SparseTreeVine` | `clientsparsetreecomponent` | false | false | true |
| `SparseTreeIvy` | `clientsparsetreecomponent` | false | false | false |

Ladders, `Link_Chain` and `Link_Rope` are climbable through `climbablecomponent` instead.

### Vine parts

Each part fills one block, and the model joins the next block. Bounds are about 1 voxel in each direction.

| Parts | Mesh | Use |
|---|---|---|
| 23, 24 | `ScatterVineStraight` | vertical |
| 19, 20, 21, 22 | `ScatterVineStraight` | horizontal |
| 25 to 30 | `ScatterVineEnd` | end of a chain; 30 tested at the bottom of a hanging vine |
| 3 to 14, 31 to 34, 43 to 46, 50 to 53 | `ScatterVineCorner` | turns, not tested in a chain |

The cell of each part must be voxel 19 `Tree`, otherwise the vine has no collision and takes no hits. In a map:

```json
{ "name": "Tree", "x": 16, "y": 13, "z": 97, "treeType": "Vine", "seed": 1 }
```

`TreeGrowth.GrowVine` hangs a chain downward from that block: part 23, then part 30 at the bottom, 6 or 7 parts long. The length is an emulator choice. Tested in game: the player climbs it, a part breaks and drops a green vine (`Vine_LootTable`), and the parts below stay hanging. Client 36731 has no code or data found for parts falling with their support: `PartsDestroyed` is synced per part, and no constant or string for it was found, so the original behaviour is not known.

`SparseTreeVine` draws the same parts as a decoration and cannot be climbed, as its data says:

```json
{ "name": "SparseTreeVine", "x": 24, "y": 7, "z": 97, "treeType": "Vine", "materials": ["Plant_Green"],
  "sparseParts": [ { "x": 24, "y": 13, "z": 97, "part": 23, "facing": 0 } ] }
```

### Ivy on a block

A `SparseTreeIvy` part stands in the block it covers, like an [ore vein](Ore-Veins), and the part's original voxel type is that block. It adds no collision. Part numbers:

| Mesh | Rotation (0,-90,0) | (0,90,0) | (0,180,0) | (0,0,0) | (90,0,0) | (-90,0,0) |
|---|---:|---:|---:|---:|---:|---:|
| `ScatterIvy_A` | 19 | 20 | 21 | 22 | 23 | 24 |
| `ScatterIvy_B` | 25 | 26 | 27 | 28 | 29 | 30 |
| `ScatterIvy_C` | 31 | 32 | 33 | 34 | 35 | 36 |
| Side of the block | +X | -X | +Z | -Z | top | bottom |

Checked in game on single stone blocks with air on every side, in `Data/TestZoo.json` at y 9, z 85, 88 and 91.

`Ivy_Jungle`, `Ivy_Arctic` and `Ivy_Desert` have the same part numbers.

## Entity on the wire

The entity has `clienttreecomponent`, `materialcompositioncomponent` and `transformcomponent`.

| Parameter | Sync index | Encoding | Value |
|---|---:|---|---|
| `climbfromanyangle` | 0 | 1 bit | not set by the emulator |
| `description` | 2 | escaped count (escape 0x7F), then parts | the tree |
| `highlightduringftue` | 3 | 1 bit | not set |
| `isclimbable` | 4 | 1 bit | not set |
| `materiallist` | 5 | see [Entity Sync](Entity-Sync) | the two materials |
| `partsdestroyed` | 6 | escaped count (escape 0x7F), 1 bit each | one per part |
| `treetype` | 8 | presence bit, full-width u32 | the type's CRC |

The transform's position is the root block's corner.

Each part:

| Field | Encoding | Meaning |
|---|---|---|
| Part type | ranged max 0x38 | id from the type's table |
| Direction from parent | ranged max 7 | see below |
| Parent index | ranged max 0x7F, value + 1 | index in this list; 0 on the wire means no parent |
| Facing direction | ranged max 7 | the emulator sends 0 |
| Is decoration | 1 bit | leaves, flowers: shares its parent's block |
| Original voxel type | 8 bits | the emulator sends 19 |

A part's block is its parent's block plus the direction:

| Direction | Offset | Direction | Offset |
|---:|---|---:|---|
| 0 | +X | 4 | +Y |
| 1 | −X | 5 | −Y |
| 2 | +Z | 6 | same block |
| 3 | −Z | 7 | +Y |

Each block must also be voxel 19, `Tree` (durability 175, resistance 5, mining tier 3), so the tree
is solid and can be dug. The server sends these with PartialChunkEditsSync and does not save them
(`MapChunkManager.SetVoxelUnsaved`).

## Growth rules

**All of this is the emulator's choice** (`TreeGrowth`). Random numbers come from `new Random(seed)`, in
.NET's sequence.

| Type | Rule |
|---|---|
| ForestTree, MountainTree | Height 7 to 15. Base from mesh slot 0 or 1, trunk from slot 2, top from slot 8, top leaves from slot 12. Junctions from slots 7 and 4 take turns, every 2 to 3 levels from level 3 or 4. Arms use slots 9 and 10, end leaves slot 15, trunk leaves slots 13 and 14. MountainTree has no junctions, so it gets rings of leaves from a third of its height. |
| PalmTree | Height 4 to 8 above the base. `ScatterPalmTreeBase*`, `ScatterPalmTreeMid`, `ScatterPalmTreeTop*`, then four `ScatterPalmTreeLeaf*` fronds at yaw 0, 90, 180 and −90. |
| BambooTree | Height 5 to 9. One yaw for the whole stem. `ScatterBambooTreeLeafMid*` on every second level from level 2, then a crown like the palm's. |
| DesertCactus | Height 4 to 7. One junction with a corner and 1 to 2 upright pieces, a flower on the arm and a cap on the top. |

Junction meshes decide the arms, before the part's yaw is applied:

| Mesh slot | Arms |
|---:|---|
| 3 | −Z |
| 4 | +Z, −Z |
| 5 | +X, −Z |
| 6 | −X, +Z, −Z |
| 7 | +X, −X, +Z, −Z |

## Cutting

A hit on a tree reaches the normal dig path of [World Edits](World-Edits#digging):
`WorldManager.IsDugEntity` lets [RunActionList](Client-RPCs#29-runactionlist) with this entity as the
target through instead of treating it as an attack. Damage and healing work as for any block, see
[Voxel Damage](Voxel-Damage).

When the block breaks, `ResourcePickups` asks `WorldManager.CutTreeBlock`. It sets that part in
`partsdestroyed` and returns the loot table:

| Type | Loot table |
|---|---|
| DesertCactus | `Tree_Cactus_LootTable` |
| BambooTree | `Bamboo_LootTable` |
| others | `Tree_Trunk_LootTable` |

The break is saved as a normal voxel edit. When the map loads again, a part whose block has a saved
edit and is no longer voxel 19 is sent as already destroyed, so cut trees stay cut.

## To finish this feature

1. Find the client's or the original tools' growth rules, or compare with screenshots of the real game.
2. Check part placement on bamboo against the meshes.
3. Add rules for vines, roots and ivy; `TreeVine` and `TreeIvy` have `isclimbable` on by default.
4. Decide what happens to parts above a cut one.
5. Pick materials by biome.
