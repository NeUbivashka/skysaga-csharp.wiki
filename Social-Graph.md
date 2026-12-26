# Social Graph

Follows, friends, friend requests and blocks. The client talks to the social-graph web service
over HTTP. The game server is not involved. Profile and relationship lookups are described in
[Feature Unlocks and HUD](Feature-Unlocks-and-HUD).

All bodies may be wrapped in `{"params": {...}}`. Answers use the usual envelope: the client
reads `result` if present, otherwise the root. Errors are read from `error` (`errorCode`,
`message`).

## Actions

Each action body is `{"requester": <own uuid>, "recipient": <other uuid>}`.
`friendrequest/create` also carries `"message": ""`.

| Method | Path | Request builder | Body builder | Response handler |
|---|---|---|---|---|
| PUT | `/api/social-graph/character/follow` | `FUN_009F4380` | `FUN_009F8FF0` | `FUN_009F29E0` |
| POST | `/api/social-graph/character/unfollow` | `FUN_009F4860` | `FUN_009F8920` | `FUN_009F2C30` |
| PUT | `/api/social-graph/friendrequest/create` | `FUN_009F46C0` | `FUN_009F9340` | `FUN_009F3320` |
| POST | `/api/social-graph/friendrequest/cancel` | `FUN_009F42B0` | `FUN_009F7BF0` | `FUN_009F3570` |
| POST | `/api/social-graph/friendrequest/accept` | `FUN_00911F10` | `FUN_009F7200` | `FUN_00911130` (friends screen), `FUN_009F2510` (profile) |
| POST | `/api/social-graph/friendrequest/reject` | `FUN_009F45F0` | `FUN_009F8280` | `FUN_00911180` (friends screen), `FUN_009F2790` (profile) |
| POST | `/api/social-graph/character/unfriend` | `FUN_009F4790` | `FUN_009F85D0` | `FUN_009F37C0` |
| POST | `/api/social-graph/character/block` | `FUN_009F4110` | `FUN_009F7550` | `FUN_009F2E80` |
| POST | `/api/social-graph/character/block/remove` | `FUN_009F41E0` | `FUN_009F78A0` | `FUN_009F30D0` |

`FUN_00D1B9D0` sends a POST. The PUT verbs come from the stub log.

The response body is not parsed. The handlers only check that the request succeeded:

- The profile screen sets the matching relationship flag before the answer arrives. On failure
  the handler logs `InvalidResponse` and restores the old flag bit (`+0x3C4` of the profile
  entry).
- On success it marks the relationship entry dirty and calls `FUN_009F4930`, which asks for
  `relationship/info` again. The follow handler also increments the follower counter (`+0x3A4`).

Any `200` with a JSON body works. The emulator answers `{"result": {}}`.

## Relationship flags

`relationship/info` items are read by `FUN_009ED6F0` (object) or `FUN_009EDFE0` (array). Each key
maps to a bit of the profile entry byte at `+0x3C4`; `outgoingFriendRequest` is bit 0 of `+0x3C5`.
The action handlers above show which bit each action sets:

| Bit | Key | Meaning (requester R, character C) | Set by |
|---|---|---|---|
| 0 | blocked | R blocks C | block |
| 1 | blockedBy | C blocks R | |
| 2 | follows | R follows C | follow |
| 3 | followedBy | C follows R | |
| 4 | requesterCanBuildOnPlayersWorld | R may build on C's islands | |
| 5 | playerCanBuildOnRequesterWorld | C may build on R's islands | |
| 6 | Friend | R and C are friends | |
| 7 | incomingFriendRequest | R sent C a request (incoming for C) | friendrequest/create |
| 8 | outgoingFriendRequest | C sent R a request | |

- With bit 7 set the profile offers "cancel". With bit 8 set it offers "accept" and "reject".
- Accept, reject and cancel all restore bit 7 on failure.
- A successful accept (`FUN_009F2510`) sets bits 2 and 3 and increments the friend counter, so
  friends follow each other.

## Build permission

The friend profile has a tick box with the text "Can this Hero dig and build on your Islands?".

- **Request.** `POST /api/social-graph/character/buildpermission/update`, built by
  `FUN_009F8C70`, body:

  ```json
  {"character": "<own uuid>", "addBuildPermission": ["<uuid>"], "removeBuildPermission": ["<uuid>"]}
  ```

- **State.** The box shows bit 5 (`playerCanBuildOnRequesterWorld`).

## Lists

The friends screen keeps one list per tab (`+0x3D4` selects it, `FUN_00911550` sends the request).
Each list body is:

```json
{"character": "<own uuid>", "firstResult": 0, "pageSize": 20,
 "filter": {"nameStartsWith": "", "includeFriends": false, "online": false}}
```

- `firstResult` and `pageSize` are written with `%d`.
- `filter` exists only for friends, follows and followed-by.
- `FUN_00915930` writes a key only when its presence bit is set (`true`/`false` literals).
  `FUN_00911550` always sends `includeFriends: true`.
- `online: true` is added only while the screen hides offline players (`+0x430` is 0). The
  toggle buttons are `showOffline` and `hideOffline`. Otherwise the key is absent.
- The server applies both: `online` keeps only players with that status, `includeFriends: false`
  leaves friends out of the follow lists.

| Path | Body builder | Handler | Items key | Total key |
|---|---|---|---|---|
| `/api/social-graph/character/friends/info` | `FUN_009147E0` | `FUN_0090FED0` | `characterOnlineData` | `total` |
| `/api/social-graph/character/follows/info` | `FUN_00914390` | `FUN_0090FCC0` | `characterOnlineData` | `total` |
| `/api/social-graph/character/followedby/info` | `FUN_00913F40` | `FUN_0090FAB0` | `characterOnlineData` | `total` |
| `/api/social-graph/friendrequest/incoming` | `FUN_00914C30` | `FUN_009104C0` | `results` | `totalHits` |
| `/api/social-graph/friendrequest/outgoing` | `FUN_00914FE0` | `FUN_00910AB0` | `results` | `totalHits` |

All of these are POST. Each answer is an object with the items array and an integer total.
The total must be JSON type integer, or it counts as 0.

Each item is an object. The parser `FUN_009111D0` reads only `characterUuid` (a string).
Afterwards `FUN_009EF1F0` asks `profile/batch` and `relationship/info` for the collected UUIDs,
which is where names, counts and online data come from.

The friends list also merges the local friend UUID list from the game client (`FUN_00C63C10`).

### Blocked

`GET /api/social-graph/character/<own uuid>/blocked`:

- built by `FUN_00913B60` (`FUN_0095C420` with method 3);
- handled by `FUN_00910F10`;
- the answer is an array of the same items.

### Player search

`POST /api/persistent-record/characters/_findWithOnlineInfo`:

- built by `FUN_00913BC0`;
- body `{"nameStartsWith": "<text>", "startFrom": 0, "pageSize": 20}`;
- handled by `FUN_00910D10`;
- the answer is `{"characters": [items], "count": <int>}`.

## Online status and location

The friends screen shows each player as online or offline, writes a location line under the name
and counts `numonlinefriends` ("Friends online: N/M", `FUN_0090ED90`). All of it comes from the
profile object that `profile/batch` fills.

### Profile fields

`FUN_009EA270` parses one `profile/batch` entry. It finds `characterOnlineData` and reads
`characterUuid` and `characterName` from it. Then it asks `FUN_009EC490` whether that character
is a player entity in the client's own world.

- **In the same world.** The parser skips the presence keys below. The profile gets the world
  data from the local entity instead (`FUN_009EB4F0`). This is why two players in the hub saw each
  other online before the server sent any presence.
- **Elsewhere.** It reads these keys from the same object (looked up with `FUN_008194B0`):

| Key | JSON type | Profile offset | Use |
|---|---|---|---|
| `currentWorld` | string, UUID | `+0x34` | the world the player is in |
| `currentWorldBiome` | string, name | `+0x362` | CRC of the name looked up in the biome table (`FUN_009ECD50`) |
| `currentWorldAdventure` | string, name | `+0x360` | CRC of the name looked up in the adventure table (`FUN_00794FD0`) |
| `currentWorldSingleton` | boolean | `+0x39C` bit 1 | not traced further; for a player in the same world the client asks its own world (`FUN_00BE0730`) |
| `instanceUuid` | string, UUID | `+0x44` | the server instance; non-null means online |

These keys are read for every profile, also in the same world:

| Key | JSON type | Profile offset | Use |
|---|---|---|---|
| `groupUuid` | string, UUID | `+0x74` | the group the player is in |
| `groupLock` | string, UUID | `+0x84` | only members of this group may join the player's world ([join state](#join-button) 5) |
| `worldOwnerUuid` | string, UUID | `+0x64` | owner of the world: a character or a guild |
| `worldOwnerType` | string | | `G` guild, `C` character, `A` (table at `0x01359CF8`; use of `A` not seen). With `G` the viewer's guild must be the owner (join state 6) |

The other keys of the profile (`playerMaterialCRC`, `sigilList`, `playerAppearance`, `FACTION`,
`featureUnlock`, `guildName`, `guildUuid`, `guildRank`, `masteryKey`, `systemCharacter`) are read
from the same object. The guild keys and the guild requests are described in [Guilds](Guilds#http).

### Sigil

The sigil next to a name and the level badge under it come from `sigilList`
(`FUN_009EE5B0`). It is either an array `[activeSigil, number, sigils]` or an object with those
keys (`FUN_009EC960`):

| Key | Type | Use |
|---|---|---|
| `activeSigil` | name string or CRC integer | sigil shown; the CRC is looked up in the sigil table (`FUN_009EDC70`, `[0x01487BCC]+0x3360`) |
| `number` | integer | only reserves room in the list (`FUN_009EEC50`) |
| `sigils` | array | owned sigils (`FUN_009EDF00`) |

Each item of `sigils` is `[crc, level]` or `{"crc": …, "level": …}` (`FUN_009EE4F0`,
`FUN_009ECB10`); `crc` is a name or a CRC, `level` an integer. The item whose sigil equals
`activeSigil` is stored at `+0x354` and drawn with its level. Sigil names are `PlayerSigils` in
GeoData; the wire index used by RPC 164 and `currentsigil` is the GeoData `Index` + 1
(`Tools/maps/make_sigils.py` → `Data/Sigils.txt`).

### Online and location

`FUN_009EC160` recomputes the profile's state after parsing:

- **Online.** Bit 0 of `+0x39C` is set when `instanceUuid` is not the null UUID. Nothing else
  sets it. With the bit clear, the listing (`FUN_009E9480`) shows the player as offline (state 10)
  and hides the location.
- **Location.** When both the biome and the adventure resolved to a table entry, the location
  text at `+0x20` is built from them (`FUN_00777CC0`). The listing writes it to
  `playerListing_string_location` only for online players.
- **Join state.** The same function sets a state at `+0x398` from the adventure entry and the
  feature unlocks; see [Join button](#join-button).

### Join button

The listing (`FUN_009E9480`) picks the Join button's state from the profile. `FUN_009EF910`
returns 1 while the screen is busy (`FUN_009EB850`), otherwise the state that `FUN_009EC160`
stored at `+0x398`. The listing then overrides it: 10 when the player is offline, 8 for the
viewer's own character, 7 for an online player when neither of two screen flags is set. Any
state other than 0 disables the button and picks the tooltip:

| State | Set when | Tooltip key |
|---:|---|---|
| 0 | none of the below | `CHARACTER_BUTTON_TOOLTIP_JOIN` (CRC `0xEE88CC1E`), button enabled |
| 3 | the adventure has `AdventureType` Adventure (`+0x7C` == 1) and a `PrimaryAdventureQuest` (`+0x44`), and the viewer does not have that quest (`FUN_00BB74F0`) | `…_JOIN_ERROR_NOT_ALLOWED_AT_LOCATION` |
| 4 | `AdventureType` is set (`+0x7C` != 0) and `MatchmakingType` is `solo` (`+0x94` == 1): FTUE and the bonus worlds | `…_JOIN_ERROR_SOLO_ADVENTURE` |
| 5 | `groupLock` is set and the viewer is not in that active group (`FUN_00CD2390`) | `…_JOIN_ERROR_NOT_IN_GROUP` |
| 6 | `worldOwnerType` is `G` and `worldOwnerUuid` is not the viewer's guild | `…_JOIN_ERROR_NOT_IN_GUILD` |
| 7 | see above | `…_JOIN_ERROR_NO_PERMISSION_TO_VISIT_ALL_ISLANDS` |
| 8 | own character | `…_JOIN_ERROR_OWN_CHARACTER` |
| 9 | the profile's `featureUnlock` lacks feature 61 `JumpToLocation` (`FUN_00C422E0(0x3D, +0x364)`) | `…_JOIN_ERROR_GENERIC` |
| 10 | offline | `…_JOIN_ERROR_OFFLINE` |

The checks run in the order 3, 4, 5, 6, 9 and the last one that matches wins. Island adventures have
no `AdventureType`, so their `solo` matchmaking does not block joining.

The UI text for each key is in `str_ui_strings.xlsx` (`CHARACTER_BUTTON_TOOLTIP_JOIN_ERROR_*`):
already at location, sigil level not reached, not allowed at location, solo adventure, not in
group, not in guild, no permission to visit, own character. Only the keys whose CRC was
matched are named in the table.

`featureUnlock` is a JSON array. Each item is a feature name (string, hashed with the name CRC)
or the CRC itself (integer) (`FUN_00C98D70`). Feature names are listed in
[Feature Unlocks and HUD](Feature-Unlocks-and-HUD#feature-names).

Pressing Join asks "Do you want to teleport to …'s location?"; OK calls `FUN_009F17D0`, which sends
[139 RequestCharacterServerTeleport](#139-requestcharacterserverteleport-ff-12) for the
friend's character UUID.

### What the server sends

`SocialApi.LocationsAsync` describes the world in `online_world_id`. Worlds that are not saved
(adventures, matches, dungeons, the tutorial) are found in `loaded_worlds`, whose map spec holds
the biome and the adventure name.

| World | Biome and adventure | Owner | `groupLock` | Join offered to |
|---|---|---|---|---|
| Hub | `NPCfriend`, `NPC_Friend_Adventure` | none | none | everyone |
| Home island | the island's map spec, else `Forest`, `Home_Island_Adventure` | `C` | none | the owner; everyone when `visit_access` is Everyone |
| Published copy | the copy's map spec | `C` | none | everyone |
| Guild island | the island's map spec | `G` while `visit_access` is Guild | none | the guild |
| Adventure | the loaded map spec | `C` | the owner's group; the world's own UUID when the owner has no group | the owner's group |
| Blueprint studio | the loaded map spec | `C` | none | the owner; friends when `build_access` is Friends |
| Match, dungeon, tutorial | the loaded map spec | if any | none | nobody |

These follow `WorldInfo.CanVisit`, which checks again when the player travels. When the viewer
(session header `X-RWPVT`) may not join and no other state says so, the server leaves
`JumpToLocation` out of that profile's `featureUnlock`, which gives the generic message (state 9).
This use of the feature is the emulator's choice.

`groupUuid` is sent only for groups of two or more.

### 139 RequestCharacterServerTeleport (`FF 12`)

Client to server. Sent by `FUN_009F6D00`. The group screen calls the same function
(`FUN_009F17D0` with reason 0xE).

| Field | Bits | Encoding |
|---|---:|---|
| character | 1 + 128 | optional UUID (`FUN_007B0D70`), the player to join |
| flag | 1 | bit, 0 from the friends screen |
| value | 32 | full-width u32: `+0x88` of the third argument of `FUN_009F17D0`, 0 when there is none |
| reason | 5 | ranged, max 0x11 |

The friends screen sends flag 0, value 0, reason 3. Their meaning is not known yet.

**Emulator.** `RequestCharacterServerTeleport.Handle` looks up the target's
`online_world_id`. If the joining character may visit that world (`WorldInfo.CanVisit`), it
travels there the same way as RequestWorldTeleport (TransferToServer + TeleportBegins, see
[Worlds and Travel](Worlds-and-Travel)). Otherwise the request is logged and ignored.

**"Friends online" counter.** `FUN_0090ED90` prints `numonlinefriends` from the heroes screen's
`+0x374`. In 36731 that field is only written by the screen's constructor (`FUN_0090D910`, set
to 0); no other instruction of the client stores to it. The footer therefore always shows
"Friends online: 0/N", whatever the server sends. Checked in game: a friend with the online bit
set (location line shown) still counts as 0.

The client also opens the [online-presence socket](#online-presence-socket). It does not feed this
counter.

## Online-presence socket

`wss://<host>:444/api/online-presence/onlineCharacterHandler` (`FUN_007156B0`), on the same port as
the chat server. The object is at app `+0x12C4` (vtable `0x012ADD78`, base class `0x01344D64`).

- **Connect.** A thread (`FUN_00C18270`) does the TLS and WebSocket handshake with the header
  `X-RWPVT`. State at `+0x0C`: 1 closed, 2 connecting, 3 connected. The thread sets the byte at
  `+0x20` when the handshake has ended, whether it worked or not.
- **Message.** After connecting the client sends one `ONLINE_CHARACTER` JSON message with the
  character and a `reconnect` flag (`FUN_007183B0`). No handler for incoming messages was found.
- **Keep-alive.** The client pings while connected (`FUN_00C17F50`). A closed socket is opened
  again later.

**A server must answer the handshake or close the connection.** The destructor `FUN_00C17F00`
waits in an endless loop while the state is 2 and the byte at `+0x20` is 0. If port 444 accepts the
connection and stays silent, the handshake never ends, and the game process never exits after
Quit: it keeps drawing frames and has to be killed. The emulator had this fault while only the chat
server listened on 444. Checked in game: with the socket served, the process exits 2.6 seconds
after QuitGame.

Emulator: the chat server looks at the first byte of a connection. `0x16` (TLS handshake) goes to
`PresenceForwarder`, which ends TLS with a self-signed certificate and passes the WebSocket to
SkySaga.Auth (`PresenceApi.cs`). The messages are only logged. A connection that sends nothing for
500 ms is treated as chat (emulator choice).

## Emulator

SkySaga.Auth serves everything in `SocialApi.cs`. server.py forwards `/api/social-graph/` to it.

Build permission (emulator choices):

- **Storage.** It is stored per owner in `build_permissions`. It applies to all islands of
  that owner.
- **Flag value.** `relationship/info` reports the build flags as true when a grant exists, or
  when the owner's island allows everyone to build.
- **Game server checks.** It checks grants when a player enters an island (the `CanEditMap`
  aspect) and on every voxel action (`WorldStore.CanBuild`). A newly granted player sees build
  tools at once through [RPC 90](Client-RPCs#90-allowfriendtoedithomeisland), sent with the
  web call.

Tables:

| Table | Key | Meaning |
|---|---|---|
| `character_follows` | follower, followed | one-way follow |
| `friend_requests` | requester, recipient | pending request, with message |
| `friendships` | character, friend | stored once per direction |
| `character_blocks` | blocker, blocked | one-way block |
| `build_permissions` | owner, grantee | grantee may build on the owner's islands |

Action rules (all emulator choices):

- **Acting character.** It is taken from the `X-RWPVT` game session. Either `requester` or
  `recipient` must be that character; the other one is the target.
- **Errors.** No session gives 401. A bad pair gives 400. An unknown target gives 404.
- **Blocked targets.** Follow and friend request are refused (403) when either side blocks the
  other.
- **Friend request.**
  - It is ignored when the two are already friends.
  - If the target already sent a request to the acting character, the two become friends.
- **Accept** needs a pending request from the target. It deletes the requests both ways and
  writes both friendship rows and both follows. **Reject** deletes the target's request.
- **Block** removes follows, friend requests and friendship in both directions, then stores the
  block.
- **Lists.**
  - Name filtering is case-insensitive.
  - `nameStartsWith` is honoured. `includeFriends` and `online` are ignored.
  - Results are sorted by name.
- **Items** carry `characterUuid` and `characterName`.

`relationship/info` reads its flags from these tables. The `profile/batch` counts are:

- `follows`: how many characters this one follows;
- `followedBy`: how many characters follow this one;
- `friends`: how many friends this one has.

Online status (emulator choices):

- **Storage.** The game server writes the world a character is playing in to
  `characters.online_world_id` when the player is initialised. It clears the value when the
  connection leaves that world, and for everybody when the game server starts. `current_world_id`
  stays as it is, since it is where the character returns on login.
- **Profile keys.** `profile/batch` adds `currentWorld` and `instanceUuid` for online characters.
  Both carry the world id, because the emulator runs one instance per world.
- **Location names.** Islands send `currentWorldBiome` `Forest` and `currentWorldAdventure`
  `Home_Island_Adventure`, the names in the island mapSpec. The hub sends `NPCfriend` and
  `NPC_Friend_Adventure` (see [Worlds and Travel](Worlds-and-Travel#hub-mapspec)). Other world
  kinds send no location.
- **Not sent.** `currentWorldSingleton` is not sent.
- **Shield colour.** The sigil backplate (`%sbackplate_shield_colour`, `FUN_0094A520`) takes its
  colour from `playerMaterialCRC`; without it the shield is black. For a character in the same
  world the client reads it from the entity: `clientcharactercustomisationcomponent` material
  slot 2, Signature (`FUN_009EB950` → `FUN_00C18A60`). The server sends the name of the
  Signature material of the stored customisation block (10 bits at bit 31, low byte first;
  names from `Tools/maps/make_material_indices.py` → `Data/MaterialIndices.txt`).
- **Sigils.** `sigilList` is sent for every profile: the starter sigils of the game server
  (`SkySaga.Data.PlayerSigils`, wire indices 2, 8, 10, 14) by name with level 0, active =
  the saved `current_sigil`. Level 0 matches what the game server syncs; the real levels are
  not implemented.
- **Features.** `featureUnlock` lists every feature the game server unlocks for players
  (`SkySaga.Data.FeatureUnlocks`, shared with the game server). It is sent for every profile.

Chat: the IRC relay skips recipients who blocked the sender, for channel and private messages
(`IrcServer.BlockersHandler` → `SocialStore.BlockersOfAsync`). Emulator choice.

Not done yet:

- `currentWorldSingleton`: read by the client, not sent.
- Not tested: Join for a guild island of another guild (state 6), for solo adventures (state 4) and
  into a blueprint studio.
- Using the presence messages for the online status.
- The other player sees a change only after the screen asks again. The client has no handler for
  `RPCPlayerAcceptedFriendInvite` (297) and `RPCPlayerUnfriended` (298). 297 is a request of the client about
  [NPC friends](Client-RPCs#requests-the-server-can-ignore).
