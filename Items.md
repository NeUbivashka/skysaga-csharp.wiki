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
| amounts: count | 3 | escaped count, escape 4 |
| amounts: each | 1 or 33 | optional u32 |
| quantity | 1 or 33 | optional u32 |
| item uuid | 1 or 129 | [UUID](Packet-Format#uuids) |
| detail kind | 2 | ranged max 2 |
| detail | varies | kind 0: UUID; kind 1: string; kind 2: nothing |

An empty reference (kind 0, no amounts, nothing optional, detail kind 0 with no UUID) is
**19 bits**. A reference to an item by its UUID, with detail kind 0 and no detail UUID, is
**147 bits**.

The client matches equipped and hotbar items to inventory items by UUID, so inventory item UUIDs
must stay the same across sessions. The server saves them with the inventory.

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

## Player inventory

The Player lists its inventory items in `inventoryentitylist` (sync 81): an escaped count with
escape 0xF9 (8 bits), then one full-width u32 entity id per slot. Each id is an entity carrying
an `inventoryitemcomponent`. `maxinventoryslots` (sync 114) is ranged max 0xF0 (8 bits).

RPCs that point into the inventory (for example
[RequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem)) use the position in this
list as the slot number.
