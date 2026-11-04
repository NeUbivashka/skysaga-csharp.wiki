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

For any other angle the matrix stays zero, so all offsets land on the anchor. The model turns to any angle, but a device of several voxels has to use a multiple of 90. The server must write the same voxels into the world, or hits and collision miss.

**Model origin.** Horizontally the middle of the occupied voxels, vertically their bottom. `Window_Boarded_1x1x1` occupies Z -1 and 0, and its `Bounds` are X -0.5 to 0.5, Y 0 to 1, Z about -0.2 to 0.2.

**In the emulator.** The voxel a map entity names is the cell of offset (0, 0, 0), raised by `-MinY`. `DeviceTable.Origin` rotates the origin's distance from that cell by the yaw, so a device two cells wide at yaw 90 has its origin on the boundary of those cells. Tested in game with `Window_Stone_A` at yaw 0, 90, 180 and 270: all four work.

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
