# SkySaga Server Emulator

A server emulator for **SkySaga: Infinite Isles**, written in C# (.NET 10). It targets the
**Alpha 10 client, build 36731**. All current work is on `Servers/Alpha10`; the Beta 1 (38328)
server in `Servers/Beta1` is no longer maintained.

- Code: [NeUbivashka/skysaga-csharp](https://github.com/NeUbivashka/skysaga-csharp). The Alpha 10
  server is in `Servers/Alpha10`.
- This wiki: the network protocol and the client behaviour the server depends on, recovered
  from the client binary.

The wiki records only what has been confirmed, either in the client's own code or with a
running client. The repository code has no explanatory comments; the reasoning, wire formats
and client addresses are kept here.

## What works

| Area | State |
|---|---|
| Login, character creation, world join | Working: accounts with passwords, an account site, each client plays its own character |
| Movement, digging, block placement, world edits saved | Working, with the client's mining rules |
| Inventory, hotbar, equipment, chests | Working: stacking, drop, destroy, sort, arrange, compact |
| Health, fall damage, regeneration, death, respawn | Working |
| Combat | Player attacks with damage numbers and knockback, charge bar and power attacks; creatures die and drop loot |
| Creature AI | Data-driven from GeoData: sight, hearing, sleep, alert and lost emotes, chase, melee and thrown projectiles, back-off, flight when wounded, wandering and leash to home. Player knockback from creature hits, squads and homing projectiles are missing |
| Resource pickups | Dug voxels and creature loot drop as pickups |
| Placeable devices | Campfire, chests and the other `Create_*` items: placed, used, picked up, destroyed |
| Jobs and quests | Job ranks and XP; job challenges taken from vendors, tracked, handed in, discarded and rewarded; daily refresh |
| Global shop, vault, profile | Working; the shop sells items for wallet currencies |
| Settings | Camera, UI, hotbar and minimap settings saved per player |
| Emotes | Available list, key bindings and playback saved per player |
| Chat | IRC chat with server commands |
| Time of day | Runs on a 30-minute cycle |
| Torch placement | Not working |
| Island owner name, Player Content → Mine | Not working: the client rejects the world record |

## Pages

**Protocol**

- [Packet Format](Packet-Format): packet ids and bit stream primitives
- [Connection](Connection): session start and end, map sync (RPCs 0–13)
- [Authentication](Authentication): launcher login, session tokens, accounts (RPCs 85–86)
- [Worlds and Travel](Worlds-and-Travel): world changes (RPCs 35, 133–137, 140), worlds per process, islands, hub
- [RPC Ordinals](RPC-Ordinals): every RPC with its wire id, linked to its payload
- [Client RPCs](Client-RPCs): what the client sends, field by field
- [Server RPCs](Server-RPCs): server messages that have no topic page
- [Entity Sync](Entity-Sync): EntityAdd and EntitySync, parameter encodings

**Gameplay**

- [Items](Items): item table, item reference, inventory slots
- [Equipment and Hotbar](Equipment-and-Hotbar): equipped items, hotbar, client settings
- [Feature Unlocks and HUD](Feature-Unlocks-and-HUD): unlocked features, HUD rules
- [World Edits](World-Edits): voxel changes, digging rules, placement
- [Resource Pickups](Resource-Pickups): dropped items and how they reach the inventory
- [Devices and Interaction](Devices-and-Interaction): placeable devices, chests, stack rules
- [Crafting](Crafting): recipe book, crafting queue, collecting, crafting XP
- [Jobs and XP](Jobs-and-XP): job ranks, XP, job challenges
- [Mail](Mail): mailbox, letters, attachments, reward letters (RPCs 103, 104, 143–149)
- [Health and Death](Health-and-Death): health, damage, heals, combat results, respawn
- [Creature AI](Creature-AI): creature AI data and the RPCs for creature actions
- [Perks](Perks): perk data, clientperkcomponent, immobilise and bleed
- [Chat](Chat): IRC login, permissions, chat commands
- [Test Maps](Test-Maps): loading a map, the test zoo

## Conventions

- Addresses (`FUN_00XXXXXX`, `0x01XXXXXX`) are in `SkySagaU.exe` build 36731. The binary has no
  ASLR, so they match a running client.
- **ranged max M**: the value takes `32 - clz32(M)` bits, enough to hold `M`. Max 5 is 3 bits,
  max 9 is 4 bits, max 0xF9 is 8 bits.
- **full-width u32**: 32 bits in network (big-endian) byte order.
- Sizes are in **bits**, because fields are not byte-aligned. A packet's size in bytes is the id
  bytes plus the payload bits rounded up.
- Item indices on the wire are the GeoData `Resources` index plus one; 0 means none.
- The last commit with the old code comments is `6bcba85`.
