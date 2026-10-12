# SkySaga Server Emulator

Server emulator for the **SkySaga Alpha v10 client, build 36731**, written in C# (.NET 10).
This wiki documents the reverse-engineered network protocol and client behaviour that the
server relies on. The code in the repository carries no explanatory comments: the reasoning,
wire formats and client addresses live here.

## Status

| Area | State |
|---|---|
| Login, character select, world join | Working |
| Character creator and appearance sync | Working |
| HUD, feature unlocks, sigils | Working |
| Inventory, hotbar, equipping items | Working |
| Client settings (camera, UI, hotbar) persistence | Working |
| Movement, look direction, jump, dodge | Received and stored |
| Voxel damage and block removal (digging) | In progress |
| Block placement persistence | Not started |
| Health, energy, death and respawn | Not started |
| Weapons, placeable items (torch, campfire, anvil) | Not started |

## Protocol

- [Bit stream primitives](Bit-Stream) — ranged integers, escaped counts, full-width u32, UUIDs
- [Entity sync](Entity-Sync) — component masks, sync order, parameter formats
- [Client to server RPCs](Client-RPCs) — decoded payloads with sizes in bits
- [Item slots and item references](Items) — item table, ItemSlot, InventoryItemRef
- [Equipment and hotbar](Equipment-and-Hotbar) — equippeditemspecs, settings component

## Client

- [Feature unlocks and HUD visibility](Feature-Unlocks)
- [Character creation](Character-Creation)
- [Loading screen and intro video](Loading-Screen)

## Conventions

- Bit widths are given as `ranged N` (the value is written in the minimum number of bits to hold
  `0..N`) or as a fixed count.
- `FUN_XXXXXXXX` addresses refer to `SkySaga.exe` build 36731 at its default image base.
- Item indices on the wire are the GeoData `Resources` index plus one.
- Only sections marked **Verified** have been confirmed against a running client.