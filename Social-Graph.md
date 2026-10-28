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

## Emulator

SkySaga.Auth serves everything in `SocialApi.cs`. server.py forwards `/api/social-graph/` to it.

Build permission (emulator choices):

- **Storage.** It is stored per owner in `build_permissions`. It applies to all islands of
  that owner.
- **Flag value.** `relationship/info` reports the build flags as true when a grant exists, or
  when the owner's island allows everyone to build.
- **Game server checks.** It checks grants when a player enters an island (the `CanEditMap`
  aspect) and on every voxel action (`WorldStore.CanBuild`). A newly granted player sees build
  tools only after re-entering the island.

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

Chat: the IRC relay skips recipients who blocked the sender, for channel and private messages
(`IrcServer.BlockersHandler` → `SocialStore.BlockersOfAsync`). Emulator choice.

Not done yet:

- Online presence (`currentWorld` in the profile).
- The server-to-client RPCs `RPCPlayerAcceptedFriendInvite` and `RPCPlayerUnfriended`. Without
  them, the other player sees changes only after the screen asks again.
