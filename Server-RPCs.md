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
