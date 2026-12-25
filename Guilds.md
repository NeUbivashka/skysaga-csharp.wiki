# Guilds

A guild is a named group of characters with one leader, a member limit, its own chat channel and its
own islands. The client keeps the state of the local player's guild in a component of the player
entity, asks the social graph over HTTP for everything it shows, and uses RPCs 308–316 for the
actions.

**Status in the emulator:** creation, invitations, leaving, removal, the member limit, guild islands,
the island deed shop and the guild chat channel are implemented and were checked with two clients on
2026-12-25, see [Tests](#tests). What is missing is listed under [Not done yet](#not-done-yet).

## Data

| Where | What |
|---|---|
| `Biomes[].InitialGuildIsland` | map spec of the starter island for that biome |
| `MapSpecs[]` `MapSpec_Guild_Island_Flat_Adventure_{Arctic,Desert,Forest,Jungle}` | the four guild islands: biome (Arctic is `Mountain`), adventure `Guild_Island_Flat_Adventure` (wire 82), size `HomeIsland_6x4x6`, palette, `TotalValue` 5000 |
| `Resources` `GuildIslandCreator` (index 636, stack 1) | the title deed. Its teach item is the name CRC of a **map spec** |
| action `CreateGuildIsland` (index 77, category `CreateGuildIslandAction`) | what using the deed runs, action list 1494 |
| `GameMode_GuildIsland` | players may create devices, may not damage devices or players, respawn after 5 s |
| `HUB_NPC_GuildManager` (Chala) | opens the creation window, or the member limit window for a leader. Locked by `Condition_FTUE_MeetExplorerTeam`, that is the job challenge `FTUECOFL_Complete_ChildQuests` |
| `HUB_NPC_GuildShop` (Kora) | sells island deeds; narrative and overhead marker need `Condition_IsGuildLeader` |

The data has no creation price, no member limit table, no stock for Kora and no name rules. Those are
emulator choices, see [Rules](#rules).

## In the client

### Player components

`clientguildcomponent`:

| Binding | Encoding |
|---|---|
| guildid | optional UUID (1 bit present, 128 bits) |
| guildleaderuuid | optional UUID |
| characterrank | 8 bits, 0 = leader |
| upgradedata | three full-width u32: MemberLimit, SoftCost, HardCost |

`upgradedata` describes the **next** purchase: outside a guild SoftCost is the price of creating one,
inside a guild it is the next member limit and its price. MemberLimit 0 means the maximum is reached.

`clientislandrestrictioncomponent` holds `homeislandcount`, `blueprintstudiocount` and
`guildislandcount`, one full-width u32 each. The client compares them with a maximum of 0xFFFFFFFF, so
there is no limit.

A change of `guildid` makes the client request the guild over HTTP and join (or leave) the IRC channel
`#guild_<uuid>` by itself (`FUN_0095B300` → `FUN_0095B580`). Syncing the **same** `guildid` again repeats
the HTTP request. There is no other way to refresh the member count and the current limit, so the server
must resend `guildid` to every member after a join, a leave, a removal and a limit increase
(`ClientGuildComponent.ReloadGuild`).

### Name and tag above a player

`BehaviourOverheadUI_Player` draws the name, title, health bar and `[TAG]` (`FUN_007AC360`,
`FUN_00949070`, tag from `FUN_0095B600`). The tag comes from that player's `guildid` and the same HTTP
request (`PLAYER_NAME_DETAILS_GUILD_TAG`). The plate is drawn only when:

- the entity has these components: `TeamComponent`, `OwnerComponent`, `CharacterStateComponent`,
  `CharacterCustomisationComponent`, `ClientPlayerAspectsComponent`, `ClientNodeComponent` and
  `ClientPlayerNameComponent` (`FUN_007AC0B0`), and `IsLocal` is not set;
- the `Player` entry of GeoData `OverheadUIConfig` holds for the **viewer**: `Condition_OldCity_Complete`,
  that is the job challenge `OldCity_Complete`. A viewer without it sees no player names at all.

A character created now starts with that challenge done, and the end of the Old City adds it. A save from
before the list was extended (80 completed challenges instead of 156) lacks it and also cannot open
Chala's window. For testing: `!quest OldCity_Complete`, then travel to another world; the command starts
an Old City dialogue that the change of world closes.

### Windows

- The guild window (G) opens on "My Guild". "Player's Rank" always shows "-".
- The members tab says "N Members, 0 Online": the online counter (`+0x228`) is only ever set to zero
  (`FUN_00A732A0`), so no server data can change it.
- An open "My Guild" window is not redrawn after creating a guild or raising the limit; it shows the new
  values when reopened. Chala's limit window is redrawn at once.
- Holding E on a player opens the profile. Its guild button is "Guild Invite" for a player without a
  guild, "Remove from guild" for a member and "Guild Info" for a member of another guild, so the client
  never invites somebody who has a guild.
- "Join" on a member who is on a guild island is refused by the client.
- Leaving asks for no confirmation.

### HTTP

`GET /api/social-graph/guilds/<uuid>` (reader `FUN_0095BC20`) returns the fields at the top level:

| Key | Type |
|---|---|
| leader | character UUID |
| createdSeconds | Unix time |
| name, description, tag | string |
| memberCount, memberLimit | int |

`POST /api/social-graph/guilds/members/list/info` has `guildUuid`, `viewingCharacterUuid`,
`firstResult`, `pageSize` (128) and `filter {nameStartsWith, includeFriends, online}` in `params`, and
expects `{"total": n, "characterOnlineData": [{"characterUuid": …}]}`.

The profile batch ([Social Graph](Social-Graph)) has three more keys in `characterOnlineData`:
`guildUuid`, `guildName`, `guildRank` (int).

`GET /api/persistent-record/worlds/listforowner/<guild uuid>` (`FUN_00966410`) lists guild islands. A
world card (`FUN_00A53410`) with `ownerType` `"G"` is a guild island, `"C"` a character's. Edit
(`FUN_00967810`) is offered to every member whose guild is the owner, except in the current world;
Visit (`FUN_00967920`) needs a published island; Publish (`FUN_00967B40`) needs the leader.

`ServerInfo.ServerOwnerGUID` must be the **guild** UUID on a guild island: the placement check
`PLACE_HOME_AND_GUILD_ISLANDS_ONLY` compares it with the player's guild.

## 308 GuildCreate

Client → server. Stub `FUN_0095C5C0`, from the creation window `FUN_00A75300`.

| Field | Encoding |
|---|---|
| name | string |
| description | string, at most 140 characters |
| tag | string, at most 4 characters |
| biome | 1 bit present, then full-width u32: name CRC of the biome of the starter island |

## 309 GuildIncreaseMemberLimit

Client → server (`FUN_0095C9F0`): guild UUID.

## 310 GuildLeave

Client → server (`FUN_00A71D10`): guild UUID. The client sends it only for a member who is not the
leader, or when the guild has fewer than two members.

## 311 GuildInvite

Client → server (`FUN_009F6210`): guild UUID, inviter UUID (own character), target UUID. Only rank 0
gets the button.

## 312 GuildRemove

Client → server (`FUN_009F6630`): guild UUID, target UUID. Only rank 0 gets the button.

## 313 GuildOperationResult

Server → client. Handler `FUN_007D44C0`, reader `FUN_007F55E0`.

| Field | Bits | Encoding |
|---|---|---|
| operation | 4 | ranged, max 8 |
| guild | 1 + 128 | optional UUID |
| result | 32 | i32, full width |

| Operation | Meaning |
|---|---|
| 0 | create: ends the waiting state of the window, opens the guild view on success |
| 1 | increase member limit: ends the waiting state |
| 6 | raised by the client itself when guild data is refreshed |
| others | not told apart by the client; the overview tab (`FUN_00A71A40`) reloads on any success |

Result 0 is success and shows nothing. 24003 and 24022 open the "name in use" and "tag in use" popups.
Any other value opens an error dialog with `WEBSERVICE_HTTP_ERROR_MESSAGE_<result>`:

| Result | Meaning |
|---|---|
| 21024 | the character is not in a guild |
| 24003 / 24022 | name / tag in use |
| 24004 | information missing |
| 24005 | name or tag of the wrong size |
| 24006 | profane |
| 24007 | already in a guild |
| 24008, 24011 | no permission |
| 24009 | wrong recipient |
| 24013 | internal error |
| 24020 | being updated elsewhere |
| 24023 | guild is full |
| 24024 / 24025 | name / tag required |

## 314 GuildNotification

Server → client. Handler `FUN_007D4610` → `FUN_0095B660`, reader `FUN_007F50E0`.

| Field | Bits | Encoding |
|---|---|---|
| kind | 3 | ranged, max 6 |
| guild | 1 + 128 | optional UUID |
| guildName | | string |
| playerName | | string |
| character | 1 + 128 | optional UUID |

| Kind | Shown as |
|---|---|
| 0 | invitation window; `playerName` is the inviter. It closes after 60 s or when an NPC dialogue starts, and closing sends 315 with accepted = 0 (`FUN_008BEA50` → `FUN_0095BA10`) |
| 1 | you were kicked |
| 2 | `playerName` declined your invitation |
| 3 | `playerName` joined |
| 4 | `playerName` left |
| 5 | `playerName` came online |

Kinds 2–5 are lines in the chat window. The members tab (`FUN_00A730C0`) reloads on 1, 3 and 4.

313, 314 and 316 have to arrive after the entity sync of the same change, otherwise the client handles
them with the old `guildid`. The emulator queues them with `PlayerConnection.SendAfterSync`.

## 315 GuildInvitationResult

Client → server (`FUN_0095CD70`): guild UUID, 1 bit accepted.

## 316 ExtraGuildIslandCreated

Server → client (`FUN_007D2110`, reader `FUN_007F3C30`): UUID of the new island. Opens the island
browser on it; if the list lacks the island, the browser requests it again.

## In the emulator

| Part | Where |
|---|---|
| tables `guilds`, `guild_members`, `guild_invites`, `worlds.map_spec` | migration `20261225010000_Guilds` |
| actions and notices | `Managers/Player/Guilds.cs`, `Database/GuildStore.cs` |
| prices, limits, codes | `Managers/Player/GuildRules.cs` |
| map specs | `Data/MapSpecs.txt` from `Tools/maps/make_map_specs.py`, read by `MapSpecCatalog` |
| island map | `Data/GuildIsland.json.gz` from `Tools/maps/make_guild_island.py` |
| HTTP | `SkySaga.Auth/Api/SocialApi.cs`, `WorldsApi.cs` |

### Rules

These are emulator choices except the deed price, which is the map spec's `TotalValue`:

- Creating a guild costs 5000 Coins and includes one island in the chosen biome (Forest when none was
  sent). A lack of money answers 24008, since the client has no code for it.
- The name has 2–32 characters and the tag 1–4. Both are unique regardless of case. There is no
  profanity list.
- Member limits: 10, then 25 (2500 Coins), 50 (5000), 100 (10000).
- Only the leader invites, removes, raises the limit and creates islands. The client has no RPC to
  pass on leadership, so the leader can leave only as the last member. That deletes the guild; its
  island rows are kept but nobody can enter them.
- An invitation is stored until it is answered and is shown again on every entry into gameplay. In the
  hub the greeting dialogue starts about 25 s after the entry and declines it, see kind 0. Joining
  any guild deletes the others. A blocked inviter gets 24009.
- Operation numbers sent by the server beyond 0 and 1: leave 2, invite 3, remove 4, invitation 5.
- "Came online" is sent on a login, not on a change of world.

### Islands

A guild island is a world of kind `GuildIsland` with the guild as owner and Guild access for visiting
and building. One flat template serves all biomes: its blocks are generic slots (`TopLayer`,
`Rock_1`, …) that the palette of the map spec turns into the biome's blocks. It has no ore veins,
mailbox or cave display. A member who is removed while standing on it loses the build rights and is sent
to the hub.

Kora sells one deed per map spec for 5000 Coins, without a stock limit. Using a deed creates the island,
consumes the deed and sends 316; when the player is not a leader nothing is consumed.

### Chat

The IRC server lets only members join `#guild_<uuid>` (reply 473 otherwise), and drops a member from
the channel when they leave or are removed. The client may send JOIN again for a channel it is already
in; that must be ignored. In the chat window the channel is `/3 Guild`. See [Chat](Chat).

## Tests

Checked with two clients: creation (the 5000 Coins are taken), a name in use, both limit windows, invite,
decline, accept, leave, removal while standing on the guild island, disbanding by the last member, chat
in both directions, tag above players including its disappearance after leaving, members tab, Kora's shop,
using a deed, travel of the leader and a member to the islands, a leader and a member placing a block, a
deed used by a member ("You need to be a guild leader to create guild islands", nothing is created), and
the guild and a pending invitation surviving a server restart.

Also checked (2026-12-25): a tag in use is refused regardless of case ("The guild tag is already in use"); the
limits 50 and 100, at 100 the button to raise it disappears; a member removed while offline logs in to the hub
and is refused the guild chat channel. The "came online" notification is sent at login (seen in the server log
only).

Implemented but not tested in game: a full guild, how the "you were kicked" notice looks, and reply 473 for a
stranger joining the channel.

## Not done yet

- A profanity check for names.
