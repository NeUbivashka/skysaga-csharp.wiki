# Devices and Interaction

Alpha 10 (client 36731). Placeable items, interacting with entities, chests and the stack rules
the client applies to inventories.

## Placing a device

Items whose `EquippedAction` is a `Create_*` action (`Create_Device`, `Create_DeviceOnFloor`,
`Create_Entity`, `Create_EntityOnFloor`, `Create_VoxelProp`) place an entity. The client draws the
placement preview itself. On use it sends [RunActionList](Client-RPCs#29-runactionlist) for the
action's OnActiveWindowEntered list, with the hit voxel and the hit normal, and nothing else. The
server creates the entity. 639 resources in 36731 work this way; the entity has the resource's
name unless `EntityBlueprint` is set.

Aiming at another device works the same way: the client sends that device as the target, along with the hit voxel and normal. The server treats it as a placement when the item is placeable, the action list has a create action and no attack, and the target is a device. A torch's list also has an attack, so a swing at a device stays an attack.

The voxels a device occupies are the mesh's `VoxelOccupancy` in GeoData
(`ExportedEntityInfos[entity].Mesh` → `ExportedMeshInfos[mesh].VoxelOccupancy`). Camp_Fire
occupies X −1..0, Z −1..0; Chest_Generic_Major X −1..0.

**Facing.** The client's preview turns with the player, and RunActionList carries no yaw, so the server works it out: the last look yaw from SetLookAtDirection plus 180, rounded to a quarter turn, so the device faces the player. The value is saved in `placed_devices.yaw`, and the voxels and origin turn with it. Only 0, 90, 180 and -90 are used, the angles the client's voxel matrix supports. Devices with `clientdynamicplaceagainstwallcomponent` keep their own rule, below. Checked in game against the preview. The preview code itself was not traced.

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

**In the emulator.** The voxel a map entity names is the cell of offset (0, 0, 0), raised by `-MinY`. `DeviceTable.Origin` rotates the origin's distance from that cell by the yaw, so a device two cells wide at yaw 90 has its origin on the boundary of those cells. Tested in game with `Window_Stone_A` at yaw 0, 90, 180 and 270: all four work.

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

**Checked in game** (test area in TestZoo, `Tools/maps/make_test_zoo.py` `MOUNT_ENTITIES`: a
two-layer stone wall at x 50–62, z 66–67 with a roof at y 10 over x 58–62):

- The client's placement preview of `Hanging_WallShield_A`, aimed at a wall face, frames the free
  cell in front of the wall and draws the shield in it with its back flat on the wall face.
- A shield and `Hanging_Tapestry_A` whose transform is in the middle of the free cell (yaw 180) hang
  flat on the wall, and the pickup prompt shows on them. The server wrote voxel 39 into their listed
  cells, and exactly those wall blocks became see-through: one behind the shield, three behind the
  tapestry.
- `Stalactite_Ice_Small` with its transform on the roof's bottom face hangs flat under the roof, and
  the roof block above stays whole. `Light_Hanging_Bone_Lamp` one cell lower touches the roof with
  the top of its rope.

The client draws the model wherever the server puts the transform. It has no placement check of
its own: RunActionList carries only the hit voxel and normal. The checks the original server made
(support, overlap) are not in the client.

**Entity defaults override the mesh.** `Flag_A` and `Light_Lantern_Jungle_Lizard_A` have their own
`voxels` lists in `Entities.json`, (0, 0..2, 0) of type 39, and `Link_Chain_Diagonal` and
`Link_Rope_Diagonal` a 3 × 3 list of types 39 and 41. The emulator keeps such a list (it fills
`voxels` from `VoxelOccupancy` only when the list is empty), sends it and writes it into the world.
`make_devices.py` takes `VoxelOccupancy`, so `Data/Devices.txt` disagrees with what the game uses
for these four. Checked in game: the lantern and both links show the pickup prompt on empty cells
of their lists (under the lantern, beside the chain).

`DeviceTable.Origin` raises the transform by `-MinY` of the `Devices.txt` row. For `Flag_A` that row
holds only the cloth at Y 2, so the flag is sunk two blocks into the ground. In game only the top of
the pole and the cloth stick out, the prompt shows only on the pole's top cell, and the two ground
blocks under it, overwritten by its list, are see-through. The same rule sinks every floor piece
whose bottom cells are not listed (`Light_BrazierPost_*` by one block).

### Yaw that is not a multiple of 90

The voxel matrix (above) collapses every offset to (0, dy, 0) at the anchor
`floor(x + 0.25·(sin + cos))`, `floor(z + 0.25·(cos − sin))`; at 45° that is
`floor(x + 0.354)`, `floor(z)`. A wall shield at 45° keeps one cell, the anchor itself, and its wall
cell is dropped. `Hanging_Tapestry_A` keeps one cell too, as all three offsets have dy 0. A
multi-row piece keeps one cell per height.

The emulator does not collapse: `ClientVoxelLinkComponent.WorldCell` rounds the yaw to a quarter
turn (0 for 45°) and writes the unrotated offsets into the world. Checked in game with
`Hanging_WallShield_A` and `Hanging_Tapestry_A` at yaw 45: neither shows a pickup prompt anywhere,
on the model or around it. So the client links neither the unrotated cells (where the server put
voxel 39, which the tapestry's ends cross) nor anything with a solid voxel: a linked cell is only
targeted when the world has a voxel there. The collapse itself is read from the code; seeing the
prompt on the anchor cell needs the server to write the collapsed cell.

Creatures can face any angle: none of the 689 entities with `clientenemyaicomponent` has
`clientvoxellinkcomponent`, so their yaw never goes through the matrix. `yawdegrees` is sent in
1/32° steps.

### In the emulator

`DeviceTable.Origin` puts the transform at the clicked cell plus the footprint's centre, and
`CanPlaceDevice` needs every listed cell to be air. Both treat the listed cells as the body. For a
wall shield placed on the +Z face of block W (placed cell P = W + 1 on Z, yaw 0), the transform
lands in the middle of W, the model is drawn inside W, and the listed cell is W − 1, the block
behind the wall. A wall thicker than one block refuses the shield; a one-block wall takes it, with
the model inside the wall and the solid voxel behind it. Checked in game: a shield placed by hand
on a one-block wall disappeared into it, and a map shield at the cell the server would use is
hidden in the front layer of a two-layer wall, its horns showing through the see-through back
block. To be fixed: the origin should be P, the listed cells of a wall dressing should be solid
and stay the wall's own blocks, not voxel 39.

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

Guild ownership is not checked. In adventures the server also sends `canbepickedup` false for every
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

## Chests

Every chest type in 36731 has `clientperuserinventorystorecomponent.islootfountain` = true in
`Entities.json`. Bindings (`FUN_00AE5920`): UserList, UserInventoryStateList, IsLootFountain (a
single bit). With the flag set the client only lets the player take items; it never sends a
transfer into the chest. A storage chest needs it sent as false.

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
| quantity | 8 or 33 | bit 0 then ranged max 0x40, or bit 1 then 32 bits (`FUN_00857520`) |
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

## Player inventory size

The player's `maxinventoryslots` in `Entities.json` is 42 (6 × 7 cells). The emulator keeps the
equipment in inventory positions 0–8 ([Equipment and Hotbar](Equipment-and-Hotbar)), so it sends
51; with 45 the window had only 6 rows.

## Inventory windows start at slot 9

The client's inventory window shows `inventoryentitylist` from index 9, for chests as well as for
the player: a chest with `maxinventoryslots` 55 shows 46 cells. Items at indices 0–8 of a chest
are not shown. A reference chest filled from index 0 showed 23 of its 32 items, the first nine
missing. The client's transfer RPCs number the first visible chest cell as slot 9.

A server filling a chest, or looking for a free cell in one, starts at index 9.
