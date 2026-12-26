# Devices and Interaction

Alpha 10 (client 36731). Placeable items, interacting with entities, chests and the stack rules
the client applies to inventories.

## Placing a device

Items whose `EquippedAction` is a `Create_*` action (`Create_Device`, `Create_DeviceOnFloor`,
`Create_Entity`, `Create_EntityOnFloor`, `Create_VoxelProp`) place an entity. The client draws the
placement preview itself. On use it sends [RunActionList](Client-RPCs#29-runactionlist) for the
action's OnActiveWindowEntered list, with the hit voxel and the hit normal, and nothing else. The
server creates the entity. 642 resources in 36731 work this way; the entity has the resource's
name. `EntityBlueprint` is the type of the item in the inventory, not of the placed entity: a
`Door_Single_A` item is a `LogicNetworkInventoryItem`, the placed door is a `Door_Single_A` of
2 × 3 voxels. Placing doors and `Hanging_Painting_A` is seen in the client. Doors
open and close, see [Doors](#doors); the signals are in [Logic network](#logic-network). `LogicNetwork_Network_Delay_HalfSec` and
`LogicNetwork_Output_SoundEmitter` have no entity of their own and cannot be placed.

Aiming at another device works the same way: the client sends that device as the target, along with the hit voxel and normal. The server treats it as a placement when the item is placeable, the action list has a create action and no attack, and the target is a device. A torch's list also has an attack, so a swing at a device stays an attack.

The voxels a device occupies are the mesh's `VoxelOccupancy` in GeoData
(`ExportedEntityInfos[entity].Mesh` → `ExportedMeshInfos[mesh].VoxelOccupancy`). Camp_Fire
occupies X −1..0, Z −1..0; Chest_Generic_Major X −1..0.

**Facing.** The client's preview turns with the player, and RunActionList carries no yaw, so the server works it out: the last look yaw from SetLookAtDirection plus 180, rounded to a quarter turn, so the device faces the player. The value is saved in `placed_devices.yaw`, and the voxels and origin turn with it. Only 0, 90, 180 and -90 are used, the angles the client's voxel matrix supports. Devices with `clientdynamicplaceagainstwallcomponent` and wall dressings keep their own rules, below. Checked in game against the preview. The preview code itself was not traced.

**Thin devices (emulator choice).** Some meshes list two cells on an axis where the model is under one block thick: `Window_Stone_A` lists Z −1 and 0 with a size of 0.39. The client's placement preview shows such a window in the middle of the aimed block. Taken literally, the two solid cells also make an invisible wall the player can stand on. `Tools/maps/make_devices.py` therefore reduces that axis to one cell, offset 0, so the origin is the middle of the block and only that block is solid. This changes 22 rows of `Data/Devices.txt`. The preview's frame is drawn by the client and was not traced in code.

The server has to set three things or the device is wrong in the client:

| What | Where | Without it |
|---|---|---|
| Materials | `clientpickupcomponent.inventoryitemspec`: the item's table index and materials, the same as the airship | the mesh is drawn purple (untextured) |
| Collision | the device's linked voxels written into the world and sent as [PartialChunkEditsSync](World-Edits) | no collision |
| Hitbox | the same voxels sent in `clientvoxellinkcomponent.voxels` | hits and digging pass through the device and break the block behind |

Generated chests such as `Chest_Big` are not devices, but also need materials. A map entity that is not a device gets
`inventoryitemspec` when `Data/Materials.txt` has a row for it, and keeps its loot fountain flag.

The entities `Chest` and `ChestMinorLootPvP` have no Resource, so no item and no materials. The second one's mesh is
`o_devi_placeholder_gen`, the client's own "Generic Device Placeholder" box. They should not be placed in maps.

Voxel type 39 is GeoData voxel `Entity` (`VoxelIndex` 39, shared data `Entity`: solid, not
rendered, not diggable, `IsEntity`). 410 device types have an empty `voxels` list in
`Entities.json` but a `voxeltype`; for those the voxels are the mesh's `VoxelOccupancy` cells with
that type.

### clientvoxellinkcomponent

The client reads it from entity sync. SyncData vtable `0x0135310C`, reader `FUN_00CB9A10`.
Bindings in order (`FUN_00B14C70`):

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | voxels | count ranged max 200 (8 bits), at 200 a bit and a full-width u32 count (`FUN_00BB9AF0`); then per voxel X, Y, Z each ranged max 30 storing offset + 15 (5 bits, `FUN_00CB9430`), and the voxel type (8 bits) |
| 1 | voxeltype | 8 bits |
| 2 | canreplacevoxelsofentityid | u32 (`FUN_00BCCF00`) |
| 3 | voxellinkparams | GeoData `VoxelLinkComponentData` reference (`FUN_00CB9520`) |
| 4 | populatedfrommeshdata | 1 bit |

When the list arrives the client maps each voxel (offset from the entity's voxel) to the entity
(`FUN_00CB8210`); a hit on such a voxel targets the entity. Camp_Fire has its list in the client's
own entity defaults, so it was hit even before the server sent the list; Christmas_Snowman and
Coffer_Tudor (empty defaults) were not.

## Position and rotation

A map entity has `x`, `y`, `z` and `yaw` (degrees, 0 faces +Z). The size comes from the mesh: `VoxelOccupancy` gives the occupied voxels as offsets, and `Bounds` and `Size` the model size in voxels.

**Which voxel the client uses.** `FUN_00CB8B60` turns each linked voxel offset into a world voxel:

```
anchor.x = floor(position.x + 0.25 * (sin yaw + cos yaw))
anchor.y = floor(position.y)
anchor.z = floor(position.z + 0.25 * (cos yaw - sin yaw))
```

The order of sine and cosine was not read from the code: it follows from which window hits were accepted in a test.

The offset is rotated by the matrix from `FUN_00CC5320`, applied in `FUN_00CC5460`:

| Yaw | Offset (x, z) becomes |
|---:|---|
| 0 | (x, z) |
| 90 | (z, -x) |
| 180 | (-x, -z) |
| -90 | (-z, x) |

For any other angle the matrix stays zero. `FUN_00CC5460` (axis mode 1, set by `FUN_00CB8B60`) computes x' = m1·x + m2·z and z' = m3·x + m4·z and leaves y alone, so every offset collapses onto the anchor column at its own height: (dx, dy, dz) becomes (0, dy, 0). The model turns to any angle, but a device of several voxels has to use a multiple of 90. The server must write the same voxels into the world, or hits and collision miss.

**Model origin.** Horizontally the middle of the occupied voxels, vertically their bottom. This does not hold for wall and ceiling decorations, see [Mounted and hanging decorations](#mounted-and-hanging-decorations). `Window_Boarded_1x1x1` occupies Z -1 and 0, and its `Bounds` are X -0.5 to 0.5, Y 0 to 1, Z about -0.2 to 0.2.

**In the emulator.** The voxel a map entity or a placed device names is its anchor, the cell of offset (0, 0, 0). `DeviceTable.Origin` turns it into the transform: Y is the anchor's Y; on X and Z an axis where the footprint is an odd number of cells wide gets the middle of the anchor cell (+0.5), an even one the anchor's low edge (+0), whatever the yaw (at 90 and −90 the two axes swap). Tested in game with `Window_Stone_A` at yaw 0, 90, 180 and 270, and with `Camp_Fire` and `Reward_Banner_BuildCake` against the client's preview.

## Mounted and hanging decorations

31 of the placeable footprints in `Data/Devices.txt` do not contain offset (0, 0, 0): wall shields,
tapestries, banners, hanging lamps, posts, webs and a stalactite. This section says what their
cells mean.

### No mount field

Nothing in the 36731 data says how such an entity is mounted:

- 30 of the 31 use `Create_Entity` → voxel action `CreateEntity`, category CreateEntityAction,
  `MustBeOnFloor` false; `Reward_Banner_CommunityReward` uses `Create_Entity_BoundReward`, which
  has no voxel action. `MustBeOnFloor` true exists only on `CreateEntityOnFloor` and
  `CreateDeviceOnFloor` (one resource in 36731).
- None of them has `clientdynamicplaceagainstwallcomponent`. That component (42 entities) points
  into `DynamicPlaceAgainstWallDatas`, which has six entries: `Generic_DownAndUp`,
  `Generic_OutFromFace_Floor`, `Generic_OutFromFace_Wall`, `Generic_OutFromFace_Wall_Arrow`,
  `Generic_UpAndDown` and `Tool_Explorer_Generic_Torch`. All have `EntitiesCountAsWalls` true. Its
  users are cornices, roof tiles, steps, arrow signs, switches, targets, lamps, traps, crystals and
  the torch, not the decorations here.
- `ExportedEntityInfos` has only `Name`, `Index`, `Mesh`, `AnimSet`. `ExportedMeshInfos` has
  `Bounds`, `Size`, `VoxelOccupancy`, `EyePosition`, `Hash`.

The mount is implicit in the mesh: where its origin sits against its `Bounds`.

### Mesh grid

Comparing `Bounds` with `VoxelOccupancy` over the 648 meshes that have occupancy: on X and Z the
cells are centred on the model origin (cell k covers k − 0.5 to k + 0.5) for about 420 meshes, and
start at it (cell k covers k to k + 1) for about 115, mostly meshes of even width. On Y the cells
start at the origin for about 495 meshes. The client's anchor (`floor(position + 0.25)` at yaw 0,
see above) fits both: a centred mesh has its origin in the middle of the anchor cell, an even mesh
on the boundary at the anchor cell's low side.

Entity names in `ExportedEntityInfos` differ in case from `Entities.json` for 34 entities (`Logicnetwork_Output_Platform_Tudor`,
`Bedroll_3X1X1`). Compare them without case, otherwise these devices get one cell.

`VoxelOccupancy` is not the bounding box. It lists the cells the exporter judged solid, all with
value 39 (`Entity`); thin parts such as poles, chains and nets are left out.

### What the cells mean

Data of the five sample meshes (36731):

| Entity → mesh | Bounds min (x, y, z) | Bounds max | Size | VoxelOccupancy |
|---|---|---|---|---|
| `Hanging_WallShield_A` → `o_scen_Hanging_WallShield_A` | −0.506, −0.053, −0.520 | 0.613, 0.994, −0.028 | 1.119, 1.047, 0.492 | (0,0,−1) |
| `Hanging_Tapestry_A` → `o_scen_Hanging_Tapestry_A` | −1.51, 0, −0.501 | 1.51, 0.999, −0.167 | 3.02, 0.999, 0.335 | (−1,0,−1) (0,0,−1) (1,0,−1) |
| `Light_Hanging_Bone_Lamp` → `o_scen_Light_Hanging_Bone_Lamp` | −0.495, −1.007, −0.594 | 0.518, 1.007, 0.611 | 1.013, 2.015, 1.205 | (0,−1,0) |
| `Light_BrazierPost_A` → `o_scen_Light_BrazierPost_A` | −0.519, 0.003, −0.519 | 0.519, 2.994, 0.519 | 1.039, 2.991, 1.039 | (0,1,0) (0,2,0) |
| `Fishing_Net_A` → `o_scen_Fishing_Net_A` | −1.527, −0.023, −0.369 | 1.527, 3.023, 0.369 | 3.054, 3.046, 0.738 | (±1, 0..2, 0) |

`make_devices.py` copies these cells unchanged: `collapse_thin_axes` only touches an axis with two
distinct values and a size under 1, and none of the five has one.

Three kinds follow from the bounds:

- **Wall dressings** (`Hanging_WallShield_A`, `Hanging_Tapestry_*`, `Hanging_*Banner*`,
  `Hanging_WallDec_*`, `PVP_Banner_*`, `Reward_Banner_*`). The model's back is at Z ≈ −0.5 and its
  front between −0.5 and 0, so it lies in the back half of the origin cell, facing +Z. Every listed
  cell is at Z −1, the block behind the back face. So the origin cell (0, 0, 0) is the free cell
  the model hangs in, and the listed cells are the wall blocks it hangs on. A model whose origin sat
  on the cell boundary instead would float half a block away from the wall.
- **Ceiling pieces.** `Stalactite_Ice_Small` spans Y −0.97 to 0: the origin is the top of the model,
  so with the model under a ceiling the origin cell is the ceiling block and (0, −1, 0) is the body.
  `Light_Hanging_Bone_Lamp` and `Light_Hanging_Chandelier_A` span Y −1 to 1: the origin cell is the
  upper body (chain), (0, −1, 0) the lamp, and the ceiling block would be (0, 1, 0), not listed.
- **Floor pieces with thin parts.** `Light_BrazierPost_*` (Y 0 to 3), `Post_*`, `Scarecrow_A`,
  `Flag_A`, `Fishing_Net_A`: the origin is the bottom of the model on the floor, the origin cell is
  part of the body (pole, net), and only the solid parts are listed. The floor block is (0, −1, 0).

**Checked in game.** The test area in TestZoo (`Tools/maps/make_test_zoo.py`, `mount_tests`) holds
all 31: the 17 wall dressings on the south face of a two-layer stone wall (x 50–124, z 66–67, y
7–12, anchors at y 10, z 65, yaw 180), the stalactite, bone lamp and chandelier under a roof (x
50–64, y 12, z 74–76), the 11 floor pieces in a row at z 80, three pieces at yaw 45 at z 70 and a
one-block wall at x 122–126, z 72 for placing on both faces.

- The client's placement preview of `Hanging_WallShield_A`, aimed at a wall face, draws the shield
  in the free cell in front of the wall with its back flat on the wall face.
- All 17 wall dressings with their anchor in the free cell hang flat on the wall, the pickup prompt
  shows on each, and the wall blocks behind them stay whole.
- `Stalactite_Ice_Small` with its anchor in the roof block hangs flat under the roof.
  `Light_Hanging_Bone_Lamp` and `Light_Hanging_Chandelier_A` one cell lower touch the roof.
- All 11 floor pieces stand on the ground with their anchor in the cell above it.

The client draws the model wherever the server puts the transform. RunActionList carries the hit
voxel, the hit point and the normal. The checks the original server made (support, overlap) are not
in the client: its preview stays valid over a cell where a wall dressing already hangs.

**Entity defaults override the mesh.** `Flag_A` and `Light_Lantern_Jungle_Lizard_A` have their own
`voxels` lists in `Entities.json`, (0, 0..2, 0) of type 39, and `Link_Chain_Diagonal` and
`Link_Rope_Diagonal` a 3 × 3 list of types 39 and 41. The emulator keeps such a list (it fills
`voxels` from `VoxelOccupancy` only when the list is empty), sends it and writes it into the world.
`make_devices.py` takes `VoxelOccupancy`, so `Data/Devices.txt` disagrees with what the game uses
for these four. Checked in game: the lantern and both links show the pickup prompt on empty cells
of their lists (under the lantern, beside the chain).

The emulator once raised the transform by `-MinY` of the `Devices.txt` row. `Flag_A`, whose row holds
only the cloth at Y 2, then sank two blocks into the ground. The model's bottom is the origin's Y,
whatever the footprint lists, so the anchor is now used as it is.

### Yaw that is not a multiple of 90

The voxel matrix (above) collapses every offset to (0, dy, 0) at the anchor
`floor(x + 0.25·(sin + cos))`, `floor(z + 0.25·(cos − sin))`; at 45° that is
`floor(x + 0.354)`, `floor(z)`. A wall shield at 45° keeps one cell, the anchor itself, and its wall
cell is dropped. `Hanging_Tapestry_A` keeps one cell too, as all three offsets have dy 0. A
multi-row piece keeps one cell per height.

`FUN_00CC5320` picks the quarter turn with a tolerance of 0.1° (`DAT_0124B0AC`) on the yaw wrapped
to −180..180 (`FUN_00470650`): |yaw| < 0.1 → 0, |yaw − 90| < 0.1 → 90, ||yaw| − 180| < 0.1 → 180,
|yaw + 90| < 0.1 → −90, anything else → the zero matrix. `ClientVoxelLinkComponent.WorldCell` in
the emulator does the same.

Checked in game. While the emulator still rounded 45° to a quarter turn and wrote the unrotated
offsets, neither the shield nor the tapestry at yaw 45 could be targeted anywhere: a linked cell is
only targeted when the world has a voxel there, and the voxels were in other cells. With the
collapse, the shield, the tapestry and `Hanging_WallDec_Stone_C` at yaw 45 show the pickup prompt.

Creatures can face any angle: none of the 689 entities with `clientenemyaicomponent` has
`clientvoxellinkcomponent`, so their yaw never goes through the matrix. `yawdegrees` is sent in
1/32° steps.

### In the emulator

`Tools/maps/make_devices.py` writes `Data/DeviceMounts.txt`: per entity `wall` or `free`, and the
mesh's bottom and top (`Bounds` Min.Y and Max.Y rounded; a mesh so thin that both round to 0, such as
pressure plates, rugs and plates, gets top 1, because it still takes up the cell above the floor). `wall` (emulator rule from the data) means
every listed cell has Z −1, `Bounds.Min.Z` ≥ −0.6 and `Bounds.Max.Z` ≤ 0.05. It matches exactly the
17 wall dressings above.

A placement starts from P, the cell in front of the hit face, and works out the anchor
(`WorldManager.AnchorFor`, `SnapEvenAxes`):

| Case | Anchor | Yaw |
|---|---|---|
| `clientdynamicplaceagainstwallcomponent` | P | as in [the torch](#in-the-emulator-1) |
| Wall dressing on a side face | P, raised by `floor((1 − bottom − top) / 2)` so the model's middle row is the aimed row (1 for the 3-row banners, 0 for the shield) | away from the wall (`atan2(normal.X, normal.Z)`) |
| Hit face points down (a ceiling) | P with Y = P.Y + 1 − top: the model's top touches the ceiling (`Stalactite_Ice_Small`: the ceiling block; lamps: P) | facing the player |
| Otherwise | P with Y = P.Y − bottom: the model's bottom is on the floor | facing the player |

On an axis where the footprint is an even number of cells wide, the anchor is moved to
`round(hit point)` on that axis: the client's preview puts such a model's middle on the grid line
nearest the crosshair. Checked in game against the preview: `Camp_Fire` in four directions (eight
placements, hit points on both sides of the cell middle) and `Reward_Banner_BuildCake` on a wall
both match. The preview's code is `FUN_009CB9B0` (ghost node `GHOST_0x%08x`, `FUN_009CC8A0`).

`CanPlaceDevice` refuses a placement when:

- a listed cell of a wall dressing is air (it must be the wall), or a listed cell of any other
  device is not air;
- the anchor, or a listed cell of a device that is not a wall dressing, is the anchor or a listed
  cell of a device already there (**emulator choice**: the client's preview does not show this
  refusal).

Two wall dressings on opposite faces of one block share that block and are both allowed.

Linked voxels go into the world only where it is air, and a removal clears only cells still holding
the device's own voxel type, so a wall dressing never replaces its wall. They are not saved as
voxel edits (`SetVoxelUnsaved`): `PlaceLinkedVoxels` rebuilds them from the devices at every load.
Before this, removing a device from the database left its invisible voxels in `voxel_edits`, and the
player could stand on them.

Checked in game: a shield and a banner placed by hand on a wall match the preview, a barrel in the
cell in front of a shield and a second shield on the same cell are refused, and `Light_BrazierPost_A`
placed on the ground stands on it.

## Torch: placed against a wall

`Tool_Explorer_Generic_Torch` is both a weapon and a placeable. It has no `Create_*`
`EquippedAction`. Its `AbilitiesSets` `TorchAbilitiesSets` → ability `TorchAbilities` → action
`Torch_Basic_1`:

| Field | Value in 36731 |
|---|---|
| `ProgressionStyle`, `ActiveWindow` | FullSwing, EarlyMid |
| `AreaOfEffect` | `Sword_Basic_1`, entity action `Attack_NoCancel` |
| `OnActiveWindowEntered.VoxelActions` | `CreateEntity` (category CreateEntityAction, `MustBeOnFloor` false) |
| `TagList` | ActionMelee, Attack_Quick |

So a swing at a creature is an attack, and a swing at a voxel places the torch. In 36731 only
this item is placed through an ability's CreateEntity action. `Tools/maps/make_devices.py` adds
every resource whose ability actions enter a CreateEntityAction voxel action to
`Data/Devices.txt`, next to the `Create_*` items.

The entity `Tool_Explorer_Generic_Torch` has `clientdynamicplaceagainstwallcomponent`, plus
health, owner, pickup, voxel link (one voxel of type 41) and transform.

### clientdynamicplaceagainstwallcomponent

Base constructor `FUN_00D3FBA0`, client wrapper `FUN_00B28A40` (vtable `0x01331BC8`), bindings
vtable `0x0135D94C`, reader `FUN_00D3FED0`, writer `FUN_00D3FF80`, binding names
`FUN_00A9F730`.

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | placedonface | ranged max 7 (3 bits, `FUN_00B4AB00`) |
| 1 | placementdata | ranged index into `DynamicPlaceAgainstWallDatas` (`[0x01487BCC]+0x1B54` count, `FUN_00D3FCE0`) |

The templates name the entry in `placementdata`, for example `generic_outfromface_wall` for switches and
targets and `generic_outfromface_floor` for lamps. On the wire it is the GeoData index plus 1: in the client's
memory the table has seven slots and slot 0 is empty.

With `placementdata` 0 the client looks the entry up by the entity's name (`FUN_00D3FC40`). The
GeoData entry `Tool_Explorer_Generic_Torch` (index 5) has three rules:

| Rule | Pitch offset | Horizontal | Vertical |
|---|---:|---:|---:|
| PlaceAgainst | 20 | −0.5 | 0 |
| PlaceAbove | 0 | 0 | 0 |
| PlaceBelow | 0 | 0 | 0 |

`FUN_00D3FC90` maps the face to a rule index: faces 0, 1, 4, 5 → 0; 2 and 6 → 2; 3 → 1; 7 →
none. `FUN_00B28B20` turns the rule into a position offset: the horizontal offset rotated by the
entity's yaw, plus the vertical offset. `FUN_00B28A80` writes the result at event 0x16 into the
entity's `ClientNodeComponent` (the render node offset, `FUN_008496B0`), so the mesh is drawn
moved by the offset while the entity's transform stays in the cell. The rule's `PitchOffset` and
`YawOffset` are not applied by this code; the entity's `transformcomponent` has a
`pitchdegrees` parameter (binding 2, reader `FUN_00BF88F0`, same 15-bit encoding as
yawdegrees: degrees / 0.03125 + 0x3200, ranged max 0x6400, `FUN_007D6510`).

### In the emulator

- **Placement.** A torch placed on a voxel goes to the cell in front of the hit face, the same
  as other devices.
- **Face (emulator inference).** The face is taken from the hit normal: +X 0, −X 1, +Y 2, −Y 3,
  +Z 4, −Z 5. This matches the rule mapping (four side faces share rule 0), but the axis order
  of the enum was not read from the client.
- **Yaw (emulator choice).** For side faces the yaw is `atan2(normal.X, normal.Z)` in degrees, so
  the torch faces away from the wall. On a floor or ceiling the yaw is 0. The rule's `YawOffset`
  is added.
- **Pitch (emulator choice).** The server sets `pitchdegrees` to the rule's `PitchOffset`
  (`Tools/maps/make_wall_placements.py` → `Data/WallPlacements.txt`): 20 for the torch on a wall,
  0 on a floor. Rule for a face as in the client: sides → PlaceAgainst, 3 → PlaceBelow, 2 →
  PlaceAbove (with the inferred face order). Without the pitch the torch stood upright with its
  base on the wall plane, half inside the block.
- **Other devices.** The rule comes from the template's `placementdata`, and only for the torch from its name. A lever on
  the floor lies flat with the handle up, a lamp on a wall sticks out of it. A target needs a solid block behind it.
- **Storage.** `placed_devices` stores `face` and `yaw`; both are applied on load.
- **Checked in game.** On a floor the torch stands upright; it can be picked up and still hits
  creatures. The wall lean with the pitch is not checked yet.

## Destroying and picking up

Hitting a device with a tool sends RunActionList with the device as target; the device takes
damage like a creature. Devices have `clienthealthcomponent`; their health and armour come from
the entity's `physicalproperties` (Camp_Fire 250 HP armour 10, Coffer_Tudor 175 HP armour 5,
Christmas_Snowman 125 HP armour 1).

Holding interact on a device sends ExecuteEntityAction with action `PickupAction` and the device
as target. The emulator then removes the device and returns its item.

### Who can pick up a device

The client shows the prompt from `clientpickupcomponent`: `canbepickedup` (true on devices) and
`pickupcondition` (`Condition_CanPickUp`). That condition is true for any of:

- `Condition_TargetOwnsSource`: the player owns the device (guild members count, no owner does not).
- `Condition_IsBonusAdventure`: a bonus adventure.
- `Condition_CanEditNonAdventureMap`: the player can edit the map and the game mode is HomeIsland.

The server checks this itself in `ExecuteEntityAction.CanPickUp`, as a modified client can send the
action anyway:

| World | Rule |
|---|---|
| Adventure, bonus or not | Never. **Emulator choice**: in adventures devices are only broken by hand, against the bonus adventure rule above. |
| Island | The owner of the device, or a player with `CanEditMap` |
| Others | The owner of the device |

On a [guild island](Guilds#islands) the `CanEditMap` rule of the home island applies to every member. In adventures the server also sends `canbepickedup` false for every
entity it spawns with this component, so the client should not offer the prompt.

Devices placed by a player can be picked up, and on an island also the devices from the map file. In other worlds a device from the map file cannot be picked up.

### What a device drops

| Device | Drop, both when picked up and when broken |
|---|---|
| Has an owner | Its own item |
| No owner, with a loot table | A roll of its tables, `@entity` materials taken from the device |
| No owner, no loot table | Its own item |

Loot tables are the entity's `loottables` parameter, written to `Data/DeviceLoot.txt` by
`Tools/maps/make_devices.py`. Whether the original game dropped the item or the loot on a pickup of
a device without an owner is not known.

A device from the map file that was not placed by a player:

| World | Result of removing it | Drop |
|---|---|---|
| Adventure | Gone for this run, the world is thrown away afterwards | By the rules above, it has no owner |
| Island | Saved in `removed_map_devices` (`world_id, item_crc, x, y, z`, with the coordinates from the map file), so the map spawn skips it on later loads | Its own item, because the island owner owns it |
| Hub and others | Comes back on the next load | Nothing, as a drop would duplicate items |

Saving the removal is an emulator choice. The client's `Condition_CanEditNonAdventureMap` offers the pickup on any device of a home island, so these devices have to be removable.

## Interacting

Pressing interact on an entity sends [ExecuteEntityAction](RPC-Ordinals) (`D7`) with action
`InteractAction` (full-width u32 acting entity, full-width u32 target, optional u32 action CRC).

The client opens the interaction (chest window, airship menu, resting at a campfire) when the
player's `clientuseentitycomponent.usingentityid` becomes the target's id. Reader `FUN_00E15270`:
one full-width u32.

When the player leaves the interaction the client sends RPC 31 EndInteractionWithEntity, send
stub `FUN_006FB360`:

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| target | 32 | full-width u32, the entity interacted with |

### The "requires the following to Use" panel

The reticule (`FUN_008D6D00`) shows the use requirements of an entity when `FUN_00C459F0`
returns false. That function takes the local player's character UUID from `UserComponent`
(`usercomponent.characteruuid`, UUID at component `+0x24`, reader `FUN_00C783C0`, presence bit
then four full-width u32). A null UUID always fails the check, so every interactable shows the
panel with an empty list. The text in the empty panel ("Adjust the music volume.", "a tiger") is
the UI template's placeholder, not game data.

With a UUID the check (`FUN_00C45AA0`) uses the target's `clientinteractioncomponent`:

| Binding | Parameter | Encoding |
|---:|---|---|
| 9 | keyrequirementcrc | `CRCValueBase<uint>`: presence bit, then full-width u32 (`FUN_007EA4B0`). 0 means none |
| 10 | questkeyrequirementlist | list, escaped count with escape 0x20, entries 0x5C bytes (`FUN_00C474F0`) |
| 11 | keyrequirementspaidby | set of UUIDs, escaped count with escape 0x400 (`FUN_007E5E40`) |

`keyrequirementcrc` names a GeoData `KeyRequirements` entry. The component's bindings in order
(`FUN_00ACBAD0`): OwnerOnly, IsLootChest, HasBeenOpened, AllowMultipleUsers, Enabled,
IsInteractionEnoughForTodoList, LockInteractingEntity, InteractionAnglesDegrees,
EditMapRequiredToInteract, KeyRequirementCRC, QuestKeyRequirementList, KeyRequirementsPaidBy,
InteractionTriggerEntities, Sealed, ArbitrarilySealed, LogicConnectionPreventsManualInteraction,
InteractionComponentData. The first nine booleans are single bits.

### Campfire

Camp_Fire has the default interaction (no anim sequence in `InteractionComponentData`). The
client plays the rest itself and sends SetPlayerMentalState while resting. Which interaction set
the respawn point was server logic and is not in the client; the emulator sets the player's
respawn point on the current island to the campfire.

## Doors

Entities with `clientdoorcomponent`. Pressing interact sends `D7` with action `InteractAction`, the player
and the door. The server flips `dooropen`; every client animates the door and moves its collision.

### clientdoorcomponent

Reader `FUN_00CC1A60`, constructor `FUN_00CC0B20` / `FUN_00B26B20` (vtable `0x013318A0`), bindings in order:

| Binding | Parameter | Encoding | Object |
|---:|---|---|---|
| 0 | dooropen | 1 bit | `+0x31` bit 0 |
| 1 | doortype | ranged max 4 | `+0x30` |
| 2 | autoopenonunseal | 1 bit | `+0x31` bit 1 |
| 3 | reserveopenboundsduringmapgeneration | 1 bit | `+0x31` bit 2 |
| 4 | autocloseafterdelay | 1 bit | `+0x31` bit 3 |
| 5 | autoclosedelayseconds | ranged max 0x3C | `+0x28` |
| 6 | dooropendelay | ranged max 0x20, times 0.0625 s | `+0x2C` |

A change of `dooropen` calls open (`FUN_00B26CA0`) or close (`FUN_00B26D90`), which play the animation and
replace the leaf's cells. `FUN_00866B50` picks the prompt: 3 for a closed door, 4 for an open one.

### Collision

The client builds a box per cell from the mesh bounds (`FUN_00CC10E0`), 0x24 bytes each: cell x, y, z, then the
box min and max relative to the cell's centre. `+0x34` is the count, `+0x3C` and `+0x40` the start and end. Each
cell is registered in the world's entity map (`FUN_00CC0EB0`).

The boxes alone do nothing. Movement and aiming read the voxel first and look an entity up (`FUN_00BE1030`)
only when the voxel is an `Entity` type; air is skipped. Without voxels the player walks through a closed door
and cannot aim at it. The server therefore writes voxel 39 `Entity` into the cells of the leaf, and moves them
when the door opens or closes. Doors have no `clientvoxellinkcomponent`.

Cells of the open leaf, in the door's own axes, for a closed leaf from (min, z) to (max, z):

| doortype | Entities | Open cells | Client |
|---:|---|---|---|
| 0 | single doors | the leaf turns around the cell at max x: (x, z) becomes (max, z + x - max) | `FUN_00DEF630` |
| 1 | double doors | each half turns around its own end: (max, z + x - max) and (min, z - x + min); with an odd width the middle cell belongs to both | `FUN_00DEF000` |
| 2 | `LogicNetwork_Output_Door`, `LogicNetwork_Output_Platform_A` and `_B`, `Lumo_Out_Door_Forest` | the client keeps the closed boxes, so the voxels have to go | `FUN_00DEFBA0` |
| 3 | `LogicNetwork_Output_Platform_Tudor` | a trapdoor, 3 x 3: the leaf hangs down from its low z edge, (x, y, z) becomes (x, y - (z - min), min) | read from the client's memory |

The result is then turned by the door's yaw like any other device cell. For `Door_Single_A` at (22, 7, 53), yaw 180, the closed leaf is
x 21..22, z 53 and the open leaf x 21, z 53..54, three high. For `Door_Double_A` at (31, 7, 48), yaw -90, closed is
x 31, z 46..50 and open x 31..33 at z 46 and z 50. Both were read from the client's memory.

The client does not offer to open a door when a cell of the new position holds another block or entity
(`FUN_00CC0F40`, `FUN_00CC13D0`).

### In the emulator

- `DoorLeaf` gives the cells, `WorldManager.RefreshDoorCells` writes and removes the voxels. They are not saved
  as voxel edits; they are rebuilt from the doors when the world loads.
- `CanUseDoor`: `enabled` is set, `sealed` and `arbitrarilysealed` are not, and an `owneronly` door is used by its owner.
- `SetDoorOpen` refuses when a new cell is not air. A trapdoor needs two free blocks below it.
- The state is saved in `placed_devices.door_open`.
- Emulator choice: voxel type 39, the type of nearly all other devices, and no blocks in the doorway while the door is open.
- The client draws a placed block before the server answers. When the server refuses a block in a doorway it sends the real voxel back to that
  player (`ResendVoxel`), otherwise the block stays on the screen.
- Doors with a wire follow the [logic network](#logic-network).
- No use in 36731: no template sets `autocloseafterdelay`, `autoclosedelayseconds`, `dooropendelay` or
  `reserveopenboundsduringmapgeneration`, and no door has a `keyrequirementcrc` (only `Chest_Big_Titan` and `Chest_EndGame` have). Nothing is
  sealed in the templates, so `autoopenonunseal` (true on 19 doors and platforms) never acts. None of this is implemented.

Seen in the client: all four door types opening and closing, closed and open collision, the open state
after a server restart, a second player who sees, uses and is stopped by the same door, picking a door up,
the refusal of a block and of a device in an open doorway, a turret's dart stopped by a closed door, a player who stands on platforms and
falls through an opened trapdoor. A bear near a closed door still hit the player with a melee attack; why was not investigated.

## Logic network

Switches, pressure pads, gates, lamps and doors are nodes ("Lumostone" devices). Wires ("Lumo Streams") carry an on or off signal
from an output pin to an input pin. The client and the server both evaluate the network; the server decides what the inputs are.

### Nodes

The node type is `nodetype` of `clientlogiccomponent`.

| Type | Node | Output | Client |
|---|---|---|---|
| 0 | Input: pressure pads, switches, targets, race timers | set by the server | `FUN_00C61880` |
| 1 | Output: doors, lamps, platforms, traps, sound emitters, mob spawners | none that matters; pin 0 drives the device | `FUN_00C61880` |
| 2 | And | pin 0 and pin 1 | `FUN_00C61640` |
| 3 | Or | pin 0 or pin 1 | `FUN_00C61640` |
| 4 | Xor | exactly one of pin 0 and pin 1 | `FUN_00C61640` |
| 5 | Not | on while pin 0 is off | `FUN_00C61640` |
| 6 | Relay; also the wand | pin 0 | `FUN_00C61640` |
| 7 | Delay | on at once, off `countdowntime` seconds after pin 0 went off; a new signal cancels the countdown | `FUN_00C61290` |
| 8 | Latch | keeps its value; one pin sets it, one clears it | `FUN_00C61500` |
| 9 | Toggle | flips each time pin 0 goes from off to on | `FUN_00C61B60` |

- Several wires on one input pin are ORed (`FUN_00C60E20`).
- The network advances every 1/12 s (`FUN_00C5F7E0`). All nodes read the outputs of the previous step, so each node delays the
  signal by one step.
- `countdowntime` belongs to `clientlogicnodedelaycomponent`: 0.5, 1, 5 and 10 s in the templates.
- `*InventoryItem` entities with `isinventorylogicstore` are items, not nodes. The exception is the wand, `CastingWandInventoryItem`.
- The client keeps a u64 for each output: bit 0 is the shared value, the other bits belong to single players (`FUN_00C75240`).

### clientlogiccomponent

Read by `FUN_00C009E0`.

| Property | Type | Meaning |
|---|---|---|
| nodeid | u32 | id of the node, given by the server; -1 in the template |
| nodetype | ranged 10 | table above |
| numinputpins, numoutputpins | ranged 0x10 | pin counts |
| outputblockids | count ranged 8, at 8 a flag and a u32 count; then u32 each | one id for each output pin, given by the server |
| inputconnectionlist | count ranged 0x400, same escape; then the wires | the wires that end at this node |
| hasoutputconnection | bit | a wire starts at this node |
| isinventorylogicstore | bit | an item, not a node |
| pulsetime | ranged 0xF0, times 0.25 s (`FUN_00C007B0`) | how long an input stays on; 1 s on targets and race timers |

One wire in `inputconnectionlist` (`FUN_00C012C0`):

| Field | Type |
|---|---|
| output id, an entry of the source's `outputblockids` | u32 |
| source node id | u32 |
| source output pin | 8 bits |
| target input pin | 8 bits |
| material | flag bit, then u32 (`FUN_007EA4B0`) |

Node ids and output ids are used as array indices, so the server counts them up from 0. They have to be unique in the world, the wands
in the players' inventories included.

The client puts the wires of `inputconnectionlist` into its network only when the entity is created (`FUN_0094C0C0`). A later change of
the list only redraws the streams (`FUN_0094C4B0`). To change a wire at runtime the server has to do both: update the list and send
RPC 330 or 331.

### Add and remove a wire

`RPCAddLogicNetworkConnection` (330) and `RPCRemoveLogicNetworkConnection` (331) have the same layout and are sent in both directions
(`FUN_0094E860`).

| Field | Type |
|---|---|
| output id | u32 |
| source entity id | u32 |
| source output pin | ranged 0x10 |
| target entity id | u32 |
| target input pin | ranged 0x10 |
| material | flag bit, then u32 |
| reason | ranged 3 |

These are entity ids, unlike the node ids in `inputconnectionlist`. The client adds or
removes the wire only when the RPC arrives from the server; when it sends one, it only counts the pin's wires (`FUN_0094CB20`, `FUN_0094CCB0`).

Example, pad 582 to the wand 490: `FF D1  00 00 00 01  00 00 02 46  00 00 00 0F 50 32 26 81 2C 70`.

### The wand

A player wires with `Tool_Settler_Casting_Wand` in the hand. The wand is a relay node with its own node id, and holds the loose end of
a stream. `EditLogicNetworkAction` (`FUN_00A3D780`) runs in the client and sends:

| Click on | While the wand | Client sends | Reason |
|---|---|---|---|
| a device with an output | is empty | add source to wand | 2 |
| a device with an input | holds a stream | add source to target, remove source from wand | 0 |
| a stream | is empty | remove source from target, add source to wand | 1 |
| anything else | holds a stream | remove source from wand | 2 |

- To break a wire, click the stream and then the ground. Wiring the same two devices again changes nothing.
- A device with more than one free choice, such as And, opens the pin menu (UI 0x53, `FUN_008BAC10`) first.
- Streams are visible only with the wand in the hand.

### State

`RPCSyncLogicNetwork` (333, `FUN_007D59C0`, `FUN_00C5F3A0`, `FUN_00C61090`) replaces the values of all outputs.

| Field | Type |
|---|---|
| time | u64, use not established; the emulator sends 0 |
| output count | u32 |
| number of u64 that follow | ranged 8, at 8 a flag and a u32 |
| values | u64 each |

Each output takes two bits, 32 outputs in one u64, lowest bits first. Output n is at bit 2 * (n mod 32) of u64 number n / 32: the low bit
is the shared value, the high bit the value for the receiving player.

The client lights lamps and streams from its own network. Doors do not follow it: the server sets `dooropen`.

### In the emulator

- `LogicNetwork` holds the nodes of a world. It gives the ids, runs the 1/12 s steps, opens and closes the doors, and sends RPC 333
  when an output changes and to each player who joins.
- A pressure pad is on while a living player or creature stands on one of its cells. Emulator choice: up to 0.3 blocks beside the cell and
  from 0.1 below to 1.2 above its floor.
- A switch flips with each `InteractAction`. Its state is saved.
- A door with a wire follows it, and `logicconnectionpreventsmanualinteraction` then stops the player from opening it by hand.
  Without a wire it keeps its state.
- Emulator choice: a wire may be edited by those who may pick up both devices, and the wand must be in the player's own inventory.
- Emulator choice: one state for all players, so the two bits in RPC 333 are always equal.
- Pin 0 sets a latch and pin 1 clears it. The item text names the pins "On and Off" in this order.
- Node ids, switch states and wires are saved in `placed_devices.logic`; output ids are given anew at each load. Wires to a wand are not saved.
- Picking up a device removes its wires.

### Devices in the emulator

`LogicDevices` (ticked after `LogicNetwork`) drives the devices that do more than a lamp or a door.

**Targets** (`LogicNetwork_Input_Target_*`). The item text says: struck by a player attack, a player kick or a weapon projectile,
the target is destroyed, sends a pulse and reappears after a short time. The two `Indes*` targets have no health component; they only
send the pulse. The pulse lasts `pulsetime`, 1 s. A strike of any strength destroys a target. It reappears after 5 s
(emulator choice).

**Exploding barrels** (`LogicNetwork_Exploding_Barrel`, `_Titan`). GeoData event set `ExplodingBarrel`:

| Event | Result |
|---|---|
| input goes on | explodes at once |
| hit by a player or by a blast | explodes after 2.0 s |

The explosion is `BarrelExplode_Medium`: area effect `360Explosion_Medium`, range 2.3, offset Y 0.5, duration 0.2 s, DigLevel 20,
mining tier 6, weapon level modifier 3.5, knockback pitch 15. It hurts players and creatures, damages blocks and lights other barrels.
Emulator choices: block damage falls off as `1 - distance / range`; the barrel reappears after 5 s, and explodes again if its input is
still on; players are hurt but not pushed; only barrels are lit by the blast.

**Dart turrets** (`LogicNetwork_Output_DartTrap*`). GeoData proximity data `LogicNetwork_DartTrap`: line of sight, angle 30, range 20.
Ability `Launch_Dart_Trap_Arrow`: 0.1 + 0.5 + 0.4 s, `CreatureLevel` 15, own damage curve (level difference -10: 686, 0: 552, 10: 423).

- Without a wire the turret shoots at creatures in its cone. It shoots at players only when it has no owner.
- With a wire it shoots once a second while the input is on, target or not.
- A closed door or any device in the line of fire stops the dart.
- `perk_darttrap` lowers the level by 20 only in the EndGame game mode, so it is not applied.

**Mob cages** (`LogicNetwork_Mob_Spawner_*`). GeoData table `LogicNetworkCageSpawner` maps 71 cages to a creature
(`Tools/maps/make_logic_cages.py` writes `Data/LogicCages.txt`). While the input is on the cage keeps one creature alive; its output is
on while that creature lives. Emulator choices: the creature appears 2 to 6 blocks from the cage, a new one 5 s after the death,
and picking up the cage removes it. Without a wire a cage does nothing here: the item text says it spawns when the island is published, and
published islands do not exist yet.

**Platforms.** `LogicNetwork_Output_Platform_A` and `_B` dissolve (door type 2), `LogicNetwork_Output_Platform_Tudor` is a trapdoor
(door type 3), see [Doors](#doors).

**Sound emitters** need nothing from the server: the client plays them from its own network. The signal was sent to all four emitters without
an error; the sound itself was not listened to.

### Not supported by the 36731 data

- **Or and Xor.** The node types exist in the client, but no placeable entity uses them. Several wires on one pin make an Or.
- **Input pin of a switch.** `LogicNetwork_Input_Manual_Switch` and `LogicNetwork_Input_WallSwitch_Tudor` have one input pin. The client
  only stores the value (`FUN_00C61880`), the server sets the output. What the pin does is not in the client, so wires to it are kept and ignored.
- **Spike and spring traps** have no `clientlogiccomponent`. They work by touch (voxel 130), not by wire.
- `Lumo_Viewpoint_Titan`: purpose unknown.

[Race timers](Leaderboards-and-Races#race-timers) and [the firework launcher](Fireworks) are described on their own pages.
`RPCLogicNetworkDelayTimeUpdate` (332) exists only as a name in the client: no code sends it and no code reads it, so the time
of a delay is fixed by its template. Devices that a map file places are not nodes; no adventure map has any.

### 3D letters

`LogicNetwork_Output_3DLetters_A` is an output node with one input pin and no output; it glows while its input is on. Interacting
opens the window `ui_logic_3DLetterSelect` (screen 0x62, `FUN_008B9130`, only for the owner). A click on a letter (`FUN_008B95D0`)
sends `RPCLogicNetworkAlphaNumericChange` (334, stub `FUN_008B9D60`).

| Field | Type |
|---|---|
| device entity id | u32 |
| letter | flag bit, then u32 (`FUN_00799710`) |

The letter is the name CRC of an entry of the GeoData table `LogicNetworkAlphaNumericalNodes`. It has 36 entries, A to Z and 0 to 9; each
names a NodeOverride `LogicNetwork_Output_3DLetters_<X>`, which is the model.

The client draws `nodecrc` of `clientnodecomponent` (flag bit, then u32, `FUN_00BC64C0`): the CRC of the NodeOverride, not of the
table entry. The server checks the letter against the table, checks that the player may edit the device, and sets `nodecrc`.
The emulator keeps the letter in `placed_devices.logic` (`Letter`). The wires stay when the letter changes.

### Seen in the client

- Pad to door, Not, And, the 5 s delay (the door closed 5.2 s after the pad was left), switch to lamp, the pin menu, breaking a wire,
  picking up a wired And, no opening by hand of a wired door, the same state for a second player, wires and states after a server restart.
- Relay, latch (pin 1 clears it), toggle.
- Large pads, both kinds, over their whole surface. A creature on a pad.
- Destructible target with the pickaxe; indestructible target with the pickaxe, a bomb and an arrow.
- Barrel by wire, by a hit (2.0 s) and by another barrel, damage to players and blocks.
- Turret alone against a creature, by wire, and stopped by a closed `LogicNetwork_Output_Door`.
- Cage with a new creature after each death, none without the signal, a lamp on its output, and removal with a live creature.
- A visitor steps on pads but cannot wire.
- 3D letters: the window, a change to K and to 7, the change of a letter that is already wired, light on and off by a switch, the
  letter and the wire after a server restart.

## Chests

Every chest type in 36731 has `clientperuserinventorystorecomponent.islootfountain` = true in
`Entities.json`. Bindings (`FUN_00AE5920`): UserList, UserInventoryStateList, IsLootFountain (a
single bit). With the flag set the client only lets the player take items; it never sends a
transfer into the chest. A storage chest needs it sent as false. With `islootchest` set as well it is a
[loot chest](Loot-Chests), which has no window.

Chest_Generic_Major has `owneronly` = true; the chest needs `clientownercomponent.owner` set to
the player's character for interaction.

### InventoryItemTransfer

RPC 63, send stub `FUN_009960D0`. Moves an item between two inventories (taking from a chest,
putting into one):

| Field | Bits | Encoding |
|---|---:|---|
| source | 32 | full-width u32, the inventory's entity |
| target | 32 | full-width u32 |
| slot | 8 | ranged max 0xF9, slot in the source |
| quantity | 8 or 33 | [item amount](Client-RPCs#item-amounts): bit 0 then ranged max 0x40, or bit 1 then 32 bits little-endian (`FUN_00857520`) |
| option | 4 + 2 | ranged max 9, then two bits (`FUN_00998140`) |
| flag | 1 | |

RPC 64 InventoryItemTransferToSlot (`FUN_00996AA0`) has the same fields with a target slot
(ranged max 0xF9) after the quantity. RPC 69 InventoryItemSwap (`FUN_00995C20`): u32 entity, slot,
u32 entity, slot.

Items with `IsInventoryItem` false (for example `Bug_Egg_SpawnerLoot`, `IsStorable` false) cannot
be put into a chest; the client refuses them.

## Stack limits

`FUN_00BA5C60` gives an item's stack limit:

1. 1 if the resource has `RequiresDurability` or an `EntityBlueprint`, and in two more cases not
   identified yet (`+0x190` ≠ `+0x194`, and a check on `+0xAB`/`+0x10E`).
2. Otherwise `StackLimitOverride` when `IsOverridingStackLimit` is set.
3. Otherwise a per-`ObjectType` table at `0x01338298`:

| ObjectType | Limit |
|---|---:|
| Voxel, Generic, Generated, CraftingDevice, Consumable, Furniture, PortalStone, Key, SpawnCreature, LogicNetworkDevice, InteractableDevice, VoxelProp | 999 |
| Currency | 9999 |
| Tool, Clothing, MysteryBox | 1 |

The ObjectType order (from the enum name table at `0x01404B60`): Voxel, Generic, Generated,
Tool, CraftingDevice, Currency, Clothing, Consumable, Furniture, PortalStone, MysteryBox, Key,
SpawnCreature, LogicNetworkDevice, InteractableDevice, VoxelProp.

A server that stacks differently from these rules leaves the inventory window out of step: a cell
disappears until the window is reopened.

## Inventory size

`maxinventoryslots` does not count the nine equipment positions 0–8
([Equipment and Hotbar](Equipment-and-Hotbar)). `inventoryentitylist` always has `maxinventoryslots` + 9 entries, in every entity with an
inventory: when parameter 114 of the player (the slot count) changes, the client itself resizes the list to this length (`FUN_00C3F300`), and the inventory window resizes its
cache of the cells the same way (`FUN_00993890`).

| Entity | `maxinventoryslots` | List | Cells in the window |
|---|---:|---:|---:|
| Player | 42 | 51 | 6 x 7 |
| `Chest_Generic_Minor` and the other small chests | 25 | 34 | 25 |
| `Chest_Generic_Major` and the other large chests | 55 | 64 | 55 |
| `VaultInventory` | 200 | 209 | 200 |
| `MailItem` | 12 | 21 | see [Mail](Mail) |

A shorter list crashes the client at `0x00B43D84`. `FUN_00C3DAE0` compares the cache with the new list and is bounded only by the cache, so
it reads past the end of the list. What it finds there is mostly zero, so the crash comes only now and then. The inventory of every player is
watched, not only the local one: a client crashed when another player nearby picked up an item. The emulator had sent
`maxinventoryslots` 51 with 51 entries; the fix is 42 with 51 entries. It fills the list with zeros when the entity is created.

## Inventory windows start at slot 9

The client's inventory window shows `inventoryentitylist` from index 9, for chests as well as for
the player: a chest with `maxinventoryslots` 55 and a list of 55 entries showed 46 cells. Items at indices 0–8 of a chest
are not shown. A reference chest filled from index 0 showed 23 of its 32 items, the first nine
missing. The client's transfer RPCs number the first visible chest cell as slot 9.

A server filling a chest, or looking for a free cell in one, starts at index 9.
