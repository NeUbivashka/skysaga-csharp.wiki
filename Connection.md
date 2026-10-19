# Connection

RPCs 0 to 4 open and close a game session. Handlers are registered in
`ClientNet_RegisterRpcHandlers`: each `FUN_007Dxxxx(handler, 0, net)` call pairs a reader object
with a handler.

| Ordinal | Wire id | RPC | Direction |
|---:|---|---|---|
| 0 | `86` | QuitGame | both |
| 1 | `87` | SentErrorToClient | server to client |
| 2 | `88` | ShutdownMessage | server to client |
| 3 | `89` | ClientConnected | client to server |
| 4 | `8A` | ClientReadyToSync | client to server |

## QuitGame (0)

No payload in either direction.

Client to server (stub `RPC_QuitGame_Send`, `FUN_00717B40`), sent from two places:

- `UiPauseMenu_OnQuitConfirmed`, when the player confirms Quit in the pause menu.
- The app tick (`FUN_00714F90`) when the flag at `DAT_01440E98 + 0x70` is set, just before it
  frees the net client, unless a fatal network error has already occurred (app `+0x1045`).

Server to client: reader `FUN_007FBCF0` (vtable `0x012C0254`), handler `RPC_QuitGame_Handler`
(`FUN_007D26E0`), which only sets the byte at net `+0xE8` to 1.

## SentErrorToClient (1)

Reader `FUN_007FDB00` (vtable `0x012C025C`), handler `RPC_SentErrorToClient_Handler`
(`FUN_007D26F0`) calling `ClientNet_OnServerError` (`FUN_007D0930`).

| Field | Bits | Encoding |
|---|---:|---|
| request | 32 | full-width u32, index into the request name table at `0x0140AD28` |
| code | 32 | full-width u32 |
| text 1 | | string |
| text 2 | | string |

The request table starts AppLogin (0), UserLogin, CreateCharacter, DownloadCharacters,
HomeworldRequest, DownloadFriendsList, Server_ReserveInstance, Server_SaveCharacter, None,
Server_DownloadCharacter (9), Server_GetWorldKey, ConnectToInstance (11), Server_Error (12),
Guild (13).

`ClientNet_OnServerError` closes the connection (`FUN_00C0C690`, "Closing Connection GUID") when
request is 9 or code is 10038, 10039, 17018, 17019 or 17020. It then posts an error event (vtable
`0x012C10E0`, type `0x0144B439`) holding the request, the code and both strings.

The event is handled by `FUN_009368A0`. It logs `ERROR_DIALOG` with the request name and opens a
dialog whose message key is `WEBSERVICE_HTTP_ERROR_MESSAGE_<code>`. The dialog kind:

| Condition | Kind |
|---|---|
| code 10038, 10039 or 17017 to 17020 | fatal: `FUN_007158A0` sets FatalNetworkErrorOccurred |
| request 0, 1, 3, 4, 9 or 12 | fatal |
| request 2 and code not 11054 or 11055 | fatal |
| request 11 and code 17022 | fatal |
| request 11, other codes | dialog with a callback (`FUN_00936C40`) |
| anything else | plain message dialog (`FUN_008DD530`) |

## ShutdownMessage (2)

Reader `FUN_00800360` (vtable `0x012C02A8`), handler `RPC_ShutdownMessage_Handler`
(`FUN_007D29A0`).

| Field | Bits | Encoding |
|---|---:|---|
| value 1 | 32 | full-width u32 |
| value 2 | 32 | full-width u32 |

The handler passes both values to every listener in the list at net `+0xC0` (`FUN_007CECD0`). The
listeners and the meaning of the two values are not traced yet.

## ClientConnected (3)

Stub `FUN_00946D60`, called by `FUN_00946A90` when RakNet accepts the connection ("Connection
Accepted").

| Field | Bits | Encoding |
|---|---:|---|
| ticket | | string, copied from connection `+0x120` |
| flag | 1 | bit 2 of connection `+0x118` |
| autotest | 8 | byte, `FUN_004377F0`: the autotest mode, 5 when `DAT_0144A5B0` is set |
| host | | string at `0x01487A70` |
| UUID | 1+128 | optional; presence bit, then four u32 (`FUN_007B0D70`) |

## ClientReadyToSync (4)

Stub `FUN_0080DC50`, sent by `FUN_0080D7D0` on entering the InitialSync game state ("Entered
GameState InitialSync"), after the Loading screen is shown.

| Field | Bits | Encoding |
|---|---:|---|
| text | | string at app `+0x1048` |

In our sessions the packet is `8A 00`: the string is empty.
