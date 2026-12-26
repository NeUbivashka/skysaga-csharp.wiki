# Groups

A group is up to six players who share a chat channel, see each other's health on the HUD and
follow the leader between worlds. The game server owns the group. The client reads it from the
player's `ClientGroupComponent` and asks the web API only for the leader's name.

Checked in the 36731 client with two clients: invite, accept, HUD, group chat, following the
leader into an adventure, a member's death, kicking, and a server restart.

## RPCs

UUIDs are the optional client UUID: 1 bit present, then 128 bits (`FUN_007B0D70`).

| Ordinal | RPC | Direction | Payload | Send stub |
|---|---|---|---|---|
| 317 | GroupRequest | client → server | invited character | `FUN_009F5E90` |
| 318 | GroupRequestReject | client → server | invite UUID twice | `FUN_009D8090` |
| 319 | GroupRequestAccept | client → server | invite UUID twice | `FUN_009D7CC0` |
| 320 | GroupLeave | client → server | empty | `FUN_0090D040` |
| 321 | GroupKickPlayer | client → server | group UUID, character | `FUN_009F5AC0` |
| 322 | GroupJoinLeader | client → server | empty | `FUN_008EDC10` |
| 323 | GroupNotification | server → client | kind, character, group | handler `FUN_007D43E0` |
| 325 | GroupOpenInstanceForMatchmakingNewPlayers | client → server | empty | `FUN_00890E90` |

- 318 and 319 are sent by the confirm dialog (`FUN_008ED180`), which passes the invite UUID for
  both fields. The group UUID is not in the packet.
- The client also sends 318 by itself when the dialog closes without an answer, for example when
  the player travels to another world while the invite is on screen.
- 325 belongs to the game queue: the leader opens the lobby of an [end-game dungeon](End-Game-Dungeons) to other players.

### 323 GroupNotification

Kind is ranged with max 10 (4 bits). The first UUID is the character the notice is about: the HUD
looks it up among the member rows (`FUN_008ED270`).

| Kind | Meaning | Client reaction |
|---|---|---|
| 1 | invite received | group window refresh, only if it shows invites |
| 2 | invite accepted | HUD row state AcceptedInvite (3) |
| 3 | invite declined | HUD row state DeclinedInvite (4), group window refresh |
| 4 | member left | stops the follow countdown; no HUD row |
| 6 | leader moved | starts the follow countdown |
| 7 | member dead | HUD row state Dead (0) |
| 8 | member needs help | HUD row state NeedsHelp (1) |
| 9 | member normal | HUD row state Normal (5) |

Kinds 0, 5 and 10 have no reaction. The names are ours: the client keeps only the HUD state names
(`0x012E64F0` onwards). The meaning of kinds 1, 4 and 6 comes from what the client does with them.

## ClientGroupComponent

Bindings vtable `0x01354D74`, reader `FUN_00CD4310`, writer `FUN_00CD4740`, name lookup
`FUN_00AB1440`. Lists use the escaped count with max 6 (3 bits).

| Sync | Binding | Parameter | Encoding |
|---|---|---|---|
| 65 | 0 | groupuuid | optional UUID |
| 59 | 1 | groupisactive | 1 bit |
| 62 | 2 | groupmemberlist | list of member UUID and name (string) |
| 63 | 3 | groupoutgoinginvites | list of character UUIDs |
| 58 | 4 | groupincominginvites | list of invite UUID and group UUID |
| 60 | 5 | groupleaderuuid | optional UUID |
| 61 | 6 | grouplocalcharacteruuidlist | list of member UUID and full-width u32 entity id |
| 64 | 7 | groupteleportdata | InstanceUUID, GroupUUID, u64 TimeoutTimestamp |

- A player counts as grouped only when `groupuuid` is set **and** `groupisactive` is on
  (`FUN_00CD2330`).
- The member list includes the player and the leader. `FUN_008ECC80` gives every entry a HUD row,
  and the group window puts the leader in a separate row (`FUN_0090C950`).
- The local list holds the members in the same world. It binds a HUD row to an entity, which is
  where the health bar comes from (`FUN_008ECE60`). The level is not the member's: `FUN_008EC6F0` reads the job rank of the
  **local** player (`+0x80`) for every row that has an entity, so all rows show the viewer's own rank. This is a bug of the client.
- The confirm dialog opens when `groupincominginvites` **changes**. A list that is already filled
  in the player's EntityAdd does not open it, so pending invites must be sent after the player is
  in the game.

## Invites

1. "Invite to group" on a profile sends 317. The button is grey while an invite is out.
2. The client of the invited player takes the first incoming invite it has not answered
   (`FUN_009D75C0`) and asks `POST /api/persistent-record/groups/info` with
   `{"params": {"groupUuid": <group>}}` (`FUN_008EDF20`).
3. The answer handler `FUN_008ED040` reads `leader.characterName` and shows "{playerName} has
   invited you to join their group!". Without an answer no dialog appears.

```json
{"result": {"leader": {"characterUUID": "...", "characterName": "TestPilot"}}}
```

An unknown group is error `11093` ("The group does not exist").

## Following the leader

Notice 6 stores a deadline 30 000 ms ahead (`0x0130845C`, `FUN_009D7A20`) and opens the "Follow
Group" dialog (menu `0x50`). Follow, or the countdown reaching zero, sends 322. Cancel sends
nothing. The server then moves the player to the leader's world. An adventure must therefore
accept the members of its owner's group.

## HUD rows

Each row has a state and a 10 second timer. A notice with a lower state number replaces the
current one at once. Any other notice waits in a queue until the timer runs out
(`FUN_008EC110`).

Applying a state clears the row's entity binding, so the health bar disappears until the local
list changes again. For a death this gives the following order:

1. Send kind 7 and remove the player from everyone's local list.
2. Send kind 9 when the player respawns. The client applies it 10 seconds after the death at the
   earliest.
3. Put the player back in the local list after that moment.

## Emulator

Code: `Managers/Player/Groups.cs`, `Database/GroupStore.cs`, `Components/ClientGroupComponent.cs`.
Tables: `player_groups`, `player_group_members`, `player_group_invites`. The group info endpoint is
in `SkySaga.Auth/Api/SocialApi.cs`.

These rules are the emulator's choice. The client has no data for them:

- The group is created by the first invite and becomes active when someone accepts.
- Only the leader invites. Members and open invites together may not exceed six.
- A player who is already in an active group cannot be invited or accept.
- When the leader leaves, the member who joined first after them becomes the leader. A group with
  one player left is removed.
- 321 for a player with an open invite takes the invite back.
- The follow notice is sent when the leader enters a world the member may visit.
- The player returns to the local list 1 second after the client applied the respawn notice.
- `groupteleportdata` is always empty. No reader of it was found on the follow path.

Not implemented: kind 8.
