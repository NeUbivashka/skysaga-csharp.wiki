# Photos

The client's `PhotoManager` takes the picture, asks the game server for a photo UUID, then
uploads the image over HTTP. Galleries and profiles read the photos back from the
binary-storage web API.

## Capture flow

1. The player takes a photo (shutter sound `Play_take_photo`), or the client takes an
   avatar photo by itself. `PhotoManager::DoCapture` is `FUN_00861960`.
2. The client sends [NotifyPhotoCaptured](#notifyphotocaptured-265) (`FUN_00861B10` → stub
   `FUN_00862610`).
3. The server answers [PhotoValidated](#photovalidated-267) with the photo UUID and an upload
   token (`PhotoManager::OnPhotoValidated`, `FUN_00861480`).
4. The manager's update (`FUN_008613E0`) uploads the image once the entry has a photo UUID
   (`FUN_00861CF0`), see [Upload](#upload).
5. The upload response is parsed as a [photo record](#photo-record) and cached
   (`FUN_00861FC0` → `FUN_0081EE80`).

The avatar photo is taken without a sound by `FUN_00810710` (`FUN_008616E0`), on leaving the
character customiser; it is skipped while the map is still `CharacterCustomiser_Adventure`.
Characters created before the server stored photos never get one.

## NotifyPhotoCaptured (265)

Client → server, stub `FUN_00862610`.

| Field | Bits | Encoding |
|---|---:|---|
| capture id | 1+7 or 1+32 | bit 0 then ranged max 0x7F, or bit 1 then a full-width u32 (`FUN_008622D0`) |
| player position | 49 | X 17, Y 15, Z 17 bits ([fixed point](Packet-Format#fixed-point-values), `FUN_00859080`) |
| camera position | 49 | same |
| player facing | 24 | three `v * 64 + 0x40`, ranged max 0x80, clamped to ±1 (`FUN_008621B0`, `FUN_0077A3B0`) |
| camera direction | 24 | same |
| avatar | 1 | 1 for the automatic avatar photo |
| capture option | 1 | `PhotoManager +0x39`; 1 for the avatar photo, meaning not traced |
| entity list | | escaped count, escape 0x80 (`FUN_008633E0`), then a full-width u32 each |

The capture id is the client's own counter (`PhotoManager +0x64`); the server only echoes it.
The two positions and directions come from `FUN_007B7220`: the camera object and the player. The order was
checked with a selfie: the first position is on the ground, the second is 3 m in front of the player, and
the second direction points back at the player.

## Quest photos

A `TakePhoto` job challenge is evaluated by `FUN_00DEAC90`. The client runs it every frame in photo mode
(`FUN_009165D0` -> `FUN_00BB7620`) for the text "Quest subject is in frame", but it sends no result: the
server has to decide from the packet. `MustBePhotoOf` selects the test:

| Value | Subject | Test |
|---|---|---|
| 1 Creature, 2 NPC, 4 Player | entities within `MaxDistance` of the camera | must be in the entity list of the packet, and close to the camera direction |
| 3 Landmark | [landmarks](Adventure-Quests#landmark_featuregroup) of the map, hidden ones too | the camera ray of length `MaxDistance` hits the box |
| 5 Viewpoint | `Lumo_Viewpoint_Titan` | the centre of its box is closer than `MaxRadius` to the segment from the camera along the camera direction, `MaxDistance` long |

The entity list is filled by the same per-frame test (`FUN_00BB7620`). It holds the entities that match an active photo quest, not
everything in view, and is empty without such a quest.

A creature must have an `EnemyAIComponent` and be visible, and must pass the landmark and the tag of the quest (`FUN_00D03E10`). Then
`FUN_00DEBA40` compares the centre of its bounds with the camera direction: `MaxAngle` 35 and `MaxDistance` 20 in all the data. The
tag comes from the synced [`taglist`](Entity-Sync#taglist): a creature sent with an empty list can never be in frame, and an unsorted list hides some tags.

`HI_TakePhotoOfViewpoints` uses `MaxDistance` 20 and `MaxRadius` 3. A viewpoint is **not** in the entity list;
the list of a correct viewpoint photo can be empty.

The emulator tests Creature, Landmark, Player and Viewpoint. A quest for different creatures or landmarks counts each of them once. The centre of the viewpoint is the middle of its linked voxels. For
a player it checks the entity list and the distance to the camera, not the angle.

## PhotoValidated (267)

Server → client. Reader `FUN_007F8E80` (vtable `0x012C0D38`), handler `FUN_007D3100`.

| Field | Bits | Encoding |
|---|---:|---|
| capture id | 1+7 or 1+32 | as in NotifyPhotoCaptured (`FUN_007D7630`) |
| photo UUID | 1+128 | optional UUID (`FUN_007EA3B0`) |
| upload token | 1+128 | optional UUID |

The handler looks up the waiting photo by capture id and stores the photo UUID at entry `+0x8`
and the token at `+0x18`. Until the photo UUID is set (not all zero) the photo is not uploaded.

## PhotoDelete (266)

Client → server, stub `FUN_00862B40` (called from `FUN_00861520`). One optional UUID
(`FUN_007B0D70`): the photo to delete.

## Upload

`POST /api/binary-storage/photos/<photo uuid>/_upload` (HTTPRPCPhotoUpload), multipart
`form-data`. The image part is named `photo`, file name ending `.jpg`, content type
`application/octet-stream`. The request carries the upload token from PhotoValidated in the
`X-RWPVTP` header (`FUN_00861CF0`: the header value is entry `+0x18`).

A successful response is parsed as one [photo record](#photo-record) (the response's `result`
node).

## Responses

The HTTP layer (`FUN_00716DA0`) uses the `result` member of the response body when there is
one, otherwise the whole body. Errors are read from `error`, or from the same root, by
`code`/`errorCode` and `message`. A success response must not carry those keys.

## Photo record

Parser `FUN_0081EEB0`.

| Key | Type | Notes |
|---|---|---|
| uuid | string | required; without it the record is ignored |
| name | string | |
| thumbnail, scaled, file | object | `url` (string) and `hash` (MD5 of the image as hex; hyphens are skipped). At least one is needed |
| gallery | string | optional |
| game | object | see below |
| privateData | object | `owner` (character UUID), `ownerName` |
| access | object | `visiblePublic`, `visibleFriends` (read by the island photo tab, `FUN_009E1E60`) |

`game` (`FUN_0081EEB0`, then `FUN_00821FD0`):

| Key | Type |
|---|---|
| won, lost, thumbsTotal | integer |
| worldUUID | string |
| biome, adventure, caption | string |
| seed | integer |
| position, facingDirection | array of three numbers |
| avatarPhoto | boolean |
| tags | array of strings |
| metaData | object: `paletteName`, `biomeName`, `adventureName` (strings), `seed`, `buildOffRank` (integers), `cameraposition`, `cameradirection` (three numbers), `validQuestEntityIDList` |

Downloaded images are checked against `hash` with MD5 (`FUN_00C8AF40` holds the MD5
constants); a mismatch logs "Hash for downloaded photo … doesn't match" and retries.

## Web API

| Request | Body | Response |
|---|---|---|
| `GET /api/binary-storage/photos/<uuid>` (HTTPRPCPhotoGetMetadata) | | the record itself is the `result`; inside a `results` array the picture stays empty |
| `POST .../_searchRandomByWorldId` | `id`: world UUID | `totalHits`, `results` (one random record) |
| `POST .../<uuid>/access` | `params`: `photoUUID`, `visibleFriends`, `visiblePublic` (booleans) (`FUN_00862EC0`) | |
| `POST .../_searchByCharacterAndWorldId` | `characterId`, `worldId`, `pageStart`, `pageSize` at the top level; the profile album sends no `worldId` | `totalHits`, `results` (records) (`FUN_009E1E60`) |
| `POST .../_searchAvatarByCharacterId` | `{"id": <character uuid>}` | `results`: array; the first item's `uuid` is fetched with GetMetadata (`FUN_008986D0`) |

Other photo requests in the client: `_searchByName`, `_searchByMapSpec`, `_whichIsCooler`, `_whichIsCoolerOutcome` (`token`, `winner`, `loser`: an older vote; "Photo Vote
Results: 0 Wins, 0 Losses" in the photo window shows `won` and `lost`). The likes and the browser have their own requests, see [Photo Browser](#photo-browser).

## Photo Browser

The window `PhotoBrowser` (`FUN_00934650`) has three tabs. The atlas (N) opens it on "My Photos" without the tab buttons; the profile of another player (hold E on the player, the
second tab "Player Content", button "Photos") opens it on "Hero Photos" with all three buttons on the left.

| Tab | Class | Photos |
|---|---|---|
| 0 Community Photos | `UGCPhotoBrowserGridCommunity` | `ugcbrowserphotocontent/_search` |
| 1 My Photos | `UGCPhotoBrowserGridPlayer` | `_searchByCharacterAndWorldId`, own id, `worldId` empty |
| 2 Hero Photos | `UGCPhotoBrowserGridPlayer` | the same with the id of the other player |

A tile shows the picture, the number of likes and a star on the player's own photos. Pointing at it shows "Taken By" and "Date Taken", and, on photos of others, three buttons: like or
unlike, open the profile, report. Own photos cannot be liked in the client.

All bodies are `{"params": {...}}`.

| Request | `params` | Response |
|---|---|---|
| `POST /api/persistent-record/curatedcontent/ugcbrowserphotocontent/_search` (`FUN_00A35DD0`, answer `FUN_00A353A0`) | `characterId`, `first`, `pageSize`, `promotedCount`, `sort` | `hotUgcPhotos`, `promotedUgcPhotos` (arrays of records), `totalHotPhotoCount` (integer) |
| `POST /api/binary-storage/photos/_multiLikeGet` (`FUN_00A34190`, answer `FUN_00A33AA0`) | `characterId`, `ids` (photo UUIDs), `type` = `photo` | `likes`: object, photo UUID to number of likes |
| `POST /api/persistent-record/likes/_multiIsLiked` (`FUN_00A35A60`, answer `FUN_00A8B470`) | the same | `likes`: object, photo UUID to boolean, "liked by me" |
| `POST /api/binary-storage/photos/_like` (`FUN_00A8BD50`, answer `FUN_00A8B110`), `_unlike` (`FUN_00A8C0D0`, answer `FUN_00A8B2C0`) | `characterId`, `id`, `type` = `photo` | `id`, `total` (the new number of likes) |
| `POST /api/binary-storage/photos/_report` (`FUN_008F9640`) | `photoUUID`, `characterUUID`, `report` (boolean) | |

- `sort` is one of `hotness`, `likes`, `views`, `oneDayLikes`, `oneDayViews`, `sevenDayLikes`, `sevenDayViews` (names at `0x01328DB4`). The window opens with `hotness`.
- The browser asks for one photo first and then for pages of 16.
- A record in the browser needs three keys more than the [photo record](#photo-record): `likes` (integer), `creationDate` (milliseconds) and `ownerName` at the top level
  (`FUN_00A356B0`; "Unknown" without it). "My Photos" and "Hero Photos" read the date from `file.created` (milliseconds, `FUN_00A33B50`).
- The photo window opened from the browser always shows "Make Photo Public" as switched off: the browser does not read `access`. The switch works.

### Likes and quests

`GetPhotoLike` counts the likes that the photos of the player get. It is used by `QC_Tourist_05a` (10 likes) and by the dailies `Settler_Grinder_Get_{1,10,50,250,500}_Vote`. All
have `CountExisting` false and `CountNegativeDeltas` true: only likes after the start count, and a like that is taken back is subtracted.

## Emulator

- NotifyPhotoCaptured stores a `photos` row (owner, world, positions, flags, entity list) and
  answers PhotoValidated with a new photo UUID and a random upload token.
- SkySaga.Auth serves the web API. The upload must carry the row's token. The image is kept in
  the database with its MD5. All three sizes point at the same image
  (`/api/binary-storage/photos/<uuid>/file`), as an emulator choice.
- A new avatar photo replaces the owner's older avatar photos (emulator choice).
- `_searchByCharacterAndWorldId` returns the owner's non-avatar photos, of `worldId` when the
  request names one and of every world otherwise; other players see only photos with
  `visiblePublic`. `_searchRandomByWorldId` picks one public photo of the world. The other searches answer
  empty.
- `photo_likes` holds one row per photo and player; `photos.likes` is the total and `photos.unseen_likes` what the quests of the owner have not counted yet. The game server
  takes the unseen likes every 10 seconds while a `GetPhotoLike` quest is active, so likes given while the owner is offline count at the next login. A like of the own photo is
  accepted but never counted for a quest.
- The community tab lists every uploaded public photo that is not an avatar. `hotness` and `sevenDayLikes` sort by the likes of seven days, `oneDayLikes` by those of one day,
  everything else by all likes; then the newest first. Views are not counted. No photo is promoted.
- Reports are only written to the log.
- A `MustBeSelfie` quest accepts a photo whose camera direction points against the facing of the player (dot product below zero). In 30 stored photos the only selfie had -0.90, all others 0.96 to 1.

Tested on 26 December 2026 with two clients: the three tabs, dates, like (the quest went to 1/10), unlike (back to 0/10), report, paging over 30 photos. The sort orders and the refusal
without a session were checked by requests. Not tested: a selfie quest, likes given while the owner is offline.
- PhotoDelete deletes the row when the sender owns it.
