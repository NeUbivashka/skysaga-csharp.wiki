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
clock.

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

Reader `FUN_007F9D80`: a string (player name), then a team ranged max 9. Handler `FUN_007D4EF0`
needs net `+0x1C` bits 5 and 6 and posts a message with the player name and the team's name.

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
is not added again.
