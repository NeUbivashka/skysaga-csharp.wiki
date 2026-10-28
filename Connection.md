# Connection

RPCs 0 to 13 open and close a game session and carry the initial map sync. Handlers are registered in
`ClientNet_RegisterRpcHandlers`: each `FUN_007Dxxxx(handler, 0, net)` call pairs a reader object
with a handler.

| Ordinal | Wire id | RPC | Direction |
|---:|---|---|---|
| 0 | `86` | QuitGame | both |
| 1 | `87` | SentErrorToClient | server to client |
| 2 | `88` | ShutdownMessage | server to client |
| 3 | `89` | ClientConnected | client to server |
| 4 | `8A` | ClientReadyToSync | client to server |
| 5 | `8B` | ClientReadyToPlay | client to server |
| 6 | `8C` | ClientInitialSyncFinished | client to server |
| 7 | `8D` | ClientEntitiesSyncFinished | server to client |
| 8 | `8E` | MapDefinition | server to client |
| 9 | `8F` | FrameTimeSyncCheck | unused in 36731 |
| 10 | `90` | ResourceCheck | client to server |
| 11 | `91` | SetConnectionTimeout | server to client |
| 12 | `92` | BeginSync | server to client |
| 13 | `93` | ChunkSync | server to client |

## Handshake order

As the server runs it: the client sends ClientConnected; the server answers with [ServerInfo](#serverinfo-73),
[TimeSync](Server-RPCs#72-timesync), MapDefinition, SetConnectionTimeout and [GetUserToken](Authentication#rpc-85-getusertoken-server-to-client),
which the client answers with SetUserToken. The client sends ClientReadyToSync; the server sends
BeginSync and the ChunkSyncs. The client sends ClientInitialSyncFinished; the server sends the
EntityAdds and ClientEntitiesSyncFinished. The client sends ClientReadyToPlay.

## QuitGame (0)

No payload in either direction.

Client to server (stub `RPC_QuitGame_Send`, `FUN_00717B40`), sent from two places:

- `UiPauseMenu_OnQuitConfirmed`, when the player confirms Quit in the pause menu.
- The app tick (`FUN_00714F90`) when the flag at `DAT_01440E98 + 0x70` is set, just before it
  frees the net client, unless a fatal network error has already occurred (app `+0x1045`).

Server to client: reader `FUN_007FBCF0` (vtable `0x012C0254`), handler `RPC_QuitGame_Handler`
(`FUN_007D26E0`), which sets the byte at net `+0xE8` to 1. `ClientNet_Tick`
then counts time at net `+0xEC`; once it reaches net `+0xF0` it sets the shutdown flag
(`DAT_01440E98 + 0x70`, stat ShuttingDown). The app tick then sends QuitGame and frees the net
client, so the server's QuitGame closes the game.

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

The ticket is 32 hex digits. 142 sessions sent the same ticket while the web services issued
the same fixed token every time, so whether the ticket depends on the token is not known. The
emulator learns the account from
[RPC 86 SetUserToken](Authentication#rpc-86-setusertoken-client-to-server) instead. The UUID
comes from `FUN_00715140` on the object at `DAT_0143785C`; the 36731 client sends it.

## ClientReadyToSync (4)

Stub `FUN_0080DC50`, sent by `FUN_0080D7D0` on entering the InitialSync game state ("Entered
GameState InitialSync"), after the Loading screen is shown.

| Field | Bits | Encoding |
|---|---:|---|
| text | | string at app `+0x1048` |

In our sessions the packet is `8A 00`: the string is empty.

## ClientReadyToPlay (5)

Stub `FUN_0080FF20`, no payload. Sent by `FUN_0080FD70` on entering the ReadyToPlay game state
("Entered GameState ReadyToPlay").

## ClientInitialSyncFinished (6)

Stub `FUN_0080D950`, no payload. The InitialSync game state's update (`FUN_0080D750`) sends it
once net `+0x1C` bit 3 is set. `ClientNet_Tick` sets that bit when the map stage counter
(`+0x1C8`, `FUN_00829970`) reaches 5; `FUN_00829450` advances the counter, among others from
ChunkSync when the last expected chunk arrives.

## ClientEntitiesSyncFinished (7)

Reader `FUN_007EE6C0` (vtable `0x012C02D0`), no payload. Handler `FUN_007D12F0` sets net `+0x1C`
bit 6 and selects the local player entity (net `+0x204`).

## ServerInfo (73)

Reader `FUN_007FDFD0` (vtable `0x012C0674`), payload reader `FUN_007E9C60`, handler
`FUN_007D2B30`. The field names come from the reader's debug log (`FUN_00805DD0`).

| Field | Bits | Encoding |
|---|---:|---|
| ServerOwnerGUID | 1+128 | optional UUID (`FUN_007EA3B0`) |
| WorldUUID | 1+128 | optional UUID |
| ServerUUID | 1+128 | optional UUID |
| ServerOwnerName | | string (`FUN_007EA530`) |
| ChatHost | | string |
| MaxUsers | 6 | ranged max 0x20 (`FUN_007D7380`) |
| MinUsersRequiredToPlay | 6 | ranged max 0x20 |
| ChatPort | 16 | u16 |
| GameModeEntityID | 32 | full-width u32 |
| IsOpenedToMatchmakingForMorePlayers | 1 | bit |

The handler starts the connection to the chat server (`ChatHost`, `ChatPort`; see [Chat](Chat)).
[Worlds and Travel](Worlds-and-Travel) lists what the emulator puts in the owner and UUID fields.

## MapDefinition (8)

Reader `FUN_007F7280` (vtable `0x012C02FC`), payload reader `FUN_007E9E80`, handler
`FUN_007D0B00` (sets net `+0x1C` bit 7, logs the biome and other names).

| Field | Bits | Encoding |
|---|---:|---|
| map spec | | `FUN_007E9810` |
| text 1 | | string (`FUN_007EA530`) |
| text 2 | | string |
| UUID | 1+128 | optional (`FUN_007EA3B0`) |
| CRC | 1+32 | optional (`FUN_007EA4B0`) |
| game mode | 4 | ranged max 0x10 |
| value | 32 | full-width u32 |

The server names the two strings AdventureType and MapFileName, the UUID GroupLock and the CRC
GameQueueCRC; the field layout of the map spec is the server's `MapSpec`, not re-checked here.

**Game mode.** It is an index into the client's game mode names at `0x01404C90`:

| Value | Mode | Value | Mode |
|---:|---|---:|---|
| 0 | HomeIsland | 8 | GuildIsland |
| 1 | Adventure | 9 | DestinationSelection |
| 2 | TDM | 10 | BuildCompetition |
| 3 | CTF | 11 | SoleSurvivor |
| 4 | Social | 12 | ShatteredFrontier |
| 5 | BuildOff | 13 | Strike |
| 6 | EndGame | 14 | Fortress |
| 7 | BlueprintStudio | 15 | Lair |

The table continues with the count `Noof` (16), which is the ranged maximum.

**Where it matters.** GeoData conditions test it by name (`GameModeIs`): for example
`Condition_GameModeIsAdventureOrEndGame` gates the armour tier bonuses. The client applies those
bonuses to its own item stats, so the Defence shown on an item follows this value. See
[Health and Death](Health-and-Death#combat-damage).

Player versus player hits also follow the mode. GeoData `GameModeProperties[GameMode_<mode>]`
`.GameplaySettings.PlayersCanDamagePlayers` is false for Adventure, BlueprintStudio,
BuildCompetition, BuildOff, DestinationSelection, EndGame, GuildIsland, HomeIsland and
SocialHub, and true for CTF, Fortress, Lair, ShatteredFrontier, SoleSurvivor, Strike and TDM.
The emulator copies it into the player's `CanDamagePlayers` aspect
(`Tools/maps/make_game_modes.py` → `Data/GameModes.txt`, `GameModeTable`). The mode `Social` is
looked up as `GameMode_SocialHub` (emulator mapping). With the aspect set to true in every world,
another player's swing made the victim's client play a hit reaction in the hub, although the
server applied no damage.

The HUD title also depends on it. With HomeIsland the client shows the island with its owner,
"NeUbivashka's Forest Ruins" (checked in game). With Adventure it showed only the stored name
"Forest Ruins". See [Worlds and Travel](Worlds-and-Travel#island-names).

**Emulator.** The mode comes from the world kind (`WorldInfo.GameMode`): Island → HomeIsland,
Hub → Social, everything else → Adventure. The game mode of character creation is an emulator
choice that has not been checked against the original game. The map files' own `gameMode` field
is no longer read. Before this, every world was sent as Adventure (1), so the client showed
adventure armour values on home islands.

## FrameTimeSyncCheck (9)

No send stub and no handler registration in 36731.

## ResourceCheck (10)

Stub `FUN_008260D0`, sent by `FUN_00825710` only while its queues hold data. Not seen in our
sessions.

| Field | Bits | Encoding |
|---|---:|---|
| header length | 32 | full-width u32 (0x1C from the sender) |
| header | 8 each | bytes |
| count | 5 | ranged max 0x10; at 0x10 a bit, then a u32 when set (`FUN_00825BE0`) |
| entries | | per entry: optional u64 (bit, 64 bits; `FUN_00826A20`), u32 length, bytes |

## SetConnectionTimeout (11)

Reader `FUN_007FE6C0` (vtable `0x012C0328`), field reader `FUN_007D75A0`: milliseconds, ranged
max 30000 (15 bits). Handler `FUN_007D0EB0` passes it to `FUN_00C0C910`, which sets the RakNet
timeout, or 120000 ms while a debugger is attached.

## BeginSync (12)

Reader `FUN_007EC550` (vtable `0x012C033C`), field reader `FUN_007D72F0`: number of chunks to
expect, ranged max 0x1C00 (13 bits). `RPC_BeginSync_Handler` stores it at net `+0x18`, sets net
`+0x1C` bit 2 and logs "Expecting %d chunks to be sent".

## ChunkSync (13)

Reader `FUN_007EE220` (vtable `0x012C0368`), handler `RPC_ChunkSync_Handler`.

| Field | Bits | Encoding |
|---|---:|---|
| chunk X | 6 | ranged max 32 (`FUN_007D6A30`) |
| chunk Y | 3 | ranged max 7 |
| chunk Z | 6 | ranged max 32 |
| data 1 | 1+ | optional; u32 length then bytes (`FUN_007E7DB0`) |
| data 2 | 1+ | optional; same |
| adjacent | 1+7 | optional; ranged max 0x40 (`FUN_007D6DF0`); absent = 0x100 |

While BeginSync's count is pending, each chunk decrements it, and the last one calls
`FUN_00829450`. Data 1 and data 2 go to `Chunk_StoreArray` with index 0 and 1. When the adjacent
value is present, its bits 0 to 5 mark neighbouring chunks to rebuild.


## Emulator: keeping each client's GUID

The C# RakNet binding returns `Packet.guid` as a wrapper around the packet's own memory
(`new RakNetGUID(cPtr, false)`), not a copy. After `DeallocatePacket` that memory is reused by
later packets, so a connection that keeps the wrapper ends up with the GUID of whoever sent last.
With two players this sends one player's packets to the other (for example `islocal = true` for
the wrong Player entity, see [EntityMoved](Client-RPCs#155-entitymoved)) and removes the wrong
connection on disconnect. The emulator stores a copy, `new RakNetGUID(packet.guid.g)`, when a
connection is accepted.
