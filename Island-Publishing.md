# Island Publishing

Publishing puts a snapshot of a home island or a guild island into the community island browser
(`UGC_CommunityIslands`). Visitors walk in the snapshot, the owner keeps building in the original.
Visits advance a reward track, likes and favourites are kept per character, promotions pay visitors for
playing the activity of the island.

**Status in the emulator:** implemented. The server side was checked with two real clients on
2026-12-25, the windows of the client were **not**, see [Tests](#tests).

## Data

`Tools/maps/make_island_publishing.py` writes `Data/IslandPublishing.json` from the game data.

| What | Value |
|---|---|
| Mail for the first publish | `Published_Island_Reward_Mail` (3 attachments, 50 `Home_Island_Promoter` among them) |
| Price of promotions | 5 hard currency for 50 |
| `EngagementRewardPromisedTimeSeconds` | 600 |
| Reward track | job challenge `RewardTrack_PublishedHomeIsland`, index 1539 |
| Track stages | 3, 10, 15, 25, 50, 60, 75, 80, 90, 100 visits, mails `Island_Visits_Reward_Track_Mail_01`..`_10` |
| `ProgressForOneHardCurrency` | 1.0, one missing visit costs one hard currency |
| `RepeatFinalStage` | true |
| Island quests | `HI_*`, indexes 1131-1136: the promoted engagement gives 100 XP and `HomeIslandEngagement_Reward_Mail`, the ordinary one 50 XP |
| `Home_Island_Promoter` | `OnCollectedByPlayerActions` -> PromoteIsland |
| `Current_Home_Island_Promoter` | equipped action PromoteCurrentIsland, category `PromoteIslandAction`, id 1728 |

The mail texts use `{islandName}` and `{islandOwnerName}`.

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

### 299 PlayerKicked and 300 PlayerKickConfirmed

299 is server -> client, reason ranged max 2: 0 `PLAYER_KICKED_UNPUBLISHED`, 1
`PLAYER_KICKED_UNFRIENDED` (table `0x012C120C`). The client answers with 300, which has no fields.

### 306 InformWorldLiked

Client -> server, `FF B9`: island UUID, 1 bit liked, 1 bit own island.

### 335 RewardTrackStageBuy, 336 RewardTrackStageClaimCompleted

Client -> server, `FF D6` and `FF D7`: challenge index ranged (count - 1), island UUID.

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
| `POST curatedcontent/ugcbrowserworldcontent/_search` | search, see below |
| `POST curatedcontent/dsscontent/_search` | `{worlds: [{id}]}`, featured islands |

`world/like/character/batch` is parsed by `FUN_0096B400`, which walks an array of named entries. The
emulator answers `{"result":[{"<uuid>"},1,...]}`, which is not valid JSON. This format comes from the
decompiled parser and was not confirmed on screen.

**Island card:** `ownerType` is `C` for a character and `G` for a guild, `created` and `updated` are
milliseconds, `photoIds` is an array of UUID strings, `engagement` is the activity name, elements of
`tagCrcs` are integers or strings (strings are hashed).

**Search** request: `first`, `pageSize`, `promotedCount`, `sort`, `nameSearch`, `ownerNameSearch`.
`sort` is one of `hotness`, `likes`, `visits`, `oneDayLikes`, `oneDayVisits`, `sevenDayLikes`,
`sevenDayVisits`. Response: `totalHotWorldCount`, `hotUgcWorlds` and `promotedUgcWorlds`, both lists of
`{id, thumbnails}`. The client then asks for the cards and counters of these ids.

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

Two real clients, 2026-12-25, against a copy of the database. The RPC handlers were called on the server
with the packet bits of the tables above, because the windows could not be operated. The clients loaded
the islands, travelled and were sent home for real.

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

**Not tested:** the publish window, the island browser and its cards, the like button, the reward track
window and every text on screen; whether the client answers 299 with 300 by itself (in the runs the
timeout was used); `Current_Home_Island_Promoter`; photos and viewpoints;
explosions and attacks on a copy; featured islands with content.

## Not done yet

* PvP and race activities: they can be chosen, but cannot be completed. The visitor gets the photo quest
  instead.
* The check that the activity's devices stand on the island is left to the client.
* The player parameter `notificationlist` (sync index 121) and its notifications.
* `world/buildpermission/set`.
