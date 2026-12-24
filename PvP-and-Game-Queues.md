# PvP and Game Queues

Players join a **game queue** from the destination screen or a PvP post. When enough of them wait, the
server creates a world and invites them. The same queues serve three kinds of games: team fights (Team
Deathmatch, Capture the Flag), the building contest **Build Off** and the end-game dungeons.

**Status in the emulator:** not implemented. This page is the result of reading the 36731 client and
GeoData, nothing here was run in game. Conclusions that were not read directly are marked *(inferred)*.
What exists already: `CanDamagePlayers` follows the game mode, see [Connection](Connection), and the
player gets the permission `game.pvp.access`.

## Game queues

### Data

GeoData `GameQueueEncatchments`. Queues are sent as the CRC of the name.

| Index | Name | Players min / recommended / max | Wait min / recommended, s | Grace, s | Group play from | World type |
|---|---|---|---|---|---|---|
| 0 | BuildOff | 3 / 4 / 6 | 150 / 30 | 15 | 3 | SettlerPVP |
| 1 | CTF | 4 / 8 / 32 | 150 / 60 | 15 | - | PVP |
| 2 | EndGame_Arctic | 3 / 5 / 6 | 60 / 30 | 30 | 3 | EndGame |
| 3 | EndGame_Desert | 3 / 5 / 6 | 60 / 30 | 30 | 3 | EndGame |
| 4 | EndGame_Forest | 3 / 5 / 6 | 60 / 30 | 30 | 3 | EndGame |
| 5 | EndGame_Jungle | 3 / 5 / 6 | 60 / 30 | 30 | 3 | EndGame |
| 6 | TDM | 4 / 8 / 32 | 150 / 60 | 15 | - | PVP |

- The columns are `MinPlayerCount`, `RecommendedPlayerCount`, `MaxPlayerCount`, `MinTimeoutSeconds`,
  `RecommendedTimeoutSeconds`, `InviteTimeoutGraceSeconds` and `MinimumGroupPlaySize`.
  `InviteTimeoutSeconds` is 60 for all.
- The names suggest this rule *(inferred)*: start at once with the maximum, after the recommended
  timeout with the recommended number, after the minimum timeout with the minimum number.
- `ViableMapSpecs` names the map spec. For BuildOff, CTF and TDM it is `MapSpec_EncatchmentPartial_*`
  with an empty adventure, so the server picks an adventure with the same `PVPType` *(inferred)*.

Unlocking: `GameQueue_SettlerPVP` needs `Condition_FTUE_Unlock_Buildoff`. `GameQueue_GladiatorPVP` has no
condition and `Invert` true, so it is **locked for everyone** in this build. TDM and CTF were switched
off by the developers, only Build Off and the dungeons were open.

### Player parameters

`clientgamequeuecomponent` of the player:

| Parameter | Index | Contents |
|---|---|---|
| gamequeueinvitestatus | 52 | the invite, see below |
| gamequeuesavailable | 53 | list, each: `GameQueueEncatchment` CRC, `QueueAction`, `GroupPlayState` |
| gamequeuesjoined | 54 | list of joined queues, element format not read |

`QueueAction` decides what the button does (`FUN_009b7f20`):

| Value | Text | Click |
|---|---|---|
| 0 | GAMEQUEUE_ACTIONTYPE_DISABLED *(inferred)* | - |
| 1 | GAMEQUEUE_ACTIONTYPE_REQUIREMENTSNOTMET *(inferred)* | - |
| 2 | GAMEQUEUE_ACTIONTYPE_FEATURELOCKED *(inferred)* | - |
| 3 | GAMEQUEUE_ACTIONTYPE_LEAVEQUEUE | sends 326 with 0, no question |
| 4 | GAMEQUEUE_ACTIONTYPE_JOINQUEUE | dialog JOINDIALOG_QUEUE, then 326 with 1 |
| 5 | GAMEQUEUE_ACTIONTYPE_MATCHMAKING | dialog JOINDIALOG_MATCHMAKE, then 326 with 1 |

`GroupPlayState`: 2 is enabled, its button asks JOINDIALOG_GROUPPLAY and sends 326 with 2. The other two
values are hidden and disabled *(order not read)*.

**Invite** (`FUN_007e9570`), the same structure in the parameter and in RPC 328:

| # | Field | Encoding on the wire of 328 |
|---|---|---|
| 1 | GameQueueCRC | 1 bit present + u32 |
| 2 | InviteUUID | optional UUID |
| 3 | TargetInstanceUUID | optional UUID |
| 4 | TimeOutSet | 1 bit |
| 5 | HasExpiryTime | 1 bit |
| 6 | ExpiryTimestamp | u64 |
| 7 | Accepted | 1 bit |
| 8 | Status | ranged, max 7 (3 bits) |
| 9 | InviteFailureHandled | 1 bit |

The names of the statuses are not in the client as text. The status window has these texts:
INVITED, WAITINGFORINPUT, WAITINGFORPLAYERS, LOADINGGAME, INVITEEXPIRED, QUEUED.

### RPCs

| Ordinal | Id | Name | Direction | Fields |
|---|---|---|---|---|
| 324 | `FF CB` | InstanceOpenForMatchmakingNewPlayersState | S -> C | 1 bit, kept in bit 0 of net `+0x208` |
| 325 | `FF CC` | GroupOpenInstanceForMatchmakingNewPlayers | C -> S | see [Groups](Groups#rpcs) |
| 326 | `FF CD` | GameQueueRequest | C -> S | 1 bit present + u32 queue CRC, action ranged max 3 (2 bits): 0 leave, 1 join, 2 play with the group only |
| 327 | `FF CE` | GameQueueRespondToInvite | C -> S | 1 bit present + u32, 1 bit accepted |
| 328 | `FF CF` | GameQueueInviteFailed | S -> C | the invite structure |

The first field of 327 is written like a queue CRC (`FUN_00799710`). 328 shows
`GAMEQUEUE_INVITEFAILURE_MESSAGE`: not enough players accepted, "re-queuing for the next game". So the
players who accepted stay in the queue *(inferred)*.

The world of a queue game carries its `GameQueueCRC` in [ClientConnected](Connection#clientconnected-3).

### 132 JoinPvPWorld

Client -> server, `FF 0B`: reason ranged max 9 (4 bits), u32, 1 bit (`FUN_007b8d40`). It is case 5 of the
common travel function `FUN_007b7550`, next to the trip home, to the hub and to an island. The meaning
of the u32 and of the bit was not read.

## Team games

### Modes

| Mode | Entity | Round, s | Points for a round | Rounds to win |
|---|---|---|---|---|
| TDM | `TeamDeathmatch` | 300 | 20 | 2 |
| CTF | `CaptureTheFlag` | 600 | 3 | 2 |
| SoleSurvivor | `SoleSurvivor` | 600 | 20 | 2 |
| ShatteredFrontier, Strike, Fortress, Lair | entity of the same name | 300 | 20 | 2 |

New players are not let in during the last 120 s of a round. Only TDM and CTF have a queue. The maps of
SoleSurvivor are marked as debug.

### GameMode settings

`GameMode_TDM` and `GameMode_CTF` compared with an adventure:

- `UseTeams` true, `FriendlyFireEnabled` false, `PlayersCanDamagePlayers` true.
- `PlayersCanCreateDevices` false, `PlayersCanDamageDevices` true, `AllowCheckpoints` false.
- `BackupPlayerInventoryOnEnter` true and `ItemsToLimit` `PVP_Standard_Filter`: the player keeps their
  own items except what the filter limits. Its entries have quantity 0 (bombs, food).
- `AutoRespawn` false, `RespawnDelay` 5 s, spectating while waiting (after 2 s in TDM, 3 s in CTF), the
  respawn is started with E.
- `PrimaryJob` Gladiator, kill feed on.

SoleSurvivor removes all items, adds `SoleSurvivor_AddItems` and allows friendly fire.

### Maps

| Adventure | Root feature | Modes |
|---|---|---|
| `PVP_*_Adventure_v2` | `PvP_Adventure_v2_Island` | CTF, TDM |
| `PVP_*_Castle` | `PvP_Map_3_Castle` | CTF, TDM |
| `PVP_*_Coloseum` | `PvP_Colloseum_Island` | CTF, TDM |
| `PVP_CTF_Town` | `Pvp_Map_2_Towns` | CTF |
| `PVP_TDM_Town_v2` | `Pvp_Map_2_Towns_v2` | TDM |

All are `MapSize_10x5x10`. The remaining `PVP_*` adventures have `IsDebug` true. Whether the map files
themselves are in our data was not checked.

### Mode entity

| Parameter | TDM and others | CTF |
|---|---|---|
| gamemodeclosing | 0 | 2 |
| gamestate | 1 | 3 |
| matchwinroundpoints | 2 | 4 |
| mostrecentkill | 3 | 5 |
| roundclosedtonewplayersbeforeendingseconds | 4 | 10 |
| roundduration | 5 | 11 |
| roundendtime | 6 | 12 |
| roundsdrawn | 7 | 13 |
| roundwinningscore | 8 | 14 |
| team1noofactiveplayers, team1roundswon, team1score, team1size | 9-12 | 15-18 |
| team2noofactiveplayers, team2roundswon, team2score, team2size | 13-16 | 19-22 |
| totalkillsthismatch, totalkillsthisround | 17, 18 | 24, 25 |
| trackerkey (`gamemodekey`) | 19 | 26 |

Only CTF: `flagresetoncapturetime` 0 (5 s), `flagresetongroundtime` 1 (7 s),
`numteam1flagstolenthismatch` 6, `numteam1flagstolenthisround` 7, `numteam2flagstolenthismatch` 8,
`numteam2flagstolenthisround` 9, `teamflagdata` 23.

`gamestate` *(the table at `0x01404D38` fits, the link to the parameter is inferred)*: 0
WaitingForPlayers, 1 Begin, 2 InGame, 3 Failed, 4 Complete.

### Teams and flags

Team 0 is red, 1 is blue, 2 is no team. `PVPFlagPickup_Red` has `teamindex` 0, `PVPFlagPickup_Blue` 1, the
player has `teamindex` 155 with the default 2. `team1` in the names above is red *(inferred)*.

| Entity | Parameters |
|---|---|
| `PVPBase` | `dimensions` 0, `nodecrc` 1, `oppositeflaginbase` 2, `ownflaginbase` 3, `position` 4, `scale` 5, `teamindex` 6, `yawdegrees` 7 |
| `PVPFlagPickup_Red`, `_Blue` | a pickup with `teamindex` 12 |
| `PVPFlag` | the carried flag, `teamindex` 1 |

The flags are resources 1123 `PVP_Flag_Blue` and 1124 `PVP_Flag_Red` with the action
`ThrowUsedItemAsPickup`, so the carrier can throw the flag. The posts are resources 1125 `PVP_Post` and
1126 `PVP_Post_Builder`.

### RPCs

- [43 PlayerJoinedPvP](Server-RPCs#43-playerjoinedpvp) and
  [95 PvPPlayerChangedTeam](Server-RPCs#95-pvpplayerchangedteam) feed the messages.
- [96 PvPPlayerRequestJoinTeam](Client-RPCs#96-pvpplayerrequestjointeam): 0 red, 1 blue, 2 no team.
- **97 PvPWaitingInfo**, server -> client, `E7`: one u64 (`FUN_00925950`). The reader stands next to the
  window "waiting for players" (`FUN_00925080`), so it is most likely the time the wait ends
  *(inferred)*.
- [257 PlayerHitByAnother](Client-RPCs#257-playerhitbyanother): the victim's client reports the hit.

### Job challenges

| Test | Challenges |
|---|---|
| `PvPKill` | 1025-1034, 1039. Filters: first kill of the round, last enemy who killed me (revenge), falling, weapon, armour, victim carries the flag. `AssistsCountAsKills` is true |
| `KillAssist` | 1023, 1035 |
| `PVPLastKill` | 1026, the last kill of a round |
| `PVPFlagCaptured` | 1021, 1022 (taken from the enemy base) |
| `PvPMatchOrRoundEnd` | 1024, 1036-1038 |
| `PvPWin` | 1040-1042, by score or by time |

## Build Off

3 to 6 players, each builds on an own plot on the same topic, then they visit, vote and get prizes.
Adventure `PVP_Build_Off_Arena` (115), `MapSize_12x4x12`, fixed midday.

### Stages

`GlobalConstants.BuildOff.Stages`. The numbers are the values of `currentstate` (table at `0x01404D10`,
used by `FUN_009ad450`).

| State | Name | Seconds |
|---|---|---|
| 0 | WaitingForPlayers | 30 |
| 1 | Begin | 5 |
| 2 | Build | 600, sound warnings at 60 and 30 s |
| 3 | Finished | 5 |
| 4 | TakePhoto | 30 |
| 5 | Visit | 15, per plot *(inferred)* |
| 6 | Vote | 30 |
| 7 | Awards | 30 |
| 8 | TooManyQuitters | 1, then the consolation prize |

### Entity `BuildOff`

| Parameter | Index |
|---|---|
| currentstate | 0 |
| timerexpirytime | 1 |
| topiccrc | 2 |
| trackerkey | 3 |
| userdatalist | 4 |

An entry of `userdatalist`: `UserUUID`, `PhotoUUID`, `Score`, `Rank`,
`Disqualified`, `CurrentIslandOwner`. The last one is the owner of the plot being visited
*(inferred)*.

### Voting

**259 SetBuildOffScores**, client -> server, `FF 8A` (`FUN_00893900`): escaped count, max 3 (2 bits; at 3 one
more bit, and when it is 1 the real count as u32). Each entry: optional UUID of the player voted for,
score ranged max 3 (2 bits). A player hands out tokens, and one building can get at most 3 of them.

The server must check that the entries are other players of this match, that the total does not exceed
the tokens of a player and that each player votes once. A player who does not submit in time is
disqualified (text `BUILDOFF_VOTING_DESCRIPTION`).

242 DebugSetBuildOffState has no sender in 36731.

### Rules and prizes

`GameMode_BuildOff`: the inventory is backed up and removed, `BuildOff_KeepItems` is added
(`Tool_Explorer_Generic_Pickaxe_2`, flight torso and others). Players cannot be damaged and cannot damage
devices, crafting takes at most 1 s and needs no workbench.

There are 173 `BuildOffTopics` in 18 categories. All use `BuildOffRewardSet_Default`: 500 XP and the loot
tables `BuildOffReward_1stPlace`..`_6thPlace` (64-69), or `BuildOffReward_Consolation` (70). Prizes come by
mail (`BUILDOFF_REWARD_MAIL_TITLE`, `_BODY`).

`BuildCompetitions` is a different, older feature with NPC judges and a single tutorial competition.

## Leaderboards

Used by published islands of the PvP and race types and by the leaderboard devices. The client has these
paths:

| Path | Fields seen in the request |
|---|---|
| `/api/leaderboards/boards/_create` | `boardUUID`, `ownerUUID`, `config` {`closed`, `maintainTotal`, ...}, `minimumReportingThreshold` |
| `/api/leaderboards/boards/_get` | not read |
| `/api/leaderboards/boards/_search` | `boardUUID`, `limit` |
| `/api/leaderboards/boards/members/_get` | not read |
| `/api/leaderboards/boards/members/_query` | `boardUUID`, `pageSize`, `useMinThreshold` |
| `/api/leaderboards/boards/members/_score` | `boardUUID`, `memberUUID`, `score`, `delta` |

Devices: `Leaderboard` (`usertimetrial`), `Leaderboard_PVP` (`userpvp`), `Leaderboard_CQ`,
`Leaderboard_EndGame`. All have `leaderboarddisplay` 26 and `presetuuid` 38.

## Order of implementation

1. Queues with Build Off: 326-328, the three player parameters, a world per match. Build Off is the only
   PvP queue that was open in this build, and it needs no combat between players.
2. The stages, photos, visits, 259, prizes by mail.
3. Damage between players with teams, respawn and spectating, then TDM.
4. CTF: bases, flags, `teamflagdata`.
5. Leaderboards, then the PvP and race activities of [published islands](Island-Publishing).

## Open questions

- The binary form of the list parameters (`gamequeuesavailable`, `gamequeuesjoined`, `userdatalist`,
  `mostrecentkill`, `teamflagdata`).
- The invite statuses, the first two values of `GroupPlayState`, the fields of 132.
- The number of tokens of a voter.
- Whether the PvP map files are available.
