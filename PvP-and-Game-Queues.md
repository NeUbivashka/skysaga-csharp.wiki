# PvP and Game Queues

Players join a **game queue** from the destination screen or a PvP post. When enough of them wait, the
server creates a world and invites them. The same queues serve three kinds of games: team fights (Team
Deathmatch, Capture the Flag), the building contest **Build Off** and the end-game dungeons.

**Status in the emulator:** the queues, **Build Off**, **Team Deathmatch** and **Capture the Flag** work and
were played through with three 36731 clients. The end-game dungeons have their own page, [End-Game Dungeons](End-Game-Dungeons);
the sections here are the result of reading the client and GeoData. Conclusions that were not read directly
are marked *(inferred)*. `CanDamagePlayers` follows the game mode, see [Connection](Connection), and the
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
- The names suggest this rule *(inferred, used by the emulator)*: start at once with the maximum, after
  the recommended timeout with the recommended number, after the minimum timeout with the minimum number.
  The wait is counted from the player who waits longest.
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
| gamequeuesavailable | 53 | list, see below |
| gamequeuesjoined | 54 | escaped count, max 0x20; each: 1 bit present + u32 queue CRC (`FUN_00bd9c30`) |

An entry of `gamequeuesavailable` (escaped count, max 0x20): 1 bit present + u32 queue CRC, `QueueAction`
ranged max 5, `GroupPlayState` ranged max 3.

`QueueAction` **on the wire is not the value of the interface**. `FUN_00ce1e60` converts it:

| Wire | Interface | Text | Click |
|---|---|---|---|
| 0 | 0 | GAMEQUEUE_ACTIONTYPE_DISABLED ("Unavailable") | - |
| 1 | 1 | GAMEQUEUE_ACTIONTYPE_REQUIREMENTSNOTMET | - |
| 2, queue is in `gamequeuesjoined` | 3 | GAMEQUEUE_ACTIONTYPE_LEAVEQUEUE | sends 326 with 0, no question |
| 2, queue is not joined | 4 | GAMEQUEUE_ACTIONTYPE_JOINQUEUE | dialog JOINDIALOG_QUEUE, then 326 with 1 |
| 3 | 5 | GAMEQUEUE_ACTIONTYPE_MATCHMAKING | dialog JOINDIALOG_MATCHMAKE, then 326 with 1 |
| 4 | 2 | GAMEQUEUE_ACTIONTYPE_FEATURELOCKED | -, the place on the Atlas shows a lock |

So the server sends 2 for a queue the player may use and never has to choose between join and leave.
The Atlas places look at the queues of their type (`FUN_009b4fb0`): Build Off at type 4 subtype 3,
Gladiator Arena at type 2 subtypes 2 and 1. A place without a queue in the list is unavailable.

`GroupPlayState`: 0 hidden, 1 disabled, 2 enabled. The button asks JOINDIALOG_GROUPPLAY and sends 326
with 2. The client **greys the button out itself** after the click and lights it up only when
`gamequeuesavailable` arrives again. When the server refuses the request it has to send the parameter
again even though nothing changed.

**Invite** (`FUN_007e9570`), the same structure in the parameter and in RPC 328:

| # | Field | Encoding on the wire of 328 |
|---|---|---|
| 1 | GameQueueCRC | 1 bit present + u32 |
| 2 | InviteUUID | optional UUID |
| 3 | TargetInstanceUUID | optional UUID |
| 4 | TimeOutSet | 1 bit |
| 5 | HasExpiryTime | 1 bit |
| 6 | ExpiryTimestamp | u64, **RakNet time of the server in ms**, not Unix time |
| 7 | Accepted | 1 bit |
| 8 | Status | ranged, max 7 (3 bits) |
| 9 | InviteFailureHandled | 1 bit |

How the client uses the status (`FUN_008cfad0`, `FUN_00ce2060`), while `TargetInstanceUUID` is set:

| Status | Status window | Invite dialog |
|---|---|---|
| 0, 1, 3 | "Awaiting accept or decline" with the time left, "Invite expired" afterwards | opens |
| 2 | "Game loading", only when `Accepted` is false | - |
| 4 - 7 | hidden; 7 is the default | - |

- With `Accepted` true the window shows "Waiting for other players to respond" and the time, whatever the
  status is, and the dialog does not open (`FUN_00a705b0`).
- The dialog opens for the component of **any** player the client sees, not only the own one. So
  `clientgamequeuecomponent` has to be sent to its owner alone (`Data/OwnerOnly.txt`), otherwise the leader of a
  group game gets the invites of the members standing next to them.
- The dialog is closed only by its own buttons or its own timer, and when the timer runs out it sends 327
  with 0. It does **not** close when the server clears the invite. 327 carries no invite UUID. If the
  server withdraws an invite early and sends the next one, the old dialog declines the new invite. So an
  invite must stay open until everybody has answered or it has expired, even when it can no longer
  succeed.

### RPCs

| Ordinal | Id | Name | Direction | Fields |
|---|---|---|---|---|
| 324 | `FF CB` | InstanceOpenForMatchmakingNewPlayersState | S -> C | 1 bit, kept in bit 0 of net `+0x208` |
| 325 | `FF CC` | GroupOpenInstanceForMatchmakingNewPlayers | C -> S | see [Groups](Groups#rpcs) |
| 326 | `FF CD` | GameQueueRequest | C -> S | 1 bit present + u32 queue CRC, action ranged max 3 (2 bits): 0 leave, 1 join, 2 play with the group only |
| 327 | `FF CE` | GameQueueRespondToInvite | C -> S | 1 bit present + u32, 1 bit accepted |
| 328 | `FF CF` | GameQueueInviteFailed | S -> C | the invite structure |

The first field of 327 is the queue CRC (`FUN_00799710`). 328 shows
`GAMEQUEUE_INVITEFAILURE_MESSAGE`: not enough players accepted, "re-queuing for the next game". So the
players who accepted go back into the queue with their old waiting time.

### In the emulator

- `GameQueueTable` reads `Data/GameQueues.json`, only Build Off and TDM have `Playable` true.
  `GameQueues` (one per server) holds the waiting players and the invites, checks them every 0.5 s and
  keeps nothing over a restart.
- An invite lasts `InviteTimeoutSeconds` plus the grace. When all have answered or the time is over, the
  match starts if at least the minimum accepted, otherwise it fails: 328 to those who accepted and back
  into the queue, all others are out.
- A player who declined may join again at once. A player who disconnects leaves the queue and declines.
- Group play is open to the leader when at least `MinimumGroupPlaySize` members are online and in no
  match. The leader counts as accepted. If it fails nobody is put into the queue.
- The unlock condition `Condition_FTUE_Unlock_Buildoff` is not checked, because the
  FTUE is not finished.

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
- `AutoRespawn` false, `RespawnEnabled` true, `RespawnDelay` 5 s, spectating while waiting
  (`SpectateDelay` 2 s in TDM, 3 s in CTF), `UseEToRespawnInSpectate` and `UseEToRespawnInFlyCam` true.
  See [Death, spectating and respawn](#death-spectating-and-respawn).
- `LoseGainedInventoryItemsOnDeath` true, `FallingOutOfWorldKillsPlayers` true.
- `KillAssistTimeWindow` 15 s, `KnockOffEdgeTimeWindow` 1 s.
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

All are `MapSize_10x5x10`. The remaining `PVP_*` adventures have `IsDebug` true. The original PvP maps are
not in our data. The emulator uses its own arena, see [Team Deathmatch in the emulator](#team-deathmatch-in-the-emulator).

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

The parameters belong to `clientpvpcomponent`, reader `FUN_00CFF810` (bindings vtable `0x01357150`):

| Parameter | Encoding |
|---|---|
| gamestate | ranged max 9 |
| team1size, team2size, team1noofactiveplayers, team2noofactiveplayers | ranged max 0x20 |
| team1score, team2score, roundwinningscore | ranged max 0xFFFF |
| totalkillsthisround, totalkillsthismatch, the four `numteam*flagstolen*` | ranged max 0xFFFF |
| team1roundswon, team2roundswon, roundsdrawn, matchwinroundpoints | ranged max 8 |
| roundduration, roundclosedtonewplayersbeforeendingseconds | ranged max 0x34BC0 |
| roundendtime | u64, RakNet time in ms |
| mostrecentkill | optional UUID of the killer: 1 bit present, then 128 bits |
| gamemodeclosing | 1 bit |

`gamestate` is the phase. The game mode component fills one list of UI screens per phase
(`FUN_00B30F70` TDM, `FUN_007B1140` CTF, `FUN_00B302E0` SoleSurvivor) and `FUN_0094B880` opens the
list when the parameter arrives (`FUN_0094B500` sets the flag, `FUN_0094B410` runs every tick):

| Value | Phase | Screens |
|---|---|---|
| 0 | none | |
| 1, 2 | waiting for players, preparing | players, 0x1B PVPTeamAssignment ("Joined Red") |
| 3, 4, 5 | countdown | 0x28 PVPCountIn |
| 6 | in game | HUD |
| 7 | round over | players, 0x26 PVPResults |
| 8 | match over | players, 0x26 |

| Screen | TDM | CTF | SoleSurvivor |
|---|---|---|---|
| players | 0x1D | 0x1C | 0x71 |
| HUD | 0x18 | 0x17 | 0x70 |

The screen ids are indexes into the name table at `0x0140C150`.

The screens open every time the parameter is received, also with an unchanged value. The results screen
(`FUN_00926650`) shows a draw as "Victory to Blue". This is a client bug.

### Teams and flags

Team 0 is red, 1 is blue, 2 is no team. `PVPFlagPickup_Red` has `teamindex` 0, `PVPFlagPickup_Blue` 1, the
player has `teamindex` 155 with the default 2. `team1` in the names above is red.

- `teamcomponent.teamindex` is ranged max 2 (`FUN_00BD0380`). The client colours the names, the minimap and
  the shields from it and opens a chat channel for the own team ("/2 Red Team").
- `scorecomponent` `kills`, `deaths` and `score` are full-width u32 (`FUN_00E24570`). The scoreboard (Tab,
  `FUN_00A120D0`) shows kills and deaths.
- The kill banner under the score (`FUN_00A15CA0`, `FUN_00A147C0`) is made from
  [KillOccurred](Health-and-Death).

| Entity | Parameters |
|---|---|
| `PVPBase` | `dimensions` 0, `nodecrc` 1, `oppositeflaginbase` 2, `ownflaginbase` 3, `position` 4, `scale` 5, `teamindex` 6, `yawdegrees` 7 |
| `PVPFlagPickup_Red`, `_Blue` | a pickup with `teamindex` 12 |
| `PVPFlag` | `nodecrc` 0, `teamindex` 1, an empty transform. No use for it was found, the emulator does not create it |

`nodecrc` of all of them is left unset, the client finds the models itself. The flags are resources 1123
`PVP_Flag_Blue` and 1124 `PVP_Flag_Red`, see [Capture the Flag](#capture-the-flag). The posts are resources 1125 `PVP_Post` and
1126 `PVP_Post_Builder`.

### RPCs

- [43 PlayerJoinedPvP](Server-RPCs#43-playerjoinedpvp) and
  [95 PvPPlayerChangedTeam](Server-RPCs#95-pvpplayerchangedteam) feed the chat messages.
- [96 PvPPlayerRequestJoinTeam](Client-RPCs#96-pvpplayerrequestjointeam): 0 red, 1 blue, 2 no team.
- **97 PvPWaitingInfo**, server -> client, `E7`: one u64 (`FUN_00925950`). The reader stands next to the
  window "waiting for players" (`FUN_00925080`), so it is most likely the time the wait ends
  *(inferred)*.
- [257 PlayerHitByAnother](Client-RPCs#257-playerhitbyanother): the victim's client reports the hit.

### Death, spectating and respawn

Health and `isdead` are described in [Health and Death](Health-and-Death). In a team game:

1. The player dies. The client opens the death screen 0x29 (`FUN_008FB590`) with "Defeated!" and a countdown
   of `RespawnDelay`. The screen closes all open screens of its type for good, also the score (0x18).
2. After `SpectateDelay` the server sets `isspectator` of the player aspects. The client moves the body to
   (0, 255, 0) and the camera follows a player, first of the own team, otherwise anyone
   (`FUN_006ED790`, `FUN_00779300`). With nobody to follow it uses the fly camera.
3. After `RespawnDelay` the server clears `isdead` and `isspectator` and moves the player to the base. The
   death screen closes when `isdead` is false.
4. The score comes back only with a new `gamestate`, so the server sends the parameter again to this one
   player after the respawn.

**There is no working "press E" while following a player.** The text and the key belong to the screen 0x27
`ui_pvp_spectator` (`FUN_00927030`), but no code in 36731 that opens it was found, and it does not appear in
the game. RequestRespawn (142) can come from three places: this screen, the button of the death screen
(event `0x01457690`; no button was visible in the test) and the fly camera (`FUN_007733D0`). That is why the
server respawns the player itself although `AutoRespawn` is false. This is an emulator choice; it also
accepts RequestRespawn after the delay.

### Team Deathmatch in the emulator

`TeamMatch` (one per world) and `TeamGameRules` with `Data/TeamGames.json`. The arena
`Data/TeamDeathmatchArena.json.gz` is made by `Tools/maps/make_team_deathmatch.py`: two bases, red in the south
and blue in the north, and a path between them.

- Players are put alternately into red and blue. Before every round the teams are balanced to a difference
  of at most one. A player may change to a team that is not larger.
- **Phases:** waiting up to 60 s, preparing 10 s, countdown 3 x 1 s, the round, round over 10 s, match over
  15 s, then everybody travels home. These times are our own, the data has none.
- During preparation and countdown a player who leaves the base is put back.
- A round ends at 20 points or after 300 s. Two won rounds win the match. After three rounds the match
  ends in any case (our own limit).
- A kill gives the team one point. The killer is the enemy of the last hit; a fall within 1 s after a hit
  counts for the hitter. Other enemies who hit the victim in the last 15 s get an assist. Falling without a
  hit gives no point.
- Team mates cannot hurt each other. Nobody can be hurt outside phase 6.
- After a death the player loses the items gained in the match and keeps the ones brought. After the match
  the inventory from before is restored, job XP stays.
- If only one team is left it wins the match.
- Blocks in the bases cannot be changed, elsewhere only during the round.

XP comes from the grinder challenges in GeoData `JobChallenges` (`GrinderAwards.Experience`). The client shows
the name of the challenge with the XP:

| Challenge | XP | Text | When |
|---|---:|---|---|
| `Grinder_PVPKill` | 75 | Killed {targetname} | each kill |
| `Grinder_PVPCaptureFlag` | 150 | Captured The Flag | each capture |
| `Grinder_PVPLoseMatch` | 38 | Consolation Prize | the team lost a round (`LossType` is `Round`); a draw gives nothing |
| `Grinder_PVPWinMatch` | 75 | Won a match | the team won the match |
| `Grinder_PVPManOfTheMatch` | 188 | Best Player | end of the match, the best player of both teams |
| `Grinder_KillAssist`, `Grinder_LearnRecipe` | 0 | | no XP in the data |

The data does not say who the best player is. The server takes the highest personal score (kills + assists +
2 per capture), then the fewest deaths; with no score nobody gets it. Tested with two clients: two rounds lost,
match won, best player. Not tested: a tie, a draw, the same awards in Capture the Flag.

Tested with three clients and shortened queue times: queue, all phases, sword and bow, team mate not hurt,
kill, assist, score, kill banner, scoreboard, XP, fall out of the world, spectating, respawn, lost items, end
by score, by time and by a team that left, return home. **Not tested:** the change of team (the pause menu
of 36731 shows only Continue, Options and Quit Game, so the request could not be sent), the real queue times with four or more players, first kill and revenge challenges, the block limits in the bases.

### Capture the Flag

#### `clientctfcomponent`

Entity `CaptureTheFlag`. Reader `FUN_00BCF440`, bindings vtable `0x0133ADA4`.

| Parameter | Encoding |
|---|---|
| teamflagdata | escaped count, max 2 (`FUN_00BCF650`): 2 bits, and at 2 one more bit that says whether the real count follows as u32. Always two entries: red, blue |
| flagresetongroundtime, flagresetoncapturetime | seconds, ranged max 0x5A (`FUN_00BCF160`) |

Each entry (`FUN_00BCF7B0`):

| # | Field | Encoding |
|---|---|---|
| 1 | Flag | u32 entity. Its use was not found; the emulator sends the inventory item of the flag |
| 2 | FlagCarrier | u32 entity of the player who holds the flag, 0 for nobody |
| 3 | WorldFlag | u32 entity of the pickup in the world, 0 when there is none |
| 4 | PreviousFlagEvent | ranged max 5 |

| PreviousFlagEvent | Meaning | HUD message (`FUN_00928550`) |
|---|---|---|
| 0 | dropped | "TestPilot has dropped the BLUE FLAG" |
| 1 | taken | "TestPilot has the BLUE FLAG!" |
| 2 | returned to the base | "BLUE FLAG returned to the base" |
| 3 | captured | "TestPilot captured the BLUE FLAG!" and "RED TEAM SCORED A POINT" |
| 4 | exists in the code, never needed | |

The message and the sound (`FUN_007B1360`) come only when the event differs from the one before and either the
carrier changed, or the event went from 0 or 3 to 2, or from 4 to 3; and only in phase 6
(`FUN_006FF060`, client events 0x4D-0x50). The text under the score ("At the base", "with TestPilot!", "On the
ground") follows from the same data.

The HUD looks up the bases by the tracker key `pvpbasekey` and the team (`FUN_007B18D0`) and keeps the result.
It does so only while `WorldFlag` of that team exists, so both bases and both flags must be in the world when
the player enters.

#### `clientpvpbasecomponent`

Entity `PVPBase`. Reader `FUN_00D41C70`, bindings vtable `0x0135DA78`.

| Parameter | Encoding |
|---|---|
| dimensions | x, y, z, each ranged max 9 and one less than the size (1 to 10, `FUN_00CBC470`) |
| ownflaginbase | 1 bit |
| oppositeflaginbase | 1 bit |

`FUN_008E9460` and `FUN_00CF7790` choose the hint at the own flag from `ownflaginbase`: "Bring the enemy flag
here!" or "Defend the flag from enemy capture!" (not looked at in the game).

#### Taking, holding and throwing a flag

1. In the base and on the ground the flag is an ordinary [resource pickup](Resource-Pickups) of the type
   `PVPFlagPickup_*`. `AutoCollectStyleOverride` is `None`, so it is not collected by walking over it: the player holds E for
   about half a second. The client sends `ResourcePickupAction`, the server sets `owningentity`, and the client
   asks to finish the pickup.
2. The client also offers "Pick Up" at the flag of the own team, but does not send it, because
   `AllowSameTeamUse` of the item is false (`FUN_00C49630`). The server checks it too.
3. `EquipInSpecialSlotOverride` is true only for the two flags. Such an item sits in
   **`inventoryentitylist[6]`** (`FUN_008B2D90`), and because it is two-handed the same item is in **slots 0 and 1
   of `equippeditemspecs`**. With the item in slot 6 of `equippeditemspecs` the HUD worked, but the flag was not in the
   hands and could not be thrown.
4. While slot 6 is taken the client refuses every other item (`FUN_00BFD250` returns 6): "You cannot change equipment
   while holding this". `RestorePreviousOnUnequip` is true, so the server puts the items from before back
   into the hands when the flag leaves.
5. The left mouse button runs `ThrowUsedItemAsPickup`: RunActionList with list 1809 in 36731 and the direction
   of the look.

`Tool_PVPFlag` lowers `RunSpeed` and `SprintSpeed` by 2. The client applies this itself; it was not measured.

#### In the emulator

`TeamFlags` adds the flags to `TeamMatch`; the section `CTF` of `Data/TeamGames.json` has the rules. The arena is the one of
Team Deathmatch, the map spec names the adventure 118 `PVP_CTF_Castle`. **The original CTF maps are not in our
data.**

- 3 captures or 600 s end a round, two won rounds win the match, at most three rounds. Phases, teams, damage, respawn
  and leaving are as in Team Deathmatch. Kills give no team points.
- A capture needs the enemy flag inside the zone of 5 x 5 blocks around the own flag, and the own flag at home.
  If the own flag comes back while the carrier waits in the zone, the capture counts at once.
- The flag drops when the carrier dies, leaves or throws it. The throw goes up to 6 blocks and stops at a wall. A
  flag thrown to the own base also counts for the player who carried it last.
- A dropped flag returns after 7 s, a captured one after 5 s, one without ground below it at once.
- Between rounds the flags go home and the hands get their items back.
- `numteam1flagstolen*` counts how often the red flag was taken from its base, `numteam2flagstolen*` the blue one
  *(meaning inferred)*.
- A capture gives the 150 XP of `Grinder_PVPCaptureFlag` ("Captured The Flag"). In the personal score a capture is 2 points, a
  kill and an assist 1.

The zone, the throw distance and the personal points are our own choice, the data has no values for them.

Tested with three clients and shortened times: taking, carrying, throwing, drop by death (also shot by an
enemy), drop by leaving, throw into a hole, both returns, no capture while the own flag is away, captures of both
teams, end by score and by time with the flag in the hands, the second round, results, match end by a team that left, the challenges 1021, 1022 and
1034. **Not tested:** the real queue with four or more players, a capture by a throw, the
speed of the carrier, the challenges for a finished or won round.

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
used by `FUN_009ad450`). What the player sees:

| State | Name | Seconds | Screen |
|---|---|---|---|
| 0 | WaitingForPlayers | 30 | lobby (0x1E) with "Starting in" and Leave Lobby |
| 1 | Begin | 5 | the topic (0x1A) |
| 2 | Build | 600, sound warnings at 60 and 30 s | HUD with topic and time (0x19) |
| 3 | Finished | 5 | "Time's Up" (0x23) |
| 4 | TakePhoto | 30 | HUD and the camera (0x32); after the own `PhotoUUID` is set, a waiting text (0x24) |
| 5 | Visit | 15 per plot, every player walks through all other plots | "Visiting next Island in" (0x20) |
| 6 | Vote | 30 | photos of the others and three tokens (0x1F) |
| 7 | Awards | 30 | Results, after Continue Rewards (0x22) |
| 8 | TooManyQuitters | 1, then the consolation prize | Rewards with an apology (0x21) |

### Entity `BuildOff`

| Parameter | Index |
|---|---|
| currentstate | 0 |
| timerexpirytime | 1 |
| topiccrc | 2 |
| trackerkey | 3 |
| userdatalist | 4 |

- `currentstate` is ranged, max 9.
- `timerexpirytime` is u64, the **RakNet time of the server in ms** when the stage ends (`FUN_00c715b0`
  converts it with the clock difference, `FUN_00cd0340` shows it). Unix time gives an absurd countdown.
- `topiccrc` is 1 bit present + u32, the CRC of the topic name.
- `userdatalist` is an escaped count, max 0x20. Each entry:

| # | Field | Encoding |
|---|---|---|
| 1 | UserUUID | optional UUID, the character |
| 2 | PhotoUUID | optional UUID |
| 3 | Score | ranged, max 0xFF |
| 4 | Rank | ranged, max 0x10; from 1, 0 is no rank |
| 5 | Disqualified | 1 bit, shown red without a rank |
| 6 | CurrentIslandOwner | optional UUID, the owner of the plot this player visits now |

**Leave Lobby** sends [JoinSocialHub](Worlds-and-Travel) with the id of the `BuildOff` entity in place of the player's
own one, so the server has to accept both.

The functions that JSON names lead to (`CompareWithDefault`) read JSON. The bit readers are in the second
vtable of the component.

The photo is an ordinary [NotifyPhotoCaptured](Photos) after the question "Do you want to
keep your photo?"; the server puts its UUID into `userdatalist`.

### Voting

**259 SetBuildOffScores**, client -> server, `FF 8A` (`FUN_00893900`): escaped count, max 3 (2 bits; at 3 one
more bit, and when it is 1 the real count as u32). Each entry: optional UUID of the player voted for,
score ranged max 3 (2 bits). Every player has **3 tokens in total** and Submit works only when all are
placed. All other players are in the list, also with 0; the own building is not offered.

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

### The Rewards window: `delayedrewardslist`

`PVPInventoryComponent` of the player, parameter `delayedrewardslist` (index 44). Without it the window
shows six placeholders. `FUN_00897ab0` takes the last entry of type 0.

| Level | Encoding |
|---|---|
| list | escaped count, max 10 |
| entry | list of prizes, 1 bit present + u32 mail title CRC, 1 bit present + u32 mail body CRC, type ranged max 1 (0 Build Off) |
| list of prizes | escaped count, max 10; each is one present in the window |
| prize | escaped count of stacks, max 8 |
| stack (`FUN_00cd9bc0`) | item spec (`FUN_0085a490`), u32 quantity, u8, escaped count max 8 of 1 bit + u32 |

The u8 and the last list were not read, the emulator sends 0 and an empty list. The two buttons are
"tweet the photo" and BUILDOFF_RESULTS_NEXTGROUPGAME ("Next Round"); in the test both were grey and sent
nothing.

### In the emulator

- `BuildOffMatch` runs one match in a world of the kind `BuildOff`, `Data/BuildOff.json` holds the
  stages, topics, prizes and plots. `Tools/maps/make_build_off.py` makes both that file and the arena,
  because **the original arena is not in our data**: six plots of 40 x 40 blocks with a floor that can be
  dug 3 deep, and chests with all building items in front of each. The layout is ours. `Flag_A` is among the
  items because challenge `QC_BuildOff_04a` asks for five placed flags.
- The chests are unlimited like those of the [blueprint studio](Blueprints), a taken stack never runs
  out. The client names the item of the chest when it is dragged straight to the hotbar, so the server
  replaces that UUID with the one of the player's own copy.
- The own inventory is put aside like in the studio and comes back at home. XP, mail and the wallet are
  real.
- Blocks can be changed only in the Build stage and only on the own plot.
- Less than 3 players before Vote ends the match with state 8 and the consolation prize for those who
  stayed. Leavers get nothing.
- Players with the same score share the rank. A player who did not vote is disqualified and gets the
  consolation prize without XP.
- The photo stage ends early when all have a photo, the vote when all have voted.
- The challenges with the action `BuildOff` count the match and the rank (`RankRequired`), `Place` with the
  adventure `PVP_Build_Off_Arena` counts blocks. `FriendsRequired` of 02a is not checked. Build Off quests
  are not offered as daily quests.

Checked in game with three clients: join and leave, invite, decline, expired invite, group play, all
stages, building on the own plot (also with a block dragged from the chest straight to the hotbar), refused
digging on another plot, no damage between players, visits, votes, results with a disqualified
player, prizes, a player who leaves and one whose client is killed, the way home with the own items.

**Not checked in game:** four to six players, crafting in the arena beyond opening its window. A server restart ends the match without prizes, the players come back to the hub.

`BuildCompetitions` is a different, older feature with NPC judges and a single tutorial competition.

## Leaderboards

Moved to [Leaderboards and Races](Leaderboards-and-Races).

## Order of implementation

1. Done: queues with Build Off.
2. Done: the stages, photos, visits, votes and prizes.
3. Done: damage between players with teams, respawn and spectating, TDM.
4. Done: CTF.
5. Done: [leaderboards and races](Leaderboards-and-Races), the PvP and race activities of published islands.

## Open questions

- What the client does with `Flag` in `teamflagdata` and with the entity `PVPFlag`.
- The names of the invite statuses, the fields of 132.
- What opens the spectator screen 0x27 in other builds.
