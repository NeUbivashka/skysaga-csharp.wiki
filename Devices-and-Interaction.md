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

The voxels a device occupies are the mesh's `VoxelOccupancy` in GeoData
(`ExportedEntityInfos[entity].Mesh` → `ExportedMeshInfos[mesh].VoxelOccupancy`). Camp_Fire
occupies X −1..0, Z −1..0; Chest_Generic_Major X −1..0.

The server has to set two things or the device is wrong in the client:

| What | Where | Without it |
|---|---|---|
| Materials | `clientpickupcomponent.inventoryitemspec`: the item's table index and materials, the same as the airship | the mesh is drawn purple (untextured) |
| Collision | the entity's `clientvoxellinkcomponent.voxels` (from `Entities.json`, voxel type 39) written into the world and sent as [PartialChunkEditsSync](World-Edits) | no collision |

The client does not read `clientvoxellinkcomponent` from the network: its sync reader is the base
no-op (`FUN_0043AEF0`, slot 2 of vtable `0x0135318C`). Collision comes only from the voxels in
the world. 410 device types have an empty `voxels` list in `Entities.json` but a `voxeltype`; for
those the voxels are the mesh's `VoxelOccupancy` cells with that type. Without them Coffer_Tudor
had no collision; with its two cells written the player can stand on it.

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
