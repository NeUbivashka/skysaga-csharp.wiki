# Chat

The in-game chat is plain IRC. `ServerInfo` gives the client `ChatHost` and `ChatPort`; the
emulator runs its IRC server on port 444 in the game server process.

## Login

The chat thread is `FUN_00C6EE80`. After the TCP connection it sends:

```
HELLO
NICK <character name>
USER <character uuid> 8 * :ProjectV-IRC Client
```

The server answers `001` to finish registration. The chat manager then reports ready
(`FUN_00C6FF90`) and the client joins `#world_<world uuid>`. Other channel name formats in the
client: `server%s`, `guild_%s`, `group_%s`. The client joins `#guild_<guild uuid>` when the `guildid` of its
player is set; the emulator lets only members in ([Guilds](Guilds#chat)).

The channel labels come from `FUN_007CED90`. The world channel is always shown as
`CHAT_ISLAND_CHANNEL_NAME` ("Island", UI hash `0x0EC4F5B4`), so `[/1 Island]` is the original
label, also in the hub. When the value at `+0x10C` of the chat manager is 4, the client also opens a
second channel whose name and label are `CHAT_CITY_CHANNEL_NAME` (UI hash `0x5537C791`). That value
is set on entering GameState_Gameplay (`FUN_0080E730` → `FUN_007CEA30`): 0x10 by default, otherwise
a field of a record the client holds at net `+0x102C` (which one has not been traced yet).

Messages go out as `PRIVMSG #<channel> :<text>` (`FUN_00C70570`) and whispers as
`PRIVMSG <nick> :<text>`.

Several clients can log in at the same moment, each on its own thread. The emulator keeps clients
and channels in concurrent dictionaries, sends to one client one line at a time, and an old
connection that closes late does not remove the new connection with the same nickname. With plain
dictionaries three simultaneous logins left the server without answers.

## Help text on the first message

The chat screen's constructor (`FUN_008FC0F0`) sets `+0x6EE0`. The first message added to the
window afterwards (`FUN_008FCEB0`) clears it and first prints the help block
(`FUN_008FE730`: "Welcome to SkySaga chat", the commands and the channel hint). The channel
list ("You are in the following channels", `FUN_008FE830`) is printed the same way when
`+0x6EE1` is set. The screen is rebuilt on every entry into gameplay, so the help appears once
per world; the server does not trigger it.

## Opening the input box

The chat window is screen 0x2C (`ui_chat_v3`, constructor `FUN_008FC0F0`). It is opened with the
other gameplay screens when the client enters GameState_Gameplay (`FUN_0080E730`).

Enter opens the input box (`FUN_0078F030` → `FUN_008FC9E0`) when:

- no open screen has flag bit 3 set (ScreenManager `+0xEBC`),
- screen 0x2C is open and its input is not already active (`+0x6EE2`),
- the feature Chat (2) is unlocked.

## Sending needs a permission

When Enter submits the text, `FUN_008FE540` checks the player's permission set for
`game.default.chat.instance` (`FUN_008FFE70`). Without it the text is dropped silently and
nothing is sent. Commands typed with a leading `/` go through `FUN_008FD350`, which checks
`game.default.chat.whisper` for whispers.

The set is the `permissions` binding of `clientplayeraspectscomponent` (reader case 0xF of
`FUN_00C75410`, list reader `FUN_00C75D90`):

| Field | Bits | Encoding |
|---|---:|---|
| count | 5 | escaped count, escape 16 |
| per permission | 33 | presence bit, then the full-width UI hash (`FUN_006E4CA0`) of the name |

The client binary-searches the set (`FUN_00C2BFF0`), so the hashes must be sorted ascending,
as for the [unlocked feature set](Feature-Unlocks-and-HUD).

### Permission names

Table at `0x013569AC`:

| Default | Staff and special |
|---|---|
| game.default.item.sell | game.rwstaffmember |
| game.default.item.buy | game.skysagateam |
| game.default.friend.add | game.vipmember |
| game.default.guild.create | game.visitAllIslands |
| game.default.guild.join | game.visitAllPlayers |
| game.default.photo.upload | game.gm.gmMode |
| game.default.island.publish | game.gm.hidePresence |
| game.default.blueprint.publish | game.gm.travelInvisibly |
| game.default.chat.instance | game.pvp.access |
| game.default.chat.whisper | |

The emulator grants the default permissions and `game.pvp.access`.

## Server chat commands

The emulator runs a message that starts with `!` as a command, on the game tick, and replies
only to the sender. Commands: `!help`, `!heal`, `!kill`, `!tp <x> <y> <z>`,
`!give <item> [count] [material]`, `!spawn <creature> [count]`. `!spawn` places creatures on the first
solid voxel along the player's look direction, up to 64 voxels away. The material of `!give`
replaces the item's primary material, for example `!give Keystone_Fragment 5 Desert` for a
desert adventure cost.
