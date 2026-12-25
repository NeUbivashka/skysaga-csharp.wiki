# Server RPCs

Server-to-client RPCs that have no topic page yet. Readers come from the reader objects registered
in `ClientNet_RegisterRpcHandlers`.

## World lists

The server does not send these; they feed the destination selection screens.

### 24 SetReportUrl

Reader `FUN_007FF5E0`: one string. Handler `FUN_007D4670` drops the old reporter object
(net `+0x1BC`) and creates a new one with the URL when the string is not empty.

### 25 SetEndGameList

Reader `FUN_007FE9F0`: a list (`FUN_007E7220`, count ranged max 4 with escape), then a full-width
u32 that the handler stores at net `+0x110`. Each entry (`FUN_007E9190`): a string, two optional
CRCs (presence bit and u32), a value ranged max 3, two full-width u32.

### 26 SetMapRotationList

Reader `FUN_007FF210`: a list of map specs (`FUN_007E7480`, count ranged max 0x20 with escape,
entries read by `FUN_007E9810`, the MapDefinition spec reader), then a full-width u32. Handler
`FUN_007D4250` turns the u32 into an absolute time: (value − `FUN_00B403A0`) × 1000 plus the
clock. The list is replaced only when that time changes. These specs are the Select Adventure
cards; see [Worlds and Travel](Worlds-and-Travel#adventure-cards-setmaprotationlist-26).

### 27 SetUGCIslandListForFTUE

Reader `FUN_007FFC80`: a list of optional UUIDs (`FUN_007E5E40`, count ranged max 0x400 with
escape). Handler `FUN_007D4310` only takes it while its own list is empty.

### 28 SetSystemCharacterMap

Reader `FUN_007FF910`, list reader `FUN_007D8390`: a list of strings (`FUN_007E7680`, count ranged
max 8 with escape), then two strings per entry.

## Players

### 41 PlayerJoined and 42 PlayerLeft

Readers `FUN_007F9A50` and `FUN_007FA4F0`: one string each. Both handlers (`FUN_007D4ED0`,
`FUN_007D4EE0`) are a bare `ret 8` in 36731, so the server does not send them.

### 43 PlayerJoinedPvP

Reader `FUN_007F9D80`: a string (player name), then the kind of game ranged max 9. Handler `FUN_007D4EF0`
needs net `+0x1C` bits 5 and 6 and posts "{player} joined a {game} game" to the chat.

| Kind | Game |
|---:|---|
| 0 | PvP |
| 1 | Team Deathmatch |
| 2 | Capture the Flag |
| 3 | Build Off |
| 4 | Sole Survivor |
| 5 | Shattered Frontier |
| 6 | Strike |
| 7 | Fortress |
| 8 | Lair |

## Actions and effects

### 49 StopCharge

Reader `FUN_00800780`, handler `FUN_007D2500`.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32 |

The handler needs net `+0x1C` bits 5 and 6, takes the entity's ActionComponent and calls
`FUN_00C73A10` for each of its actions.

### 50 EventEffect

Reader `FUN_007F3280`, handler `FUN_007D1970`.

| Field | Bits | Encoding |
|---|---:|---|
| effect | 8 | ranged max 0xD0 |
| entity | 32 | full-width u32 |
| source entity | 32 | full-width u32 |
| item | 11 | item table index (`FUN_007D8110`), used with the entity |
| source item | 11 | item table index, used with the source entity |
| position | 49 | X 17, Y 15, Z 17 bits (`FUN_007D66A0`) |
| direction | 24 | three values, each ranged max 0x80 storing value × 64 + 0x40 (`FUN_007D6590`) |
| magnitude | 15 | ranged max 0x7FFF (`FUN_007D76B0`) |

The handler needs net `+0x1C` bits 5 and 6 and plays the effect through `FUN_007540C0`
(position, direction, magnitude). Effects 0x1D, 0x29, 0x31, 0x40, 0x60 and 0x7D take their own
paths in the handler; 0x2C to 0x2E are ignored.

### 44 AlterActivePhaseByFactor

Reader `FUN_007EB3E0`, handler `FUN_007D49A0`.

| Field | Bits | Encoding |
|---|---:|---|
| factor | 6 | ranged max 0x20 (`FUN_00CC1740`), applied as value × 0.03125 |
| entity | 32 | full-width u32 |

The handler needs net `+0x1C` bits 5 and 6, takes the entity's ActionComponent and, for each of
its current actions, multiplies phase 2 (`+0x28`, the active phase) by the factor
(`FUN_00B46A10` / `FUN_00B469D0`).

## Crafting

### 56 CraftingFailed

Reader `FUN_007EF4C0`, handler `FUN_007D2FF0`: one full-width u32 entity, the player. The handler
calls `FUN_00951F70` on the player's ClientCraftingComponent, which ends the wait started by
[QueueRecipeOnEntity](Client-RPCs#54-queuerecipeonentity). See [Crafting](Crafting).

### 57 DismantleFailed

Reader `FUN_007F0020`, handler `FUN_007D3050`: a full-width u32 entity, then an
[item reference](Items#item-reference) (`FUN_007E9440`). The handler passes the item to
`FUN_00955940` for the entity's ClientCraftingDropSlotsComponent.

### 58 NewResourceEncountered

Reader `FUN_007F8710`, handler `FUN_007D30B0`: one [item reference](Items#item-reference). The
handler queues a notification for the item through `FUN_0078B5D0`; an item already in the queue
is not added again, and neither is a resource flagged hidden (`+0x10C`).

**Nothing is shown in 36731.** The queue (`+0xB88`, 0x48 bytes per item) has accessors for the
newest item (`FUN_0078B750`, `FUN_0078B790`), a lookup (`FUN_0078B830`) and removal
(`FUN_0078B8C0`), but no call, jump or pointer to any of them exists in the code or data. Test:
seven new resources given to a player produced only the usual item icon above the inventory
button, which also appears for known resources. The game mode setting
`AddItemOfInterestWhenNewResourceFound` in `UISettings` belongs to the same feature.

When it is sent, and the stored list behind it: [clientknowledgecomponent](Entity-Sync#clientknowledgecomponent).

## Clock

### 72 TimeSync

Reader `FUN_008012D0` (vtable `0x012C0630`), handler `FUN_007D2B00` → `FUN_00B40040`.

| Field | Bits | Encoding |
|---|---:|---|
| game time | 64 | u64 milliseconds since 1970, network byte order |
| time scale | 4 | ranged max 0xF (`FUN_007D7860`) |
| real time | 64 | u64 milliseconds since 1970, network byte order |

**What the handler stores.**

- Game time goes to `DAT_01487828`, read by `FUN_00B40330`.
- The scale goes to `DAT_01404118`.
- Real time goes to `DAT_01487830`, read by `FUN_00B40350`.
- It also records the local clock at `DAT_01487838`.

**How the clock advances.** Every frame `FUN_00B40270` adds the elapsed local milliseconds to the
real time, and the elapsed time × scale to the game time. `0x05265C00` is 86 400 000 (one day in
ms). `FUN_00B401D0` sets the scale to 1440 / day length in minutes.

**Defaults.** Without TimeSync both clocks start from the client's own UTC clock (static
initialisers `FUN_0042B080` and `FUN_0042B000`). The scale is 1 and the day length is 1440
(`DAT_01404114`).

**Readers of game time.**

- The HUD clock `FUN_008E52F0`. It shows game time when its mode is 1 and the local clock when
  its mode is 0.
- The timestamp checks `FUN_00D21E60` and `FUN_00D21EF0`. They compare a stored time at `+0x90`
  with the game time.

Emulator: the server sends TimeSync after ServerInfo, with both times set to its own UTC clock
and the scale set to 1. Client timers then use the server's clock instead of the player's.

## Entity events

### 74 EntityEvent

Reader `FUN_007F1A00` (vtable `0x012C069C`), handler `FUN_007D13D0`.

| Field | Bits | Encoding |
|---|---:|---|
| event | 8 | ranged max 0xD0 |
| entity | 32 | full-width u32 |
| instigator | 1 (+32) | optional entity (`FUN_007E7D10`): presence bit, then a full-width u32 |

**Handler.**

- It runs only while net `+0x1C` has bits 0x20 and 0x40 set, that is once the world is in sync.
- It finds the entity and the instigator (none when absent).
- It calls `Entity_FireEvent` (`FUN_00B428E0`) on the entity. That passes the event to every
  component (vtable `+0x24`) and then to the entity's listeners.

**Event table.** The event is an index into a table of 208 name CRCs at `0x013840F8`, in the
same CRC as item names (lower-case, polynomial 0x04C11DB7). Data files name events: for
example `ActionsOnEventList.ActionEvents[].Event` in GeoData, parsed by `FUN_00D6B860`. Those
names are turned into the index by matching the CRC; 0xD0 means "no event".

These indices were identified by hashing every string of all client builds, GeoData and
Entities. The other 189 CRCs match no known string.

| Index | Event | Index | Event |
|---:|---|---:|---|
| 0x03 | Attack | 0x5F | PlaceVoxel |
| 0x04 | Jump | 0x61 | FeatureUnlocked |
| 0x05 | Hit | 0x62 | JobRankChanged |
| 0x07 | Dead | 0x73 | EntityEnteredProximity |
| 0x23 | Spawn | 0x7B | Landed |
| 0x25 | Teleport | 0x87 | ActiveJobChallengesChanged |
| 0x31 | Block | 0x94 | EntityTagsChanged |
| 0x42 | JobChallengeComplete | 0xAF | EntityLeftProximity |
| 0x50 | PVPFlagCaptured | 0xBF | LogicStateAnyInputsOn |
| 0x5E | Dig | | |

[CraftedItem (84)](Crafting#84-crafteditem) fires event 0x84 directly, without this RPC.

**Events the client fires itself.** About 70 events are fired locally by the client: the
constant arguments of the 110 `Entity_FireEvent` call sites. They include Jump, Dead, Spawn,
Block and Landed. The client never fires Attack (0x03), Hit (0x05), Teleport (0x25), Dig
(0x5E) or PlaceVoxel (0x5F) itself.

**Crash.** Sending event 0x0B on a creature (instigator: the player) crashed the 36731
client.

The emulator does not send EntityEvent. Its `EntityEvent` packet class writes this layout.

### 75 AoETriggered

Both directions use the same layout. The server-to-client reader is `FUN_007EBBD0` (vtable
`0x012C06C0`, handler `FUN_007D2710`). The client-to-server send stub is `FUN_00A51520`.

| Field | Bits | Encoding |
|---|---:|---|
| effect | 1 (+32) | optional CRC (`FUN_007EA4B0`): presence bit, then a full-width u32 |
| size | 6 | ranged max 0x38 (`FUN_007D6410`), units of 1/8 |
| position x | 17 | ranged max 0x10000, units of 1/64 |
| position y | 15 | ranged max 0x7F80, units of 1/64, stored + 0x3FC0 |
| position z | 17 | ranged max 0x10000, units of 1/64 |
| direction x, y, z | 8 each | ranged max 0x80, stored + 0x40, units of 1/64 (a unit vector) |
| radius | 5 | ranged max 0x18 (`FUN_007D6390`), units of 1/8 |

The position reader is `FUN_007D66A0` and the direction reader is `FUN_007D6590`.

**Handler.**

- It turns the direction into a rotation (`FUN_0062E2F0`).
- When the CRC is present, it looks it up in the CRC map at `[0x01487BCC] + 0x3AC`
  (`FUN_00C831D0`).
- It then spawns that effect (`FUN_007C8930` → `FUN_00951020`) with:
  - size × 0.125,
  - position × 1/64,
  - the rotation,
  - radius × 0.125.
- The key is the CRC of a name in GeoData `AreaOfEffects`: `360Explosion_Huge` is 0x76F04EAD, `360Explosion_Medium` 0xB51CB040.

**Sender.** `FUN_00A50BF0` is the second entry of the callback table at `0x0131DB7C`, which
`FUN_00A50BC0` installs. It sends only when its last argument is set. It clamps the values to
the ranges above: size and radius × 8, position and direction × 64.

**When the client sends it.** Once for every explosion of a projectile the player launched, right after
[286 ProjectileImpacted](Client-RPCs#286-projectileimpacted). Captured with bombs: size 1, radius 0,
position = the impact point, direction = the flight direction, effect `0x76F04EAD` for
`Weapon_Explorer_Generic_Bomb_4` and `0xB51CB040` for `Weapon_Explorer_Generic_Bomb_1`. Example:

```
D1 BB 78 27 56 90 7C 0C 80 82 90 2C 3D 2D 04 00
```

The thrower's client draws its own explosion. The emulator passes the packet unchanged to every other
player in the world, and their clients draw the explosion from it. Tested with two clients.

Emulator: `Packets/AoETriggered.cs`.


## Messages

### 82 SendBroadcastMessage

Wire id `D8`. Reader `FUN_007FD7A0` (vtable `0x012C0804`, registered by `FUN_007DD010`), handler
`FUN_007D29D0`.

| Field | Bits | Encoding |
|---|---:|---|
| message | 1, 10 + 8n or 18 + 8n | string (`FUN_007EA530`, see [Packet Format](Packet-Format#primitives)) |

The handler has no state check. It copies the string into a UI message (vtable `0x012C10CC`,
type `0x0144B438`, type test `FUN_007E5AD0`) and posts it to the message bus `DAT_01449DBC`
(virtual `+8`).

The only receiver of that type is registered by `FUN_00936790`. That object is created in
`FUN_00781DA0`. Its callback for `0x0144B438` is `0x00936C20`, a bare `ret`. Its other receiver,
type `0x0144B439` → `FUN_009368A0`, handles login error codes. So in 36731 a broadcast message
arrives and is dropped: nothing is shown.

The client never sends this RPC. The server has a `SendBroadcastMessage` packet class (one
string) and does not send it. For a server-wide notice use [chat](Chat) instead.

## PvP

### 95 PvPPlayerChangedTeam

Wire id `E5`. Reader `FUN_007FB870` (vtable `0x012C0910`, registered by `FUN_007DC830`), handler
`FUN_007D4AE0`.

| Field | Bits | Encoding |
|---|---:|---|
| player | string | string (`FUN_007EA530`) |
| team | 2 | ranged max 2 |
| team | 2 | ranged max 2 |

The handler needs net `+0x1C` bits 5 and 6. It builds a message with the string and the two
values and passes it on (`FUN_007DE990`). Which value is the old team and which the new one has
not been traced. Only PvP game modes use it. The server sends it as old team, new team when a team changes in
[Team Deathmatch](PvP-and-Game-Queues#team-deathmatch-in-the-emulator); the text was not checked in the game. The client's request
is [96 PvPPlayerRequestJoinTeam](Client-RPCs#96-pvpplayerrequestjointeam). 97 PvPWaitingInfo is
on [PvP and Game Queues](PvP-and-Game-Queues#rpcs-1).

## Races

### 100 EndRace

Wire id `EA`. Reader `FUN_007F0880` (vtable `0x012C0938`, registered by `FUN_007DA290`), handler
`FUN_007D34A0`.

| Field | Bits | Encoding |
|---|---:|---|
| character | 1 + 128 | optional UUID (`FUN_007EA3B0`) |
| value | 32 | full-width u32 |

The handler needs net `+0x1C` bits 5 and 6. It compares the UUID with the local character's
(`FUN_00715140`) and returns if they differ. Otherwise it takes the race object at `+0x2C` of the
game state service (`FUN_00BE05D0`) and, if there is one, stops its timer (`FUN_00959630`):

- it clears the running flag at `+0x74`;
- it stores the current time in milliseconds at `+0x80`;
- it calls `FUN_009598D0`.

The handler does not use the u32. The server sends the time in milliseconds when a player finishes a
race, see [Leaderboards and Races](Leaderboards-and-Races).
