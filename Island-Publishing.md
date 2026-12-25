# Island Publishing

Publishing puts a snapshot of a home island or a guild island into the community island browser
(`UGC_CommunityIslands`). Visitors walk in the snapshot, the owner keeps building in the original.
Visits advance a reward track, likes and favourites are kept per character, promotions pay visitors for
playing the activity of the island.

**Status in the emulator:** implemented. The packets, the web API and the windows of the client were
checked with two real clients on 2026-12-25, see [Tests](#tests).

## Data

`Tools/maps/make_island_publishing.py` writes `Data/IslandPublishing.json` from the game data.

| What | Value |
|---|---|
| Mail for the first publish | `Published_Island_Reward_Mail` (3 attachments, 50 `Home_Island_Promoter` among them) |
| Price of promotions | 5 hard currency for 50 |
| `EngagementRewardPromisedTimeSeconds` | 600 |
| Reward track | job challenge `RewardTrack_PublishedHomeIsland`, table index 1539, id 1540 |
| Track stages | 3, 10, 15, 25, 50, 60, 75, 80, 90, 100 visits, mails `Island_Visits_Reward_Track_Mail_01`..`_10` |
| `ProgressForOneHardCurrency` | 1.0, one missing visit costs one hard currency |
| `RepeatFinalStage` | true |
| Island quests | `HI_*`, table indexes 1131-1136 (ids 1132-1137): the promoted engagement gives 100 XP and `HomeIslandEngagement_Reward_Mail`, the ordinary one 50 XP |
| `Home_Island_Promoter` | `OnCollectedByPlayerActions` -> PromoteIsland |
| `Current_Home_Island_Promoter` | equipped action PromoteCurrentIsland, category `PromoteIslandAction`, id 1728 |

The mail texts use `{islandName}` and `{islandOwnerName}`.

**Job challenge ids start at 1.** The client numbers its 2010 job challenges 1 to 2010 and uses 0 for
"none", so the id on the wire is the index in the table plus 1. This was compared with the client memory
for all 2010 entries. It applies to `activerewardtracklist` and to RPCs 335 and 336.

## In the client

### Activities

| Id | Name | What must stand on the island (`FUN_00be1240`) |
|---|---|---|
| 0 | PVP | start and end triggers, leaderboard |
| 1 | Race | start and end triggers, leaderboard |
| 2 | PhotoLandmark | `Lumo_Viewpoint_Titan` |
| 3 | PhotoPlayer | nothing |

4 (`Noof`) is the maximum of the ranged field, not an activity.

### Synchronised parameters

| Entity | Parameter (sync index) |
|---|---|
| HomeIslandCustomisation | `publishdata` 0, `published` 1, `pvpleaderboarduuid` 2, `singleton` 3 |
| HomeIslandPromoter | `islanduuid` 6 |
| MailItem | `islanduuid` 3 |
| Player | `activerewardtracklist` 6, `homeislandengagementrewardpromised` 73, `lastpublishedislandtime` 100, `lastpublishedislanduuid` 101 |

`homeislandengagementrewardpromised` is a plain bool. `lastpublishedislandtime` is a u64 in seconds.
`publishdata` uses the publish settings below.

### Publish settings

| Field | Encoding |
|---|---|
| SelectedTagList | escaped count, max 3; each element 1 bit present + u32 CRC |
| SelectedPhotoList | escaped count, max 5; each element an optional UUID |
| PrimaryActivity | ranged, max 4 |
| IslandName | string |

The CRC is the usual text hash: CRC32 with polynomial 0x04C11DB7, initial value 0, not reflected,
over the lowercase text.

### Windows

| Window | Where | Notes |
|---|---|---|
| Publish | key Y, or "Publishing" in the HUD on an own island | tabs Details, Tags, Photos; the client checks the name itself |
| Community browser | Atlas (N), Island Browser | tabs Community, My Islands, Favourites; name search and sorting |
| My Islands | Atlas, Home Islands | visits, likes, reward track, "Friends can edit" |
| Featured islands | three slots on the Atlas | an empty slot shows "Invalid Island" |
| Island Details | opens on entering a published island | activity text and promotional rewards; it takes the input until "Let's Go!" |

A My Islands row (`FUN_00a2cce0`) shows the reward track of the island. While the progress is below the
stage it offers "Claim Now!" with the price in hard currency (RPC 335), at the full stage it offers
"Claim your reward!" (RPC 336). With an unknown challenge id the row shows a price of 0.

The browser asks for the details of a card only when the card is not cached. A card that is known without
details keeps an inactive like button until something else asks for them, for example entering the island.
That is the client's own behaviour.

## RPCs

### 291 SetIslandPublished

Client -> server, `FF AA`: optional world UUID, publish settings, action ranged max 3
(0 Publish, 1 Republish, 2 Unpublish).

### 307 ReportPublishWorldError

Server -> client, `FF BA`, one u32. The table is at `0x012F9880`:

| Code | Text |
|---|---|
| 0 | ISLAND_PUBLISH_FAILED_GENERIC |
| 1 | ISLAND_PUBLISH_FAILED_WORLD_INVALID |
| 2 | ISLAND_PUBLISH_FAILED_WORLD_NAME_PROFANE |

There is no success RPC. The client sees success through `published` of HomeIslandCustomisation.

### 292 AllowHomeIslandToBeEdited

Client -> server, `FF AB`, 130 bits: optional island UUID, 1 bit allow. It is the check box "Friends can
edit" of the My Islands row. `FUN_00968200` flips the box and sends
`POST /api/persistent-record/world/buildpermission/set`; the callback `FUN_00969D90` sends this RPC only
when the web call succeeded, otherwise it puts the box back.

### 299 PlayerKicked and 300 PlayerKickConfirmed

299 is server -> client, reason ranged max 2: 0 `PLAYER_KICKED_UNPUBLISHED`, 1
`PLAYER_KICKED_UNFRIENDED` (table `0x012C120C`). The client answers with 300, which has no fields.

### 306 InformWorldLiked

Client -> server, `FF B9`: island UUID, 1 bit "the owner is a friend" (card `+0x18` bit 0, from
`relationship/info`), 1 bit "own island" (card `+0xC0` bit 1). It is sent only after a successful
`world/like`, never after an unlike, and it does not say whether the island is liked. The web calls store
the like; this RPC only tells the game server to notify the owner.

### 335 RewardTrackStageBuy, 336 RewardTrackStageClaimCompleted

Client -> server, `FF D6` and `FF D7`: challenge id ranged (max 2010, the number of
challenges), island UUID. The id is the table index plus 1.

### 337 PromotionAddedToIsland

Server -> client, `FF D8`: u32 entity id of the promoter item.

### 338 BuyIslandPromotions

Client -> server, `FF D9`: island UUID.

### 137 RequestWorldTeleport

UUID, u32 entity, reason ranged 0x11, mode ranged 3, 1 bit reward promised. Mode 0 asks for the
editable island, any other mode for the published one. The island lists use reason 5 and mode 1. See
[Worlds and Travel](Worlds-and-Travel#client-side-asking-to-travel).

## HTTP

All paths start with `/api/persistent-record`. Requests that take a list accept the ids under `ids`,
`worlds`, `worldIds`, `ugcIds`, `world` or `id`. The session token is in `X-RWPVT`.

| Path | `result` |
|---|---|
| `POST worlds/multiGet` | list of island cards |
| `POST worlds/visits/multicount`, `POST world/like/find/batch` | `[{id, count}]` |
| `POST world/like`, `POST world/unlike` | `{}` |
| `POST world/like/character/batch` | see below |
| `POST worlds/engagements/worlds` | `{worlds: {<uuid>: {engagements}}}` |
| `POST worlds/engagements/numberPromotions` | `{promotions: {<uuid>: n}}` |
| `POST worlds/engagements/engagement/multiavailable` | `{ugcIds: [...]}`, islands that would still pay this character |
| `POST character/favourite/add`, `POST character/favourite/delete` | `{}` |
| `POST character/favourite/find/batch` | `[{world, favourite}]` |
| `GET character/favourite/findAll/<character>` | list of UUIDs, own character only |
| `POST world/buildpermission/batch` | `{<uuid>: bool}` |
| `POST world/buildpermission/character/batch` | `[{world, worldPermission, characterPermission}]` |
| `POST world/buildpermission/set` | `{}`; request `{"world": <uuid>, "canBuild": bool}` |
| `POST curatedcontent/ugcbrowserworldcontent/_search` | search, see below |
| `POST curatedcontent/dsscontent/_search` | `{worlds: [{id}]}`, featured islands |

`world/like/character/batch` is parsed by `FUN_0096B400`, which walks an array of named entries. The
emulator answers `{"result":[{"<uuid>"},1,...]}`, which is not valid JSON. The parser `FUN_00c0b1e0` keeps
the name that has no value and gives it to the next element. Confirmed on screen: the thumb of a liked
island is blue again after the client has reloaded the island.

**Island card:** `ownerType` is `C` for a character and `G` for a guild, `created` and `updated` are
milliseconds, `photoIds` is an array of UUID strings, `engagement` is the activity name, elements of
`tagCrcs` are integers or strings (strings are hashed).

**Search** request: `first`, `pageSize`, `promotedCount`, `sort`, `nameSearch`, `ownerNameSearch`.
`sort` is one of `hotness`, `likes`, `visits`, `oneDayLikes`, `oneDayVisits`, `sevenDayLikes`,
`sevenDayVisits`. Response: `totalHotWorldCount`, `hotUgcWorlds` and `promotedUgcWorlds`, both lists of
`{id, thumbnails}`. `thumbnails` is a list of complete [photo records](Photos#photo-record), not of ids. The
client then asks for the cards and counters of these ids.

## Implementation

### Tables

| Table | Key | Content |
|---|---|---|
| `published_islands` | original world | copy id (null = not published), name, activity, tags, photos, publish counter, dates, promotions, reward stage and progress, unseen visits and likes, featured |
| `island_visits` | world, character, UTC day | time |
| `island_likes` | world, character | liked, counted, time |
| `island_favourites` | character, world | time |
| `island_engagements` | world, character | rewarded, time |

`worlds.published_of` points from a copy to its original. The migration is `20261225020000_IslandPublishing`.

### Publish

1. The request must come from the original island, name that island, and be sent by its owner or by the
   guild leader. Otherwise error 1.
2. The name is trimmed: 1 to 64 characters, no control characters. The activity must be 0-3. Photos that
   do not belong to the character are dropped.
3. In one transaction a new `worlds` row is created and the voxel edits, ore veins, removed map devices
   and placed devices are copied to it with `INSERT ... SELECT`.
4. `published_islands` gets the new copy id. An old copy nobody stands on is deleted at once. A loaded one
   stays until its world unloads or the server restarts.
5. HomeIslandCustomisation and the two `lastpublishedisland` parameters are updated.
6. Only the first publish of a home island sends the reward mail.

Everything outside the server knows the island by the UUID of the **original**. The copy id never leaves
the server.

### Unpublish

The owner may unpublish from the original or from the published island. Visitors get RPC 299 with
reason 0. They go home when the client answers 300, or 15 seconds later without an answer. The timeout
waits until the visitor has finished loading, because a client on the loading screen ignores a travel
request.

### Published island

* Everyone may enter, nobody may build.
* Items cannot be moved into or out of devices.
* Devices revive after an attack, and explosions do not break blocks.
* Creature cages never spawn on the original home island. On a copy, a cage without wires is always open
  and a wired one follows its signal. See [Creature AI](Creature-AI).

### Friends can edit

`world/buildpermission/set` sets `worlds.build_access` of an own home island to `Friends` or back to
`Owner`. A friend of the owner may then build on that island only; a grant to one Hero
([RPC 90](Client-RPCs#90-allowfriendtoedithomeisland)) still covers all islands of the owner. RPC 292
applies the change at once to the visitors who stand there (`canEditMap`, `canCreateDevices`,
`canDamageDevices`). Every voxel action is checked again on the server.

RPCs 63 and 64 also refuse the inventory of another player, a creature or an NPC. Before this change a
forged packet could take items from them on any world.

### Visits, likes and the reward track

A visit counts once per character per UTC day. The owner and members of the owning guild do not count.
A visit to a home island adds one to the track. The owner sees the change at once when online, otherwise
at the next login. RPC 335 fills the current stage for hard currency. RPC 336 sends the mail of the
stage, keeps the surplus and moves on. The last stage repeats.

### Engagements and promotions

Entering a published island starts a photo quest: `HI_TakePhotoOfViewpoints` when the island has a
viewpoint, otherwise `HI_TakePhotoOfPlayer`, which needs another player in the picture. Together with it starts `HI_EngageWithPromotedIsland` when a
reward is available, otherwise `HI_EngageWithNonPromotedIsland`. Finishing the photo quest finishes the
engagement. A rewarded one uses up one promotion and is possible once per character and island. If the
island gained or lost its promotions during the visit, the quest is swapped at that moment.

The viewpoint is not in the entity list of the photo packet: the server checks it itself, see
[Quest photos](Photos#quest-photos).

The bit "reward promised" of RPC 137 reserves the reward for 600 seconds.

`Home_Island_Promoter` carries the UUID of its island and is applied when it is taken from the mail.
`Current_Home_Island_Promoter` promotes the island the player stands on. Both work only on an own
published island.

## Emulator decisions

These are not in the client data:

* a published island is a separate copy that changes only with Republish;
* only the owner or the guild leader may publish;
* the name rules, and no profanity list: code 2 is never sent;
* one visit per character per day;
* hotness = visits of the last 7 days + 3 x likes of the last 7 days;
* the order of promoted islands is random;
* featured islands are a flag in the database;
* the ordinary engagement quest is offered only until the first engagement;
* the 15 second timeout after a kick.

## Tests

Two real clients, 2026-12-25, against a copy of the database. The rows of the first table were started on
the server with the packet bits of the tables above. The rows of the second table were done with mouse and
keyboard in the client.

| Checked | Result |
|---|---|
| Publish, republish, unpublish a home island | ok, first mail only once |
| Publish by a stranger, a guild member, with an empty name, unpublish when not published | refused |
| Guild island published by the leader, entered by a member | ok, no visit counted |
| Visit, second visit on the same day | counted once |
| Unpublish with a visitor inside, also while the visitor loads | the visitor went home |
| Unpublish by the owner from the copy | ok |
| Filled chest on the copy, items of an NPC | cannot be taken |
| Cage on the original and on the copy | empty / creature spawned |
| Buy a stage, claim it, claim too early | paid 2, mail received, refused |
| Buy 50 promotions, take promoters from the mail | 50 each |
| Photo quest on a promoted island | promoted quest completed, 100 XP, mail with 3 attachments, promotion used |
| Photo quest on an island promoted during the visit | quest swapped to the promoted one, same reward |
| Search, sort, counters, likes, favourites over HTTP | ok, with and without a session |

| Checked in the client | Result |
|---|---|
| Publish window: name check, activities, tags, photos, Publish, Republish, Unpublish, Buy 50 | ok, congratulation shown |
| Kick after an unpublish | the client answers 299 with 300 |
| Browser: cards, pictures, sorting, search, View profile, Go to published | ok |
| Like, unlike, state after travelling; remove a favourite | ok |
| Featured slot with an island, confirmation, travel | ok |
| My Islands: claim 3/3, then 0/10, buy the stage | mail opened, 10 hard currency paid, 10/10 |
| Friends can edit on and off with a friend on the island | a bomb damages the block / does not |
| Bomb on a copy | no block damaged |
| Photo of the viewpoint on a promoted island | "Island Completed!", 100 XP, mail, promotions 100 -> 99 |
| `Current_Home_Island_Promoter` used on the own island | banner "1 promotions added", 99 -> 100 |

**Not tested:** adding a favourite with the button (it was added over HTTP); the report button; attacks on
the devices of a copy; islands of a second home island slot; more than two players.

## Not done yet

* PvP and race activities: they can be chosen, but cannot be completed. The visitor gets the photo quest
  instead.
* The check that the activity's devices stand on the island is left to the client.
* The player parameter `notificationlist` (sync index 121) and its notifications.
