# Leaderboards and Races

Client 36731 (Alpha 10). Leaderboards of home islands, race timers, and the PvP and race activities of
[published islands](Island-Publishing). Addresses are from the client; what the server does is marked as
such.

## Leaderboard devices

| Device | Resource | `leaderboarddisplay` |
|---|---:|---|
| Leaderboard | 732 | UserTimeTrial |
| Leaderboard_CQ | 733 | CQ |
| Leaderboard_EndGame | 734 | AdventureRotation_EndGame_Forest |
| Leaderboard_IslandCreator | 735 | no leaderboard component |
| Leaderboard_PVP | 736 | UserPvP |
| Leaderboard_Survival | 737 | UserPvP |

`leaderboardcomponent` (vtable `0x01356948`, reader `FUN_00CFA140`):

| Parameter | Sync index | Encoding |
|---|---:|---|
| leaderboarddisplay | 26 (`Leaderboard`) | 1 bit present, then the u32 CRC of the display name (`FUN_007EA4B0`) |
| presetuuid | 38 (`Leaderboard`) | optional UUID (`FUN_007EA3B0`) |

GeoData `LeaderboardDisplays` gives every display a `LeaderboardType`. The window picks the board from it
(`FUN_00CF9F10`, `FUN_008F3CD0`):

| Type | Board UUID comes from |
|---|---|
| CommunityQuest | the community quest |
| UserPvP | `HomeIslandCustomisation.pvpleaderboarduuid` (`FUN_00BE0630`) |
| UserTimeTrial | `RaceTimerManager.leaderboarduuid` (`FUN_00BE05E0`) |
| AdventureRotation | `presetuuid` of the device |

## HTTP

All requests are `POST` with the body `{"params": {...}}` and the `X-RWPVT` session header. Answers are
wrapped in `result`.

| Path under `/api/leaderboards/boards` | Request | Used for |
|---|---|---|
| `/_get` | `boardUUID` | header of the window |
| `/members/_get` | `boardUUID`, `memberUUID`, `pageSize`, `useMinThreshold` | the page with the player's own row |
| `/members/_query` | `boardUUID`, `rank`, `pageSize`, `useMinThreshold` | a page starting at the 1-based `rank`; best time of a race |

`_create`, `_search` and `members/_score` have strings in the client but no caller. They look like calls
between servers and are not implemented.

`/_get` (`FUN_00D1AE40`):

```json
{"result": {"board": {"meta": {"createdInSeconds": 1798201664, "boardUUID": "..."}}}}
```

`/members/_get` (`FUN_00D1AAB0`, `FUN_00D1AB90`); `_query` has the same shape without `found`:

```json
{"result": {
  "details": {"found": true, "scoreAndRank": {"memberUUID": "...", "name": "...", "score": 24494, "rank": 1, "uniqueRank": 1}, "total": 24494},
  "members": 1,
  "membersAboveMinimumThreshold": 1,
  "page": [{"memberUUID": "...", "name": "...", "score": 24494, "rank": 1, "uniqueRank": 1}]}}
```

- An entry is read by `FUN_00D1AF80`. `uniqueRank` is optional and falls back to `rank`. Equal scores
  share a `rank`, but every row needs its own `uniqueRank`: the row stands at `uniqueRank - 1`.
- `members` is the number of rows. For community quests it is `membersAboveMinimumThreshold`.
- `score` is milliseconds for time trials and end game boards, shown in tenths of a second. For other
  boards it is a plain number.
- An empty `page` is safe.

The window (`FUN_009DEDF0`, `FUN_009DE460`, `FUN_009DCE40`) asks `members/_get` for the own player. When
the player has no row it asks `_query` from rank 1. Further pages are requested while scrolling. The
header reads "This Island is not yet public", or "Made public on" with the date from `createdInSeconds`.

## Race timers

### Devices

`RaceTimerStart`, `RaceTimerEnd` and `RaceTimerCheckpoint` are pads three blocks wide with a gate effect
above them, about four blocks high. They are [logic inputs](Devices-and-Interaction) with a pulse of one
second and may stand anywhere except adventures.

`clientracetriggercomponent.racetriggertype` (sync index 54) is 0 start, 1 end, 2 checkpoint. The server
does not send it: the client's own entity data has the right default, and the race works without it.
`FUN_00B2FCB0` handles the gate effects locally.

### RaceTimerManager

One entity per world with `clientracetimercomponent` (vtable `0x013567D4`, reader `FUN_00CF87F0`):

| Parameter | Sync index | Encoding |
|---|---:|---|
| currentracestarttimes | 0 | escaped count, escape 0x24, then the racers |
| leaderboarduuid | 1 | optional UUID |
| numofcheckpoints | 2 | ranged, max 0x80 |

A racer (`FUN_00CF8B90`):

| Field | Encoding |
|---|---|
| RacerID | optional UUID of the character |
| Timestamp | u64, RakNet time of the server in ms (`FUN_00C715B0` converts the clock) |
| CheckpointList | escaped count, escape 0x400, then full u32 entity ids of the passed checkpoints |

The timer on the HUD follows the own entry (`FUN_00959700`): it starts when the entry appears, restarts
when the timestamp changes and stops when the entry goes. "To Go!" is `numofcheckpoints` minus the passed
ones (`FUN_00CF7F50`). At the start and at the end the client asks `_query` with rank 1 and page size 1
and shows that best time under the timer (`FUN_009598D0`).

[RPC 100 EndRace](Server-RPCs#100-endrace) stops the timer of the named character.

## Server

| File | Content |
|---|---|
| `Managers/World/RaceTimers.cs` | gates, racers, times |
| `Managers/World/IslandPvP.cs` | kills on published PvP islands |
| `Database/LeaderboardStore.cs` | boards and scores |
| `SkySaga.Auth/Api/LeaderboardsApi.cs` | the three requests |
| `Components/LeaderboardComponent.cs`, `Components/ClientRaceTimerComponent.cs` | sync parameters |

`server.py` passes `/api/leaderboards/` on to SkySaga.Auth.

### Tables

Migration `20261225050000_Leaderboards`.

| Table | Key | Content |
|---|---|---|
| `leaderboards` | id | original world, kind (`Race`, `PvP`), published, created. One row per world, kind and published flag |
| `leaderboard_entries` | board, character | score, time |

The published copy and the original have separate race boards, so test runs of the owner do not count. The
published board belongs to the original world and survives a republish. Race boards sort upwards, PvP
boards downwards; equal scores are ordered by time.

### Race rules

1. Every tick the server takes the segment between the last two positions of a player and looks for gates
   it enters. A gate is the box over the cells of its pad: 0.3 wider on each side and 4 high. Standing in
   a gate does not trigger it again. Several gates on one segment count in the order they are entered. A
   jump of more than 8 blocks counts only when it ends inside a gate.
2. Every gate sends its logic pulse, also without a complete track.
3. A race needs at least one start and one end on the island.
4. The start creates the racer or starts them again from zero.
5. A checkpoint is added once. The order of the checkpoints is free.
6. The end counts only when all checkpoints were passed. The time is saved if it beats the player's own
   record, 100 is sent and the racer is removed.
7. Leaving the world ends the race.

The box, the free order and the 8 blocks are choices of the emulator; the original values are not known.

### Challenges

| Action | Counted |
|---|---|
| CompleteRace | every finished race. Challenges with `OnlyAllowedOnOwnHomeIsland` only on the own island |
| RaceLeaderboardEntries | for the owner, online only, when another player gets a first time on the published copy |

## Activities of published islands

The quest of the visitor follows the activity. GeoData names it in
`HomeIslandQuestSettings` (`QuestType` `EngagementTrigger`):

| Activity | Quest | Finished by |
|---|---|---|
| PVP | HI_PVPKill | defeating another player; helpers count (`AssistsCountAsKills`) |
| Race | HI_WinRace | finishing the race |
| PhotoLandmark | HI_TakePhotoOfViewpoints | photo of the viewpoint |
| PhotoPlayer | HI_TakePhotoOfPlayer | photo of another player |

If a race island has no complete track, or a landmark island no viewpoint, the visitor gets
HI_TakePhotoOfPlayer. The reward works as described in
[Engagements and promotions](Island-Publishing#engagements-and-promotions).

What the client wants before it offers PVP (`FUN_00BE1240`): a leaderboard device of the type UserPvP. On a
published copy it checks `pvpleaderboarduuid` instead.

On a published copy with the activity PVP the server sets `CanDamagePlayers` and accepts hits between
players. The last hit gives one point on the board; everyone who hit the victim in the last 20 seconds
gets the quest. A kill by a creature gives nobody a point. The dead respawn at the arrival point. On all
other islands players still cannot hurt each other. The 20 seconds are a choice of the emulator.

## Checked in the client

| Check | Result |
|---|---|
| Start, checkpoint, end on the own island | timer, "1 To Go!", "0 To Go!", stop, own record on the HUD |
| Leaderboard device after it | row 1, name, 00:24.4, "This Island is not yet public" |
| Start again during a race | time starts from zero |
| Slower second run | record unchanged |
| End without the checkpoint | ignored |
| Two racers at the same time on a published copy | separate times |
| Published race island | "Complete a race", quest, engagement, mail with the reward, best time of the island |
| Published PvP island | "Defeat another player in combat", damage by bow, "Island Completed!", 100 XP, mail |
| Kill by a creature | no point |
| PvP leaderboard | row 1, score 1, "Made public on 25/Dec/2026" |
| 32 rows | opens at the own row, pages load while scrolling |

**Not tested:** the quest for helpers with three players; knocking a player off the island (gives no point);
RaceLeaderboardEntries; challenges limited to the own island; more than one checkpoint; removing a gate during a race;
the community quest and end game boards; the info button of a row.
