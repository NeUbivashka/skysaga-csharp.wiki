# SkySaga Server Emulator

Server emulator for the **SkySaga Alpha v10 client, build 36731**, written in C# (.NET 10).

This wiki documents the network protocol and the client behaviour the server relies on, as
recovered from the client binary. The repository code carries no explanatory comments. The
reasoning, the wire formats and the client addresses are documented here.

Pages on this wiki cover only what has been confirmed, either against the client's own reader
code or against a running client. Anything still being worked out stays out of the wiki until
it is settled.

## Status

| Area | State |
|---|---|
| Login, character select, world join | Working |
| Character creator, appearance sync | Working |
| HUD, feature unlocks, sigils | Working |
| Inventory with real items | Working, items carry their materials |
| Hotbar, equipping items into the hands | Working |
| Client settings (camera, UI options, hotbar) saved per player | Working |
| Movement, look direction, jump, dodge | Received by the server |
| Digging and block placement, both hands | Working with the client's mining rules; broken blocks go straight into the inventory |
| NPCs and creatures | Shown with their armour, weapons, faces and mouths; no AI or combat yet |
| Test zoo map | Every voxel type and a set of 12 creatures and NPCs on one island |
| World edits saved to disk | Working |
| Falling off the island | Respawn at the airship landing pad |
| Health, fall damage, regeneration, death, respawn | Working |
| Chat, server chat commands | Working |
| Sword and dagger attacks | Working; creatures take damage and die |
| Placeable items (torch, campfire, anvil) | Not working |
| Vault, global shop, profile screens (V, B, C) | Open; the global shop is empty |
| Airship textures | Working |
| Sword textures | Wrong materials |

## Pages

**Protocol**

- [Packet Format](Packet-Format): packet id byte, bit stream primitives, how to compute sizes
- [RPC Ordinals](RPC-Ordinals): all 341 RPC names with their wire ids
- [Client RPCs](Client-RPCs): payloads the client sends, field by field, with sizes
- [Entity Sync](Entity-Sync): EntityAdd and EntitySync, dirty mask, parameter encodings,
  character customisation, creatures

**Gameplay data**

- [Items](Items): item table, item reference, inventory item slot
- [Equipment and Hotbar](Equipment-and-Hotbar): equipped items, hotbar, client settings
- [Feature Unlocks and HUD](Feature-Unlocks-and-HUD): unlocked feature set, HUD visibility rules
- [World Edits](World-Edits): changing voxels, digging rules, placement
- [Test Maps](Test-Maps): loading a map by name, the test zoo
- [Health and Death](Health-and-Death): health sync, fall damage, regeneration, respawn
- [Chat](Chat): IRC login, chat permissions, server chat commands

## Conventions

- Addresses (`FUN_00XXXXXX`, `0x01XXXXXX`) are in `SkySagaU.exe` build 36731. The binary has no
  ASLR, so they match a running client.
- **ranged max M** means the value is written in `32 - clz32(M)` bits, the number of bits
  needed to hold `M`. Examples: max 5 is 3 bits, max 9 is 4 bits, max 0xF9 is 8 bits.
- **full-width u32** means 32 bits in network (big-endian) byte order.
- Sizes are given in **bits**, because fields are not byte-aligned. A packet's size in bytes is
  the id bytes plus the payload bits rounded up to whole bytes.
- Item indices on the wire are the GeoData `Resources` index plus one. Index 0 means "none".
- Code comments were moved out of the repository. The last commit that still has them is
  `6bcba85`.
