# Equipment and Hotbar

## Equipped items

`clientequippeditemcomponent` on the Player. Bindings vtable `0x01341B1C`, reader `FUN_00BFF590`.

| Sync | Parameter | Encoding |
|---:|---|---|
| 9 | autoequip | 1 bit |
| 50 | equippeditemspecs | escaped count, escape 9 (4 bits), then one [item reference](Items#item-reference) per slot |
| 102 | legactions | CRC value: presence bit, full-width u32 |

`legactions` is the equipped action bound to the kick key (Tab). The Player entity defines it as
`kick`, the EquippedAction `Kick`. Sent empty, the key does nothing and the client sends nothing.

### Equipment slots

Slot names are at `0x013415D4`. The same numbers are the `location` field of the equip RPCs.

| Slot | Name |
|---:|---|
| 0 | LeftHand |
| 1 | RightHand |
| 2 | Head |
| 3 | Torso |
| 4 | Legs |
| 5 | Arms |
| 6 | Device |
| 7 | Backpack |
| 8 | AdditionalHeadFeature |

With armour in slots 2 to 5 and the camera in third person, the customised character is visible
in the world.

### Player armour sits at its slot index

The player's armour must sit in `inventoryentitylist` at the index of its equipment slot, as
for other entities below: head 2, torso 3, legs 4, arms 5. With the arms piece at 4 and the legs
piece at 5, the first-person view showed the boots and no hands; with each at its own index the
hands are drawn in their gloves.

Equipping and unequipping armour moves the item, and the client predicts the move, so the server
has to make the same one:

- [RequestUnEquipInventoryItem](Client-RPCs#16-requestunequipinventoryitem) for an armour slot
  moves the item to the first empty index from 9. Unequipping torso, arms and legs with 9 to 20
  full put them at 21, 22 and 23.
- [RequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem) for an armour slot names
  the item's current index (`inventorySlot`); the item moves to the slot's index.

The server applies the same move to its own list but must not send `inventoryentitylist` back.
Resending it crashed the client on every armour change (access violation at `0x00B43D84` or
`0x00707B9B`). The crash dumps show the path: RPC_EntitySync_Handler → Entity_ApplySync →
Entity_ApplySyncEx → `FUN_00B44CD0` → the component's change handler (`FUN_00993890`, run when
binding 0 or 3 changed) → `FUN_009947F0` → `FUN_00C3DAE0`. That function walks the cached
per-slot data (`+0xC0`, 0x48-byte entries) and the new list (0x24-byte entries) side by side,
bounded only by the cached list, and takes the entity pointer from each new entry without
checking it. The list the emulator sent was nine entries [too short](Devices-and-Interaction#inventory-size), which was found later.

### Other players' armour

Other clients draw a player's armour the same way as for NPCs: from the item entities in that
player's `inventoryentitylist`, at the slot indexes. So, as an emulator choice:

- When a player enters a world, the other clients get the player's item entities before the
  player itself.
- After an armour equip or unequip, the moved list is sent to every client except the owner.
  The change handler `FUN_00993890` runs for other players' inventories too.

### Send items before their owner

Every inventory item entity must reach the client before the entity whose
`inventoryentitylist` holds it. With the Player sent before its own items, the sword and dagger
did not swing; with the items sent first, they do.

### Equipped items on other entities

The same component draws the armour and weapons of NPCs and creatures. For an equipped item to
be drawn, three things must hold:

- The item is a real inventory item entity, sent to the client before the entity that wears
  it. An equipped item whose entity the client does not have yet crashed the client with
  "Force crash: Null ComponentRef" at `0x00709A1C`, while attaching the item to the hand
  (`FUN_007C03B0`).
- The item entity sits in the wearer's `inventoryentitylist` **at the index of its equipment
  slot**: torso armour at index 3, legs at 4, and so on. Items listed from index 0 upwards were
  drawn in the wrong places: torso armour where the head goes, heads hidden. With weapons the
  client crashed while drawing, reading freed memory at `0x004AE7E9`.
- The reference in `equippeditemspecs` carries the item's UUID and its material list.

NPC and creature types name their equipment in the `inventoryloadout` parameter, a GeoData
`InventoryLoadOuts` entry. Each entry gives one or more slots and an `InventoryLoadOutLists`
list. Each list entry is an item spec with a biome filter, and the creature's own biome is its
`nativeto<biome>` tag. The emulator builds the equipment with
`Tools/maps/make_creature_loadouts.py`.

### Equip flow

When the player picks a hotbar slot, the client sends, in order:

1. [RequestUnEquipInventoryItem](Client-RPCs#16-requestunequipinventoryitem) for the hand being
   freed;
2. [RequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem) for the slot's item;
3. [UISettingsSelectHotbarSlot](Client-RPCs#19-uisettingsselecthotbarslot).

The client holds the item only after `equippeditemspecs` syncs back with it. Pressing the active
slot again unequips both hands.

The right mouse button uses the item in the right hand. With the pickaxe held, the client sends
EntityPerformedAbility (77) and RunActionList (29, action list 1731) about every 0.35 s.

### Items in the hands when a world loads

After a world loads the client does not equip the item of `lastactivatedslot` and sends no equip request. It holds what
slots 0 and 1 of `equippeditemspecs` say in the first sync of the player. So the server has to keep the held items itself.

The emulator saves the item UUID of each hand with the client settings (`HeldLeft`, `HeldRight` in the JSON column `settings`; a save
without them means empty hands). On arrival it looks the UUIDs up in the inventory and fills the two slots before the player is sent.
An item that is not in the inventory leaves the hand empty. The held block of each hand is restored too, so a block can be placed
at once. In matches and the Blueprint Studio, which have a temporary inventory, the values from outside are kept.

Tested in game: an item in the right hand stays after travelling from an island to the hub and another player sees it; a stone
block in the left hand stays after a restart of the client and can be placed without selecting it again. Not tested: two-handed items, the
hands after a match or the Studio.

### Two-handed items

Resources with `IsTwoHanded` (resource `+0x10E`, 788 items in 36731, among them windows, doors
and benches) take both hands. `FUN_00BFD680` equips such an item into LeftHand and RightHand
together. The server has to mirror it:

- equipping a two-handed item puts it in slots 0 and 1, in `equippeditemspecs` and in the
  hotbar slot's two hands;
- equipping a one-handed item into one hand clears the other hand if it holds a two-handed item;
- unequipping a two-handed item clears both hands.

With the item in the left hand only, it was drawn in one hand and only the left mouse button
used it.

### Moving an item between hands

Dragging an item from one hand of a hotbar slot to the other sends
UISettingsSetHotbarSlotItemSpec only for the new hand, then the unequip and equip requests; the
old hand is not cleared. The emulator clears the other hand when it holds the same item instance
(same item UUID); without that the slot showed the item in both hands. Tested in game.

## Client settings

`clientsettingscomponent` on the Player. Bindings vtable `0x013456C0`, reader `FUN_00C265A0`.
The client applies its settings from here, not from its own RPCs: the RPCs report a change, the
server stores it and syncs it back. The server also saves these per player.

| Binding | Sync | Parameter | Encoding |
|---:|---:|---|---|
| 0 | 74 | hotbarslotresources | see below |
| 1 | 94 | lastactivatedslot | ranged max 5 (3 bits), `FUN_00C25D30` |
| 2 | 33 | currentgameplaycamerastate | 2 bits, see below |
| 3 | 116 | minimapsettings | `FUN_00C26F60`: the fields of [RPC 20](Client-RPCs#20-uisettingssetminimapsettings) |
| 4 | 161 | uisettings | the 8 bits of [RPC 21](Client-RPCs#21-uisettingssetuisettings), `FUN_00C27030` |
| 5 | 27 | controlsettings | 1 bit (`+0xBE`) |

### hotbarslotresources

Readers `FUN_00C26E70` and `FUN_00C26D30`.

| Field | Bits | Encoding |
|---|---:|---|
| count | 3 | escaped count, escape 6 |
| per slot: slot | 32 | full-width u32, the slot number |
| per slot: left hand | varies | item reference |
| per slot: right hand | varies | item reference |

There are 6 hotbar slots, numbered 0 to 5.

### currentgameplaycamerastate

`FUN_00C25C50`.

| Field | Bits | Stored at | Meaning |
|---|---:|---|---|
| thirdPerson | 1 | `+0xBD` | 1 = third person. The client default is 0, first person, in which the player never sees their own character |
| state | 1 | `+0xBC` | ranged max 1, meaning unknown |
