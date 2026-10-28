# Items

## Item table

The client keeps every item resource in one table at `[0x01487BCC] + 0x1F28`, with the count at
`+0x1F2C`. In build 36731 the count is **1810**: a null entry 0 followed by the 1809 GeoData
`Resources` in their original order. Each entry holds the name CRC at `+0x8` and the index at
`+0xC`.

On the wire an item is always this **index** (GeoData `Resources` index + 1), never its name CRC.
As a ranged index into 1810 entries it takes **11 bits**. Index 0 means "no item". An unknown name
mapped to 0 shows as an empty placeholder in the inventory.

The server reads the resource order from `Data/Resources.txt` (class `ItemTable`).

Sending a 32-bit name CRC where the client expects the index trips the client's FTL index assert
at `0x00BA8306`.

## Item reference

`InventoryItemRef`, client reader `FUN_007E9440`, client writer `FUN_0085A490`. Used in the
hotbar, the equipped items, crafting slots and several RPCs.

| Field | Bits | Encoding |
|---|---:|---|
| kind | 11 | item table index |
| materials: count | 3 | escaped count, escape 4 (`FUN_007E6140`) |
| materials: each | 1 or 33 | optional u32: material name CRC, as in `materialcompositioncomponent` |
| quantity | 1 or 33 | optional u32 |
| item uuid | 1 or 129 | [UUID](Packet-Format#uuids) |
| detail kind | 2 | ranged max 2 |
| detail | varies | kind 0: UUID; kind 1: string; kind 2: nothing |

An empty reference (kind 0, no materials, nothing optional, detail kind 0 with no UUID) is
**19 bits**. A reference to an item by its UUID, with detail kind 0 and no detail UUID, is
**147 bits**.

The client matches equipped and hotbar items to inventory items by UUID, so inventory item UUIDs
must stay the same across sessions. The server saves them with the inventory.

The material list must match the item's `materialcompositioncomponent`. With an empty list a
material-based item in hand is not linked to its inventory entity: its actions run without an
item (EntityPerformedAbility reports the player entity as the item), block placement stalls for
about a second, tools fall back to a melee swing or the leg action (`kick`), and a placement
preview can crash with "Force crash: Null GeoRef" at `0x00A3C15E`.

## Inventory item slot

`inventoryitemcomponent.inventoryslotdata`, type `inventorydefinition::ItemSlot`. Field names come
from the reflection registration `FUN_00E02D10`; the binary reader is `FUN_00C08300`.

| Field | Bits | Encoding |
|---|---:|---|
| ResourceNameCRC | 11 | item table index (`FUN_007D8110`). Despite the name, **not a CRC** |
| Amount | 8 or 33 | 1 "large" bit; then 32 bits if set, otherwise ranged max 0x40 (7 bits) (`FUN_00C07960`) |
| IsUnlimited | 1 | |
| LosableAmount | 8 or 33 | as Amount |
| CraftRandomSeed | 17 | ranged max 0x10000 (`FUN_00C078D0`) |
| UUID | 1 or 129 | `FUN_007EA3B0` |

A normal stack of up to 64 items with a UUID is 11 + 8 + 1 + 8 + 17 + 129 = **174 bits**.

The client keeps the slot as a 0x20-byte record (`FUN_00C08300` writes it): +0x00 UUID (16 bytes),
+0x10 CraftRandomSeed, +0x14 Amount, +0x18 LosableAmount, +0x1C item index (u16), +0x1E
IsUnlimited (bit 0). In the item entity the record starts at +0x34, so the amount is at +0x48 and
the item index at +0x50.

## Matching an item spec

Costs (adventure entry, see [Worlds and Travel](Worlds-and-Travel#entry-cost)) are counted with
`FUN_00C3CE10`, which tests each inventory item with `FUN_00C06030`:

1. The item index must equal the spec's resource.
2. For material slots 0 to 3, the item's material (`materialcompositioncomponent`, via
   `FUN_0083F320`; none when the item has no such component or the list is shorter) and the
   spec's material are turned into material indices (`FUN_0089DBC0`, none is 0) and must be equal.
3. `FUN_00C059E0` then builds a full spec from the item (`FUN_00C07E20` → `FUN_00BA6210`): the
   resource, the 16-byte UUID from the slot record, the four material CRCs, the teach item, and
   the dword at item +0x54. `FUN_00796FF0` or `FUN_00798F70` compares it with the cost's spec
   field by field: resource, material list (`FUN_00BD9930`), the +0x40 dword, the four UUID dwords
   (+0x18 to +0x24), and the teach item (`FUN_00797970`).

A spec built from GeoData has no UUID, so **an item with a UUID never matches a cost**.

Emulator: items whose GeoData resource has `IsEquippableItem: false` (444 in 36731, listed in
`Data/Unequippable.txt` by `Tools/maps/make_unequippable.py`) are created without a UUID, also
when loaded from a save. Such items cannot be in a hand, the hotbar or an equipment slot, so no
reference needs their UUID. Every other item keeps its UUID for the hotbar and equipment
matching above.

## Player inventory

The Player lists its inventory items in `inventoryentitylist` (sync 81): an escaped count with
escape 0xF9 (8 bits), then one full-width u32 entity id per slot. Each id is an entity carrying
an `inventoryitemcomponent`. `maxinventoryslots` (sync 114) is ranged max 0xF0 (8 bits).

RPCs that point into the inventory (for example
[RequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem)) use the position in this
list as the slot number.

## Inventory item entity types

The entity type of an inventory item decides which components it has. Picking the wrong one
leaves those components at their defaults.

| Entity type | Adds | Use for |
|---|---|---|
| `BasicInventoryItem` | inventory item, perks, tags | everything else |
| `DurableInventoryItem` | + `clientdurabilitycomponent` | items with `RequiresDurability` in GeoData |
| `MaterialBasedInventoryItem` | + `materialcompositioncomponent` | items with `MaterialCategories` |
| `MaterialDurableInventoryItem` | both | both |

### clientdurabilitycomponent

Reader `FUN_00CBF020` (bindings vtable `0x0135333C`).

| Parameter | Encoding |
|---|---|
| durability | 1 "large" bit; then 32 bits if set, otherwise ranged max 0x7FFFF (19 bits) (`FUN_00CBEE30`) |
| durabilitymax | as durability |
| indestructible | 1 bit |
| showonui | 1 bit |
| lifetimedata | not decoded (`FUN_00BD6CA0`) |

Without it the durability is 0. The maximum is the `Health` stat of the item's
`PhysicalProperties` (sword 7500, dagger 6000, Explorer helmet 1600). The server generates
`Data/Durability.txt` from GeoData: 568 items.

### materialcompositioncomponent

Reader `FUN_00CDBED0` → `FUN_00CDC230` (bindings vtable `0x0135507C`).

| Field | Bits | Encoding |
|---|---:|---|
| count | 3 | escaped count, escape 4 |
| per material | 1 or 33 | optional u32: the material name's CRC (for example `Metal_Grey`) |

Without materials the item model renders purple. Each `MaterialCategories` slot
(Primary, Secondary, Tertiary, Quaternary) gets its `DefaultMaterial`, or the category's
material with `IsDefaultForCategory` (Metal_Grey, Fabric_White, Stone_Blue, Wood_Brown, ...).

Equipped and hotbar [item references](#item-reference) must carry the same material list.

### Placed devices

A device in the world, such as the Airship, takes its model materials from the
`inventoryitemspec` binding of `clientpickupcomponent` (reader `FUN_00BFB630`, case 0), an
[item reference](#item-reference) with the item's kind and material list. Without it the airship is
drawn with the wrong materials. The other bindings: 1 CanBePickedUp (1 bit), 2
CanPickUpPopulatedInventories (1 bit), 3 PickUpCondition.

#### Linked voxels

A device's collision is a set of voxels in the world, listed in the `voxels` parameter of
`clientvoxellinkcomponent` as `[[x, y, z], type]` offsets from the entity origin. The client
parses each entry into a 16-byte LinkedVoxel: type byte, then x, y, z ints (`FUN_00B13470`). The
component's parameter indices (`FUN_00B14C70`): 0 Voxels, 1 VoxelType, 2
CanReplaceVoxelsOfEntityID, 3 VoxelLinkParams, 4 PopulatedFromMeshData. 791 entity types have
the component.

The Airship lists 45 voxels of type 39, x and z from −1 to 1 and y from 0 to 4. Voxel 39 is
`Entity` (SharedVoxelData `Entity`): IsSolid and IsEntity true; IsRendered, IsDiggable,
IsPlaceable and CanStandOn false. The emulator writes these voxels into its chunks after the map
and saved edits load, so they arrive with the chunk data and are not saved as player edits.

#### Airship use prompt

`FUN_00897520` builds the prompt shown when the player targets the airship. If a list it
gathers is empty, the text is 0x586BB78E, "You cannot return to this Adventure if you leave!
Continue?". Otherwise the text is 0x5380C405, "This {devicename} requires the following to
{deviceinteraction}:", followed by the list. With the emulator's current world, the list shows
unrelated strings (0x59E6B46B "Adjust the music volume.", 0x74BAA021 "a tiger"), so the data it
reads is not set up yet.

## Tags: tagscomponent

Reader `FUN_00BD9A40` → `FUN_00BD9C30` (bindings vtable `0x0133BB48`). Both `taglist` and
`savedtaglist` use the same encoding:

| Field | Bits | Encoding |
|---|---:|---|
| count | 6 | escaped count, escape 0x20 |
| per tag | 1 or 33 | optional u32: the tag name's CRC |

Weapons have no `EquippedAction`; their `AbilitiesSets` hand out abilities only to an entity
tagged `Player` (all 11 ability sets in GeoData use that tag). The server gives the Player
entity that tag, and items the tags from their GeoData `TagList` (`Data/ItemTags.txt`, 971
items). Verified in client memory: the player's tag component holds `0xCDE4B742` ("Player").
