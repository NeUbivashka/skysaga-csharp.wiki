# Client RPCs

Payloads the client sends to the server, taken from each RPC's send stub. A stub starts the
packet with `FUN_00BC56B0(ordinal, ...)`, writes the fields inline or through a writer function,
and may log the call as JSON. Where a JSON printer could be read, the field names below are the
client's own.

**Size** is the payload in bits, after the packet id. **Total** is the whole packet in bytes,
id included. Field encodings are described in [Packet Format](Packet-Format).

Server handlers live in `Servers/Alpha10/SkySaga.Game/Packets`, one class per RPC.

## Summary

| Ordinal | Wire id | RPC | Size (bits) | Total (bytes) |
|---:|---|---|---:|---:|
| 15 | `95` | RequestEquipInventoryItem | 46 | 7 |
| 40 | `AE` | EntityLanded | 24 | 4 |
| 29 | `A3` | RunActionList | 345 | 45 |
| 77 | `D3` | EntityPerformedAbility | 383 | 49 |
| 16 | `96` | RequestUnEquipInventoryItem | 5 | 2 |
| 17 | `97` | UISettingsSetGameplayCameraState | 2 | 2 |
| 18 | `98` | UISettingsSetHotbarSlotItemSpec | 5 + item reference | varies |
| 19 | `99` | UISettingsSelectHotbarSlot | 3 | 2 |
| 20 | `9A` | UISettingsSetMiniMapSettings | 13 + 1 per toggle | varies |
| 21 | `9B` | UISettingsSetUISettings | 8 | 2 |
| 22 | `9C` | UISettingsSetControlSettings | 1 | 2 |
| 23 | `9D` | SetEmoteBinding | 9 | 3 |
| 30 | `A4` | EnteredGameplay | 0 | 1 |
| 34 | `A8` | SetCurrentEmote | 37 | 6 |
| 39 | `AD` | IFellTooFar | 0 | 1 |
| 51 | `B9` | SetPlayerState | 4 | 2 |
| 52 | `BA` | SetPlayerMentalState | 3 | 2 |
| 53 | `BB` | SetCharacterCustomisationData | 263 | 34 |
| 54 | `BC` | QueueRecipeOnEntity | 88 + item references | varies |
| 55 | `BD` | CollectCraftedItemInSlot | 38 | 6 |
| 59 | `C1` | InventoryItemDrop | 48 or 73 | 7 or 11 |
| 60 | `C2` | InventoryItemDestroy | 48 or 73 | 7 or 11 |
| 65 | `C7` | InventoryItemTransferAll | 65 | 10 |
| 66 | `C8` | InventoryCompact | 32 | 5 |
| 67 | `C9` | InventorySort | 36 | 6 |
| 68 | `CA` | InventoryArrange | 40 + 8 per slot | varies |
| 75 | `D1` | [AoETriggered](Server-RPCs#75-aoetriggered) | 85 (117 with an effect) | 12 or 16 |
| 76 | `D2` | SetInputMovement | 31 | 5 |
| 90 | `E0` | AllowFriendToEditHomeIsland | 130 (2 without UUID) | 18 |
| 135 | `FF 0E` | JoinDestinationSelectionWorld | 32 | 6 |
| 155 | `FF 22` | EntityMoved | 64 | 10 |
| 160 | `FF 27` | SetLookAtDirection | 30 | 6 |
| 170 | `FF 31` | TouchedVoxelTrackingSyncUp | 7 + 40 per entry | varies |
| 257 | `FF 88` | PlayerHitByAnother | 96 | 14 |
| 260 | `FF 8B` | EquipmentMaterialChanged | 45 (13 without a material) | 8 |
| 280 | `FF 9F` | PlayerDodged | 4 | 3 |
| 286 | `FF A5` | ProjectileImpacted | 81 | 13 |
| 295 | `FF AE` | PerformJump | 0 | 2 |

## Equipment

### 15 RequestEquipInventoryItem

Stub `FUN_00956A20`. Sent when the player picks a hotbar slot or equips an item from the
inventory.

| Field | Bits | Encoding |
|---|---:|---|
| location | 4 | equipment slot, ranged max 9 (see [Equipment and Hotbar](Equipment-and-Hotbar#equipment-slots)) |
| inventoryOwner | 32 | full-width u32, the entity that holds the inventory (the player) |
| inventorySlot | 8 | ranged max 0xF9 (`FUN_008575B0`), index into the owner's `inventoryentitylist` |
| fromUserCommand | 1 | |
| findSuitableSlot | 1 | |

Example: `95 10 00 00 00 51 08` is right hand, owner 5, inventory slot 16, from the user.

The client holds the item only after the Player's `equippeditemspecs` says so. The server puts
the item into that slot and lets the parameter sync back.

### 16 RequestUnEquipInventoryItem

Stub `FUN_00956F70`.

| Field | Bits | Encoding |
|---|---:|---|
| location | 4 | equipment slot, ranged max 9 |
| fromUserCommand | 1 | |

The server clears that slot of `equippeditemspecs`.

## Inventory

Both are sent by the backpack sort handler `FUN_00994170(mode, flag)`. Modes 0 to 2 send
InventorySort; mode 3 sorts on the client and sends InventoryArrange.

### 67 InventorySort

Stub `FUN_00997030`.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the inventory owner |
| mode | 3 | ranged max 4 |
| flag | 1 | bit |

Seen: `C9 00 00 06 A6 00` (mode 0) and `C9 00 00 06 A6 20` (mode 1), entity 1702.

The client's comparator for the same sort (`FUN_00DD8960`, entries built by `FUN_00994170`) puts
empty slots last, then swaps the two items when the flag is set, then by mode:

| Mode | Order |
|---:|---|
| 0 | entry `+0xC` definition's `+0x20` ascending (none = 16, sorts last), then its name string (`+4`, `+0x24`) |
| 1 | entry `+4` descending, then entry `+8` × `+4` descending, then mode 0 |
| 2 | entry `+8` × `+4` descending, then mode 0 |
| 3 | display name |

Entry `+4` is `FUN_00BA79D0` plus 6 when `FUN_00BA8E80` holds. `FUN_00BA79D0` takes the resource
value at `+0xCC` and raises it with a value that depends on the item kind. Entry `+8` is the item
component's `+0x48`. The `+0x20` field has 16 values, as ObjectType does; the server uses
ObjectType for it. ObjectType order (name table `0x01404B60`): Voxel, Generic, Generated, Tool,
CraftingDevice, Currency, Clothing, Consumable, Furniture, PortalStone, MysteryBox, Key,
SpawnCreature, LogicNetworkDevice, InteractableDevice, VoxelProp. RarityLevel order (`0x01404B2C`):
Common, Uncommon, Rare, Epic, Legendary, Unknown.

### 68 InventoryArrange

Stub `FUN_00995080`, list writer `FUN_00997F70`.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the inventory owner |
| count | 8 | ranged max 0xF0; at 0xF0 a bit, then a u32 when set |
| slots | 8 each | ranged max 0xF9 |

The client builds the order with `FUN_00C3F1B0` and the comparator `FUN_00DD8960` (mode 3
compares the item names). The list holds the occupied backpack slots only, in the new order:
entry *i* is the slot whose item moves to the *i*-th backpack slot (slot 9 + *i*). With 33 items
and one of them moved to slot 42, the list was `2A 0A 0B ... 29`: the backpack is packed from
slot 9 and the slots after the last item are empty.

### 66 InventoryCompact

Sent when the player presses the compact button in an inventory window. The client merges
nothing itself: it sends the RPC and waits for the server's sync.

**Trigger.** The inventory window class (vtable `0x01301EF0`, constructor `FUN_009B9030`; the
same class backs the chest window `ui_chest_mmo` / `Vault` and the firework launcher) checks its UI
events every frame in `FUN_009B9820`. The UI event `CompactAll` (name `0x01301B5C`, event handle
`DAT_01458EF4`) calls `FUN_009940E0`, which passes the window's `+0xBC` field to the send stub
`FUN_00995460`. The same `+0xBC` field is the entity that 67 InventorySort sends, so it is the
entity whose inventory the window shows: the player for the backpack, the chest for a chest.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the inventory owner |

Total: 1 id byte + 32 bits = 5 bytes. For player entity 1702 (`0x6A6`) the layout gives
`C8 00 00 06 A6`.

The client has no reply RPC. It shows the result from the entity sync that follows:

1. `InventorySlotData` of each stack whose count changed ([Entity Sync](Entity-Sync)).
2. `InventoryEntityList` of the owner's `clientinventorycomponent`, with a 0 in each slot whose
   stack was emptied.
3. `EntityRemoved` for each emptied stack entity, sent after that sync.

What "compact" does is not in the client. The emulator's rule is an interpretation:

- Only the backpack is compacted: positions from 9 (after the equipment positions 0–8, see
  [Equipment and Hotbar](Equipment-and-Hotbar)) to the end of `InventoryEntityList`. Items do not
  change slot.
- Stacks are taken from the last slot backwards. Each one pours into the earliest stack of the same
  item (same item name CRC and the same `MaterialList`) until that stack reaches its limit
  ([Stack limits](Devices-and-Interaction#stack-limits)), then into the next such stack.
- A stack that reaches 0 is removed: its slot becomes 0 and its entity is deleted.
- Any entity other than the player's own is ignored, so compacting a chest does nothing.

Emulator: `Packets/InventoryCompact.cs`.

### 70 StorageItemSell

Send stub `FUN_00997870`, called only from `FUN_009939D0`. Nothing in the 36731 client calls
`FUN_009939D0` (no calls, no pointers to it), so the client never sends this RPC. A server does
not need to handle it. The layout, for reference:

| Field | Bits | Encoding |
|---|---:|---|
| slot | 8 | ranged max 0xF9 (`FUN_008575B0`); `FUN_009939D0` clamps the slot to 0xF9 first |
| value | 32 | full-width u32, the second argument of `FUN_009939D0` |

The meaning of the u32 is not known. The client has no handler for any of the RPCs 65, 66,
69 or 70 (the handler registration `ClientNet_RegisterRpcHandlers` has no entry for them).

### 71 StorageItemBuy

Send stub `FUN_009974D0`, called only from `FUN_00993D70`. Nothing in the 36731 client calls
`FUN_00993D70` (no calls, no pointers to it), so the client never sends this RPC. A server does
not need to handle it. The layout, for reference:

| Field | Bits | Encoding |
|---|---:|---|
| slot | 8 | ranged max 0xF9 (`FUN_008575B0`); `FUN_00993D70` clamps it to 0xF9 first |
| quantity | 1+7 or 1+32 | see [Item amounts](#item-amounts) |

The fields use the same writers as [InventoryItemDrop](#59-inventoryitemdrop-and-60-inventoryitemdestroy).

### 65 InventoryItemTransferAll

Sent when the player presses "Take all" in a chest window. The client moves nothing itself: it sends
the RPC and waits for the server's sync.

**Trigger.** The inventory window checks two UI events every frame in `FUN_009B9820`. Both call the
method at vtable `+0x50` of the window's `+0x13C` inventory component (`FUN_00994040`, vtable
`0x012FE518`), which calls the send stub `FUN_00996620`:

| UI event | Event handle | Flag |
|---|---|---:|
| `TakeAll` (name `0x01301B44`) | `DAT_013FF65C` | 0 |
| `TakeAllExisting` (name `0x01301B4C`) | `DAT_01458EF0` | 1 |

The chest window has a button for `TakeAll` only; its sort list offers A - Z, Rarity and Type. Nothing
that fires `TakeAllExisting` was found in the game, so flag 1 has not been seen on the wire.

| Field | Bits | Encoding |
|---|---:|---|
| source | 32 | full-width u32, the entity whose inventory the window shows (component `+0xBC`) |
| target | 32 | full-width u32, the entity that receives the items |
| existingOnly | 1 | bit, 1 for `TakeAllExisting` |

Total: 1 id byte + 65 bits = 10 bytes. Seen: `C7 00 00 00 AD 00 00 00 EF 00`, chest 173 to player 239.

The client has no reply RPC. It shows the result from the entity sync, as for
[InventoryCompact](#66-inventorycompact): `InventorySlotData` of changed stacks, `InventoryEntityList`
of both inventories, then `EntityRemoved` for stacks that were merged away.

What the server does with the items is not in the client. The emulator's rules:

- One side must be the player and the other the entity the player is using
  (`clientuseentitycomponent.usingentityid`), otherwise the request is ignored. A target with
  `islootfountain` true is refused.
- Source slots are processed in order from slot 9. Each stack first fills stacks of the same item (same
  item name CRC and the same `MaterialList`) in the target up to the
  [stack limit](Devices-and-Interaction#stack-limits); the rest takes the first free slot from 9.
- What does not fit stays in the source.
- With `existingOnly` set, only items the target already held before the request are moved. This
  meaning is taken from the event name and is untested.

Example, tested in game: a chest with 20 and 5 Apple, 3 Chest_Major_Wood and 2 Cart_Wood, and a player
with 990 Apple. After "Take all" the chest is empty and the player has 999 and 16 Apple and the other
two stacks.

Emulator: `Packets/InventoryItemTransferAll.cs`.

### 59 InventoryItemDrop and 60 InventoryItemDestroy

Stubs `FUN_00857880` (drop) and `FUN_00995800` (destroy), same fields:

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the inventory owner |
| slot | 8 | ranged max 0xF9 (`FUN_008575B0`) |
| quantity | 1+7 or 1+32 | see [Item amounts](#item-amounts) |

Seen: drop `C1 00 00 06 A6 0D 01` (slot 13, 1), destroy `C2 00 00 06 A6 09 03` (slot 9, 3).

### Item amounts

RPCs that take an amount of items out of a stack write it with `FUN_00857520`:

* 1 bit 0, then a ranged number with maximum 0x40 (7 bits), for amounts up to 64;
* 1 bit 1, then 32 bits with the bytes of the number in **little-endian** order. This is not the
  full-width u32 of the other fields, which is big-endian. 100 is sent as `64 00 00 00`.

Used by 59, 60, 63, 64, 71 and [119](Blueprints#at-the-projector-client---server). Read as big-endian,
moving more than 64 items at once asks for a huge number. Emulator: `BitStreamExtensions.ReadItemAmount`.

## Actions

### 29 RunActionList

Stub `FUN_00A51A10`. Sent for every use of an equipped item: each pickaxe swing (about every
0.35 s while the button is held), each block placement. Always 345 bits.

| Field | Bits | Encoding |
|---|---:|---|
| actionList | 32 | full-width u32. Seen: 1731 pickaxe swing; 1719, 1512, 1509 block placement; 1874 no voxel target |
| entity | 32 | full-width u32, the acting entity: the player, or a [projectile](#286-projectileimpacted) the player launched |
| unknown | 1 or 33 | optional u32 (`FUN_00799710`); constant for a given action within a session |
| unknown | 1 or 33 | optional u32 |
| origin | 49 | position (`FUN_00859080`): X 17, Y 15, Z 17 |
| aim | 24 | direction (`FUN_008621B0`), 3 × 8 bits |
| power | 6 | ranged max 0x20 (`FUN_009C2F80`), 32 = full strength. 32 for swings, throws and bow shots, however long the button was held (0.1 to 3 s tried); less than 32 for voxels away from the centre of an [explosion](Creature-AI#player-projectiles) |
| target: hasVoxel | 1 | 1 when a voxel was hit |
| target: voxel X | 11 | ranged max 0x400, world voxel coordinate (`FUN_00A51340`) |
| target: voxel Y | 8 | ranged max 0xE0 |
| target: voxel Z | 11 | ranged max 0x400 |
| target: entity | 32 | full-width u32, 0 when the target is a voxel |
| target: hit point | 49 | position |
| target: normal | 24 | direction; the face that was hit, e.g. (0, 1, 0) for the top |

The actionList id is the `+0x34` field of the list being run (`FUN_00A50EA0`). Every
EquippedAction owns three action lists, even when its AreaOfEffect has no actions: id =
1262 + 3 × EquippedAction index + slot, where slot 0 is the AreaOfEffect list, 1
OnActiveWindowEntered and 2 OnActiveWindowExited. Every captured id fits:

| Id | EquippedAction (index) | List |
|---|---|---|
| 1709 | Pick_Basic_1 (149) | AreaOfEffect: entity action Dig_NoCancel |
| 1710 | Pick_Basic_1 (149) | OnActiveWindowEntered: voxel action Dig |
| 1719 | PlaceVoxel (152) | OnActiveWindowEntered: voxel action PlaceVoxel |
| 1730 | SharpRock_Basic (156) | AreaOfEffect: entity action Dig_NoCancel |
| 1731 | SharpRock_Basic (156) | OnActiveWindowEntered: voxel action Dig |
| 1763 | Sword_Basic_1 (167) | AreaOfEffect: entity action BasicAttack |
| 1764 | Sword_Basic_1 (167) | OnActiveWindowEntered: voxel action Dig |

A melee swing runs the area of effect list and the active window list of its equipped action
and sends one RunActionList for each. Both carry the target entity when one is hit, but only the
area of effect list holds entity actions. Id 1874 (seen with no target) is past the 198
EquippedActions and has not been identified.

**Ids of the other lists.** The lists are numbered one after another in this order, so the first
EquippedAction list is 1262:

| Table | Lists | First id |
|---|---:|---:|
| `AlwaysActions` (only actions that hold action lists, in table order) | 67 | 1150 |
| `AnimatedSequences` | 16 | 1217 |
| `Emotes` | 29 | 1233 |
| `EquippedActions` | 198 × 3 | 1262 |
| `ProjectileComponentData` | 2 each | 11311 |

A projectile's list is 11311 + 2 × `ProjectileComponentData` index + slot, slot 0 `OnImpactActions`,
1 `OnLifetimeExpiredActions`. The tables between EquippedActions and ProjectileComponentData have not
been listed. Checked against the running client with three bombs:

| Bomb | Launch list | Impact list | Explosion list |
|---|---:|---:|---:|
| `Weapon_Explorer_Generic_Bomb_0` | 1599 | 11335 | 1155 `BombExplode_Small` |
| `Weapon_Explorer_Generic_Bomb_1` | 1608 | 11337 | 1154 `BombExplode_Medium` |
| `Weapon_Explorer_Generic_Bomb_4` | 1635 | 11343 | 1152 `BombExplode_Huge` |

Emulator: `Tools/maps/action_lists.py` (`always_action_lists`, `projectile_action_lists`).

The target block is written by `FUN_00A51EC0`. A placed block goes to `voxel + normal`. World
voxel `v` is chunk `v / 32`, local coordinate `v % 32`.

Example, a pickaxe hitting the top of voxel (17, 31, 60):

```
A3 00 00 06 C3 00 00 00 14 B0 F3 37 D8 4E 5F 90 BA ...
```

#### Beta 1 (38328)

Ordinal 33, stub `FUN_00B0A3C0`; the body is written by `FUN_00B0A7D0`. 335 bits.

| Field | Bits | Encoding |
|---|---:|---|
| actionList | 32 | full-width u32 |
| entity | 32 | full-width u32, the acting entity (no presence bit) |
| item | 32 | full-width u32, the inventory item used (no presence bit) |
| origin | 49 | position |
| aim | 24 | direction |
| swing | 6 | ranged max 0x20 |
| target | 193 | as in Alpha 10 (`FUN_00B0A870`), followed by one more direction (24 bits) |

**Action list ids.** Every action list takes its id from the global counter `DAT_015DEC38` when it is resolved (`FUN_00D09630`; list vtable `0x014FFD08`, id at `+0x14`). EquippedActions are resolved in ascending order of the CRC of their name, three lists each:

id = 26693 + 3 × rank + slot

- rank: the position of the EquippedAction when sorted by name CRC.
- slot: 0 AreaOfEffect, 1 OnActiveWindowEntered, 2 OnActiveWindowExited.

All 241 EquippedActions match the lists found in the running client's memory. For example, 26822 is the AreaOfEffect list of `Pick_Basic_1` (`Pick_Basic_1_Attack`) and 26823 its OnActiveWindowEntered list (`Pick_Basic_1_ActiveEntered_Dig`). Each list entry is 0x14 bytes and holds the CRC of the action name.

**Lists the client sends.** The run function (`FUN_00DA9FC0`, overridden by `FUN_00B09950` to send the RPC) sends a list only if at least one of its actions has a client handler (`FUN_00D09C30`). AttackAction has none, so attack lists never arrive. A melee swing sends only its OnActiveWindowEntered dig list, and that list's target carries the entity under the swing.

**Auto-placed blocks.** With the boots ([Perks](Perks#perks-of-an-item)) the client sends RunActionList 1719 with the cell under the feet and the normal (0,0,0), without an
EntityPerformedAbility before it. A placement into an occupied cell must be refused and the voxel sent again: a held key repeats the request, and the block would be used up each time.

### 77 EntityPerformedAbility

Stub `FUN_00A77B10`. Sent about 150 ms before each RunActionList, for the same action.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the acting entity |
| item | 32 | full-width u32, the inventory item used (seen: the pickaxe, stone, torch) |
| action context | 281 | `FUN_007E80E0`, see below |
| action | 1 or 33 | optional u32: CRC32 of the EquippedAction name (e.g. `Sword_Basic_1`, `Dagger_Basic_2`) |
| unknown | 1 | 1 in every capture |
| unknown | 4 | ranged max 8; 0 in every capture |

Action context, in stream order:

| Field | Bits | Encoding |
|---|---:|---|
| performer | 1 or 33 | optional u32: the key of the ActionComponent performer that runs the action, see [Creature AI](Creature-AI#performers) |
| properties | 1 or 33 | optional u32: CRC32 of the action's PhysicalProperties name (e.g. `Action_Dagger_Basic_2`) |
| position | 49 | X 17, Y 15, Z 17 bits (`FUN_007D66A0`) |
| direction | 24 | 3 × 8 bits, `v * 64 + 0x40` (`FUN_007D6590`) |
| power | 6 | ranged max 0x20; the client uses value / 32; 32 in every capture |
| target | 137 | flag bit, extents (11, 8, 11 bits), entity u32, position 49, direction 24 (`FUN_007E8220`) |

All CRCs are the lower-cased CRC32 of `CalculateHash`. The layout was checked bit for bit on
captured packets: the action CRC starts at bit 354 of the 392-bit message.

The item field is how the server knows which hand acted: RunActionList itself does not say.
The action field is how the server knows what the player is doing before the hit: creature AI
uses its tags (see [Creature AI](Creature-AI#what-the-player-is-using)).
With an item in each hand, the left mouse button uses the left-hand item and the right button
the right-hand one. Action list 1719 is a block placement, 1731 a pickaxe swing.

The client shows the cracks itself; the block only disappears when the server sends
[PartialChunkEditsSync](World-Edits) setting it to air.

#### Beta 1 (38328)

Ordinal 85, stub `FUN_00B35EF0`:
- the RunActionList body (`FUN_00B0A7D0`);
- two optional u32 (`FUN_007E7780`); the second is the CRC of the EquippedAction name (e.g. `Pick_Basic_1`);
- one bit;
- a small ranged value;
- a u64.

The target entity is always 0, because the packet is sent when the swing starts.

## Settings

All of these only report a change. The client applies settings from the Player's
`clientsettingscomponent`, so the server stores the value there and it syncs back. See
[Equipment and Hotbar](Equipment-and-Hotbar#client-settings).

### 17 UISettingsSetGameplayCameraState

Stub `FUN_009C37D0`.

| Field | Bits | Encoding |
|---|---:|---|
| thirdPerson | 1 | 1 = third person |
| state | 1 | ranged max 1, meaning unknown |

### 18 UISettingsSetHotbarSlotItemSpec

Stub `FUN_009C3BE0`. Sent when an item is dragged onto or off a hotbar slot.

| Field | Bits | Encoding |
|---|---:|---|
| slot | 3 | ranged max 5 |
| hand | 2 | ranged max 2: 0 = left, 1 = right |
| item | varies | [item reference](Items#item-reference), writer `FUN_0085A490` |

### 19 UISettingsSelectHotbarSlot

Stub `FUN_009C30B0`.

| Field | Bits | Encoding |
|---|---:|---|
| slot | 3 | ranged max 5 |

### 20 UISettingsSetMiniMapSettings

Stub `FUN_009C4080`. The same fields as the `minimapsettings` sync (see
[Client settings](Equipment-and-Hotbar#client-settings)):

| Field | Bits | Encoding |
|---|---:|---|
| first | 1 | bit (`+0x14` bit 0) |
| second | 1 | bit (`+0x14` bit 1) |
| toggle count | 5 | ranged max 0x19; at 0x19 a bit, then a u32 when set (`FUN_009C4C90`) |
| toggles | 1 each | bit |
| value | 6 | ranged max 0x20 (`FUN_009C2F80`) |

Seen: `9A 00 00` (no toggles) and `9A 32 FF DF FF 80` (25 toggles).

### 21 UISettingsSetUISettings

Stub `FUN_009C4420`, writer `FUN_009C4DE0`, JSON printer `FUN_009C4AF0`.

| Field | Bits | Encoding |
|---|---:|---|
| DisableAutoQuestTracking | 1 | |
| DisableSocialNotifications | 1 | |
| DisableMysteryBoxNotifications | 1 | |
| DisplayTimeMode | 2 | ranged max 2 |
| QuestTrackerSort | 3 | ranged max 4 |

Seen on the wire: `9B 00` (all defaults) and `9B 08` (DisplayTimeMode = 1).

### 22 UISettingsSetControlSettings

Stub `FUN_009C3460`. One bit; its meaning has not been identified.

## Emotes

`clientemotecomponent` on the Player, reader switch `FUN_00B47BB0`, writer `FUN_00B47DB0`.
Emote values are ranged with max = the client's emote table count − 1 (`DAT_01487BCC + 0x1B60`),
0 = none. The server sends GeoData `Emotes` index + 1, as for other GeoData tables.

| Binding | Sync | Parameter | Encoding |
|---:|---:|---|---|
| 0 | 45 | emoteid | emote (`FUN_00B477F0`) |
| 1 | 46 | emotetriggered | 8 bits |
| 2 | 11 | availableemotes | count ranged max 0x100 with escape, then emotes (`FUN_00B480F0`) |
| 3 | 122 | numberofemotescrollsused | ranged max 0x100 (`FUN_00B47760`) |
| 4 | 91 | keyboundemotes | count ranged max 8 with escape, then emotes (`FUN_00B47E90`) |

The entity default of `keyboundemotes` is thanks, yes, no, shrug, empty, cheer, dance, taunt.
GeoData marks 13 of the 29 emotes `MakeAvailableToNewPlayers`.

### 23 SetEmoteBinding

Stub `FUN_007C2490`, sent by `FUN_007C1BB0` after it changes the local `keyboundemotes` entry.

| Field | Bits | Encoding |
|---|---:|---|
| slot | 4 | ranged max 8 (`FUN_007C1F90`) |
| emote | 5 | ranged emote (`FUN_007B8200`) |

### 34 SetCurrentEmote

Stub `FUN_007C2060`, sent by `FUN_007C18B0`. The client first sets its own `emoteid`; choosing
the emote that is already playing sends 0.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| emote | 5 | ranged emote |

The server stores the emote in `emoteid`. It also adds one to `emotetriggered` for every emote other than 0 (emulator interpretation: the reader `FUN_00B47BB0` keeps separate change flags for the two parameters, 1 and 2; which one starts the animation on other clients has not been read yet).

### 105 NarrativeCompleted

Sent for every line of a conversation when the player closes it; several lines clicked through quickly arrive together.

| Field | Bits | Encoding |
|---|---:|---|
| narrative | 10 | ranged max 533: index into `Narrative` + 1 |
| narrative list | 9 | ranged max 323: index into `NarrativeLists` + 1 |
| flag | 1 | always 0 so far |
| entity | 32 | the NPC |

The server advances `CompleteNarrative` quests, runs the actions of the line and of the list, and adds the line to
[narrativescompleted](Quest-Chains#conversations-narrativescompleted).

### 164 SetPlayerSigil

Stub `FUN_00949950`. Sent when the player picks the sigil shown next to their name.

| Field | Bits | Encoding |
|---|---:|---|
| sigil | 5 | ranged index into the 27-entry sigil table (`0x1EC0`, `FUN_007B8200`); the stub clamps it to the table |

Other clients only see the choice through `clientplayernamecomponent.currentsigil`
([Entity Sync](Entity-Sync)). The emulator accepts a sigil from the player's
`availableplayersigillist`, sets `currentsigil` (synced to every client) and saves it with the
character. Where the sigils come from: [medals](Quest-Chains#medals).

## Player state and movement

### 39 IFellTooFar

Stub `FUN_00B24EC0`, no payload. Its only caller is `FUN_00B24B10`, a virtual method (vtable
entry at `0x01331618`) that sends it only for the local player's entity. The client did not
send it when the player fell off the island, so falling is detected from
[EntityMoved](#155-entitymoved) instead.

### 51 SetPlayerState

Stub `FUN_00B25D10`, called from `FUN_00B24BB0` whenever the local character's state byte
(character state object `+0x28`) changes.

| Field | Bits | Encoding |
|---|---:|---|
| state | 4 | ranged max 10 |

The value is a movement state. Names from the client's table at `0x013F83B8`: 0 Idle,
1 TurnLeft, 2 TurnRight, 3 Walk, 4 Run, 5 Sprint, 6 Swim, 7 Dodge, 8 Climb, 9 FreeFly. When the
state is 7 (Dodge), the client also sends PlayerDodged. The server stores it in
[clientcharacterstatecomponent](Entity-Sync#clientcharacterstatecomponent) `characterstateid`.

### 52 SetPlayerMentalState

Stub `FUN_00B25950`.

| Field | Bits | Encoding |
|---|---:|---|
| state | 3 | ranged max 7 |

Mental states, from the client's table at `0x013F83E0`: 0 Normal, 1 Stun, 2 Dazed, 3 Sleep,
4 Resting, 5 Immobilised, 6 Vulnerable. Resting at a campfire (see [Devices and Interaction](Devices-and-Interaction))
sends 3 (Sleep), standing up sends 0 (Normal); tested in game. The server stores it in [clientcharacterstatecomponent](Entity-Sync#clientcharacterstatecomponent)
`charactermentalstateid`.

### 76 SetInputMovement

Stub `FUN_00B24140`. The owning client's movement input.

| Field | Bits | Encoding |
|---|---:|---|
| direction X, Y, Z | 3 × 8 | `v * 64 + 0x40`, ranged max 0x80 |
| speed | 7 | `v * 8`, ranged max 0x78 |

The client moves only after the server applies this input to the Player's
`clientcharacterphysicscomponent` (`inputmovementdirection`, `inputmovementspeed`) and syncs it
back.

### 155 EntityMoved

Stub `FUN_00B2A460`. The position the client arrived at. There is no entity id: the server takes
it as the sender's own character.

The client sends it from `ClientInputComponent` (`FUN_00B2A040`, called from the component
updates `FUN_00B29BF0` and `FUN_00B29E40`) for every Player entity whose input is active. Input is
turned on per entity in `FUN_00B29E40` case `0xB` when that entity's `ClientPlayerAspectsComponent`
has `IsLocal` set (parameter id `0x11`, flag byte `+0x81` bit `0x08`, checked through
`FUN_00B43D70`). So `islocal = true` must reach only the owner of that entity. If another client
gets it, that client takes over the entity: it stops applying the server's position for it and
sends its own EntityMoved for it, which the server cannot tell apart from the sender's own
movement.

| Field | Bits | Encoding |
|---|---:|---|
| X | 17 | `v * 64`, ranged max 0x10000 |
| Y | 15 | `v * 64 + 0x3FC0`, ranged max 0x7F80 |
| Z | 17 | `v * 64`, ranged max 0x10000 |
| yaw | 15 | `v * 32 + 0x3200`, ranged max 0x6400 |

### 160 SetLookAtDirection

Stub `FUN_0086D540`, field writer `FUN_00859000`.

| Field | Bits | Encoding |
|---|---:|---|
| pitch | 15 | radians, `v * 32 + 0x3200`, ranged max 0x6400 (`FUN_0086D370` multiplies by `DAT_012A8D34` = 32.0 and clamps to ±0x3200) |
| yaw | 15 | same; same convention as the body yaw of 155 EntityMoved (0 = +Z, atan2(x, z)), but in radians |

Checked against a log: the yaw runs over ±3.14 and equals the EntityMoved yaw in degrees ÷ 57.3.
The pitch was 0.15 to 0.37 with the camera looking at the ground; the emulator reads positive as
looking down, which places `!spawn` at the looked-at voxel (tested in game).

### 280 PlayerDodged

Stub `FUN_00B25580`.

| Field | Bits | Encoding |
|---|---:|---|
| direction | 4 | ranged max 8 |

Sent by `FUN_00B24BB0` (character state component, vtable slot `0x01331624`) when the movement state
becomes 7 Dodge. The value is the dodge direction stored at character state `+0x34`
(`FUN_00C09310`), the index of the dodge animation: 0 forward, 1 and 2 right, 3 to 5 back, 6
and 7 left. See [Dodging](Creature-AI#dodging) for the table and the server-to-client
counterpart 281.

### 295 PerformJump

Stub `FUN_00B23E30`. No payload.

Other clients see the jump only through RPC 296 EntityJumped (handler `FUN_007D1EC0`, reader `FUN_007F1E70`): one full-width u32, the entity. The handler plays the jump unless that entity's `ClientPlayerAspectsComponent` has `IsLocal` set. The emulator answers PerformJump with EntityJumped for the sender's Player, sent to everyone else in the world.

### 30 EnteredGameplay

Stub `FUN_0080F1B0`, no payload. Sent by `FUN_0080E730` on entering the Gameplay game state.

### 46 DebugRequestFinishTutorial

Stub `FUN_00854700`, no payload. Sent only from the client test state ("Entered TestState
World", `FUN_00854220`).

## Crafting

### 54 QueueRecipeOnEntity

Stub `FUN_009531C0`, called from `FUN_00951DD0`. See [Crafting](Crafting).

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player (owner of its `clientcraftingcomponent`) |
| recipe | 13 | recipe variant wire index, ranged by the table at `+0x1EFC` (`FUN_009542F0`) |
| colour scheme | 32 | full-width u32, index into the variant's `ColourSchemes` |
| count | 8 | how many times to craft; multiplies the input quantities (`FUN_00C3B840`) |
| input count | 3 | ranged max 6; at 6, a bit set when the count is not 6, then a u32 (`FUN_00954190`) |
| inputs | varies | one [item reference](Items#item-reference) each (`FUN_0085A490`), with materials and the item UUID |

The table at `+0x1EFC` has 6748 entries in a running client: the 6747 GeoData `RecipeVariants`
after a null entry 0, so the index is the variant's GeoData `Index` plus one.

### 55 CollectCraftedItemInSlot

Stub `FUN_00952D30`, called from `FUN_00951E90`. See [Crafting](Crafting).

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| slot | 4 | ranged max 12, index into `craftingslots` (`FUN_007B8290`) |
| flag | 1 | set by the automatic collect (`FUN_009521C0`) |
| flag | 1 | set by the automatic collect |

## Character creation

### 53 SetCharacterCustomisationData

Stub `FUN_00B21A10`, called from `FUN_00B217C0`.

- **When.** The character customiser sends it whenever its change flag (`+0x6C`) is set, then
  clears the flag. Each edit therefore sends the full appearance again.
- **Entity.** It is the customiser's player entity (`+0xC` → `+0x88`).

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| customisationdata | 231 | written by `FUN_00B22A00` |

`FUN_00B22A00` is the writer for the block that `FUN_00BFA830` reads; see
[Entity Sync](Entity-Sync#character-customisation-clientcharactercustomisationcomponent). Its
sub-writers are:

| Writer | Field | Count | Item range |
|---|---|---|---|
| `FUN_00B22420` | materials | escape 3 | table count at `+0x1DDC` |
| `FUN_00B22820` | attachments | escape 5 | `FUN_00B22950` per slot |
| `FUN_00B22620` | customisations | escape 9 | table count at `+0x1DD0` |

Gender (2 bits) and tribe (table count at `+0x201C`) come before these three fields. Backstory
(table count at `+0x19C8`) comes after them.

Emulator:

- The server keeps the last 231 bits on the connection.
- On [RPCSaveCharacterName](Authentication) it copies them into `customisationdata` and sets
  `ischaractercustomised`.
- The block is saved with the character.

### 260 EquipmentMaterialChanged

Stub `FUN_0089E390`, called from `FUN_0089D370`. The character creator sends it when the outfit
colour changes, once for every worn piece whose first material may be recoloured. For the pilot
suit these are torso, legs and arms.

| Field | Bits | Encoding |
|---|---:|---|
| slot | 4 | equipment slot, ranged max 8 |
| index | 8 | position in the item's material list, always 0 here |
| material | 1 + 32 | optional CRC of the material name (`FUN_00799710`) |

Example: `50 0D 10 70 32 C0` is arms, material 0, `Fabric_Blue` (`0xA20E0658`).

Emulator:

- The server changes the material of the worn item and syncs `equippeditemspecs`. The colour is
  saved with the item, and other players see it.
- It accepts the message only while `ischaractercustomised` is off, because the client sends it
  only from the creator (emulator choice).

## World

### 135 JoinDestinationSelectionWorld

Stub `FUN_007B85E0`. Sent after character creation; see [Worlds and Travel](Worlds-and-Travel)
for the travel requests and the emulator's answer.

| Field | Bits | Encoding |
|---|---:|---|
| triggeringEntityID | 32 | full-width u32 |

### 90 AllowFriendToEditHomeIsland

Stub `FUN_009F56F0`, called from `FUN_009F1130`. This is the profile tick box "Can this Hero dig
and build on your Islands?". One click does three things:

1. It flips relationship bit 5 (`playerCanBuildOnRequesterWorld`, profile entry `+0x3C4`).
2. It sends `POST /api/social-graph/character/buildpermission/update` (see
   [Social Graph](Social-Graph#build-permission)).
3. It sends this RPC to the game server.

| Field | Bits | Encoding |
|---|---:|---|
| friend | 1 + 128 | optional UUID (`FUN_007B0D70`): presence bit, then four full-width u32 words |
| allow | 1 | new tick box state |

The rest of the stub only builds a debug JSON log line.

Emulator:

- The web call stores the grant. This RPC applies it at once.
- When the friend stands on one of the sender's loaded islands, the server sets that player's
  `canEditMap`, `canCreateDevices` and `canDamageDevices` aspects. The value is `allow`, or the
  island's own build access when `allow` is 0. The aspects then sync to the friend's client.
- Voxel actions are checked against the stored grant anyway (`WorldStore.CanBuild`).

### 170 TouchedVoxelTrackingSyncUp

Stub `FUN_00B2D5C0`, entry writer `FUN_00B2DB60`.

| Field | Bits | Encoding |
|---|---:|---|
| count | 7 | escaped count, escape 100 |
| per entry: block id | 32 | full-width u32: lower 26 bits `x + z * sizeX + y * sizeX * sizeZ`, upper 6 bits the number of the map size |
| per entry: sides | 8 | one bit per touched side |

Each packet is the full list of blocks the player touches. The server uses it for touch damage,
see [Block Properties](Block-Properties#touchedvoxeltrackingsyncup).

## EntityLanded (40)

Stub `FUN_00B239F0`. Sent when the player lands.

| Field | Bits | Encoding |
|---|---:|---|
| fall start height | 12 | ranged max 0xEA0 (`FUN_00B238E0`), in 1/16 voxel |
| landing height | 12 | same |

Example: `27 2F F1` is 0x227 (34.4 voxels) then 0x1FF (31.9 voxels).

The server applies fall damage from `GlobalConstants.FallDamage`: SafeFallHeight 5 and
DamagePerVoxel 66. The damage is (start − landing − 5) × 66 when that is positive. A fall of
10.5 voxels does 363 damage. Landing on Honey or Hexapus halves it, see
[Block Properties](Block-Properties#soft-landing).

## Movement and input

### 92 InputStateChanged

Stub `FUN_00B251C0`.

| Field | Bits | Encoding |
|---|---:|---|
| input state | 3 | ranged max 5 |

Sent by `FUN_00B24BB0`, the character state component's state-change slot (vtable slot
`0x01331624`), right after [280 PlayerDodged](#280-playerdodged) and before
[51 SetPlayerState](#51-setplayerstate). Conditions:

- the entity is the local player (`+0x81` bit 3);
- a lookup on the JobRankComponent with key `0x5B` succeeds (`FUN_00BB57E0`, not traced).

The value comes from the InputComponent (`FUN_0070F200`): the object at `+0x74`, virtual `+8`.
The names of the six values have not been traced. The server does not handle this RPC.

### 99 MovementConsumesStamina

Stub `FUN_00B30AE0`.

| Field | Bits | Encoding |
|---|---:|---|
| consumes | 1 | |

Sent by `FUN_00B30A20`, a ClientStaminaComponent slot (vtable slot `0x013329F4`). It sends only
for the local player (`+0xB4` entity, `+0x81` bit 3) and only when the value differs from bit 0
of `+0x34`. It then stores the value (`FUN_00BF6D20`). The server does not handle this RPC.

## Social

### 98 MakeAFriendChallengeEvent

Stub `FUN_009F6A00`, no payload. Sent by `FUN_009EF940` (called from `FUN_009226B0`) when the
player starts following another player. The same call:

- sets bit 2 of the profile entry `+0x3C4`;
- posts a `Follow` UI event with the character UUID;
- sets bit `0x400` on the follow record.

The name suggests progress for a "make a friend" job challenge. The server does not handle this
RPC.

## PvP

### 257 PlayerHitByAnother

Send stub `FUN_00A3CC40`, called from `FUN_00A3C880` (callback table `0x0131BFE4`).

| Field | Bits | Encoding |
|---|---:|---|
| time | 64 | full-width u64, milliseconds |
| attacker | 32 | full-width u32, entity id |

It is sent only when the victim and the attacker are both players and the victim's state (virtual
`+0x44`) is neither 2 nor 3. The client has no handler for it. The layout is read from the stub; the
RPC was not seen in sword and bow fights between players in
[Team Deathmatch](PvP-and-Game-Queues#team-deathmatch-in-the-emulator). The server does not handle it.

### 96 PvPPlayerRequestJoinTeam

Stub `FUN_008FB0B0`.

| Field | Bits | Encoding |
|---|---:|---|
| team | 2 | ranged max 2 |

Sent from two places:

- the team selection screen (`FUN_00A127C0`), with the chosen value; for any value other than
  2 it also closes the screen;
- the pause menu (`UiPauseMenu_Update`), always with 2.

The answer is [95 PvPPlayerChangedTeam](Server-RPCs#95-pvpplayerchangedteam). In
[Team Deathmatch](PvP-and-Game-Queues#team-deathmatch-in-the-emulator) the server changes the team when the wanted
team is not larger than the other one.

94 HandInCQItems has neither a send stub nor a handler in 36731. 97 PvPWaitingInfo is server to client,
see [PvP and Game Queues](PvP-and-Game-Queues#rpcs-1).

## Session

### 300 PlayerKickConfirmed

Stub `FUN_007E5460`. No fields. It answers PlayerKicked (299, server to client, wire id `FF B2`):

| Field | Bits | Encoding |
|---|---:|---|
| reason | 2 | ranged max 2 |

Reader vtable `0x012C0DF8` (`FUN_007FA160`), handler `FUN_007D3530`. The handler takes the
message for the reason from the table at `0x012C120C`, opens a dialog and sends
PlayerKickConfirmed when the dialog is closed, or at once if the dialog cannot open. These two
RPCs remove a player from the session; the kick attack is unrelated
([legactions](Equipment-and-Hotbar#equipped-items)).


### 279 RepairItem

Stub `FUN_0091F8C0`, sent by the repair window (`FUN_0091F770`).

| Field | Bits | Encoding |
|---|---:|---|
| inventory owner | 32 | full-width u32, the player's own entity |
| slot | 8 | ranged max 0xF9, inventory slot of the item |

The price is not sent. See [Durability and Repair](Durability-and-Repair#price).

### 283 ShopPurchaseWithCurrency

Stub `FUN_00A05020`, two-byte id `FF A2`, sent by the shop window (`FUN_00A04030`).

| Field | Bits | Encoding |
|---|---:|---|
| shop owner | 32 | full-width u32, entity id of the vendor or the player |
| shop index | 1 | ranged max 1 |
| item index | 11 | ranged max 0x7FF |
| alternate | 1 | bit, 1 pays the AlternateCostList |
| quantity | 32 | full-width u32 |

See [NPC Trading](NPC-Trading#buying).

### 284 ShopPurchaseWithInventoryItem

Stub `FUN_008A10E0`, two-byte id `FF A3`, sent only by the Keystone Crafting window
(`FUN_0089F770`, `FUN_008A08D0`).

| Field | Bits | Encoding |
|---|---:|---|
| shop owner | 32 | full-width u32, the player's own entity |
| shop index | 1 | ranged max 1, always 1 |
| item index | 11 | ranged max 0x7FF |
| inventory owner | 32 | full-width u32, entity that holds the paying stack |
| slot | 8 | ranged max 0xF9, inventory slot of the paying stack |
| quantity | 32 | full-width u32, number of purchases, not of paid items |

See [NPC Trading](NPC-Trading#keystone-crafting).

### 285 NPCShopSell

Stub `FUN_00921580`, sent by the City Treasurer window (`FUN_009211E0`).

| Field | Bits | Encoding |
|---|---:|---|
| vendor | 32 | full-width u32, entity id |
| item | varies | [item reference](Items#item-reference) (`FUN_0085A490`) |
| quantity | 32 | full-width u32 |
| condition | 8 | u8, durability in percent, 100 without durability |
| slot | 8 | u8, inventory slot |

The price is not sent. See [NPC Trading](NPC-Trading#selling).

## Requests the server can ignore

| RPC | Payload | Sent when |
|---|---|---|
| 138 DisableTeleportingAnim | bit | `FUN_0086BF90`, a virtual method; not seen |
| 157 UnlockPosition | nothing | in the handler of PlayerSpawned (`FUN_007E5770`), so after every arrival. The emulator accepts it and does nothing |
| 161 SetDefaultFacePose | ranged 10, the [pose](Entity-Sync#face-pose-clientfaceanimationcomponent) | the local component's default pose changes (`FUN_00853340`); not seen |
| 173 QuestContinueChoice | u32 challenge name CRC, choice ranged 4 | see below |
| 258 BuildingGridActivated | nothing | `FUN_00797D30`, from the UI update `FUN_0078F030`; sent when the player opens the building grid with the goggles, see [Perks](Perks#perks-of-an-item); the emulator counts it for the quest |
| 288 DeleteNotification | u32 id | the player removes an entry of `notificationlist` (`FUN_009C52B0`); the emulator sends none |
| 297 PlayerAcceptedFriendInvite | optional UUID | an NPC becomes a friend: `FUN_009E0830` adds it to the client's SystemCharacterFriendList first |
| 303 AddPerk | u32 entity, perk data | the client's own perk component adds a perk (`FUN_00B2BB60`); not seen |
| 304 RemovePerk | u32 entity, u32 perk CRC | the same for a removal (`FUN_00B2BC00`); not seen |

**173 QuestContinueChoice.** The screen 0x56 shows two answers (keys: 0 none, 1 first, 2 second, 3 a third event). Only one challenge has
such a screen (`Chain.SplashScreen`): `OldCity_SpeakTo_GladiatorLeader_Dilemma`, "Who do you want to save?". Each answer may have
Actions, Mails and ChoiceCancelsChain; in this challenge all are empty. The client itself starts the conversation in
`NarrativeListTransition`. So the emulator accepts the request and does nothing.

## Projectiles

### 286 ProjectileImpacted

Send stub `FUN_00B2F4A0`, two-byte id `FF A5`. The client that launched a projectile tests its flight
itself and reports the first hit. The server sends the same RPC with the same layout for projectiles it
simulates (handler `FUN_007D25B0`).

| Field | Bits | Encoding |
|---|---:|---|
| projectile | 32 | full-width u32, entity id |
| position | 49 | X 17, Y 15, Z 17 bits, 1/64 units, Y stored + 0x3FC0 |

- The projectile component decides whether it belongs to the local player in `FUN_00B2E4A0` (vtable
  `+0x44`). Only then does a hit of its own ray (`FUN_00CF0E30`) lead to the impact
  (`FUN_00B2E4C0`, vtable `+0x48`, second argument 0), which sends the RPC.
- `FUN_00CF0A80` then runs the projectile's `OnImpactActions`. An explosion gives, in this order:
  286, [75 AoETriggered](Server-RPCs#75-aoetriggered) and the [RunActionList](#29-runactionlist) calls,
  whose entity is the projectile.
- An impact received from the server (second argument 1) sends nothing back.

What the server does with it: [Player projectiles](Creature-AI#player-projectiles).
Emulator: `Packets/ProjectileImpacted.cs`.
