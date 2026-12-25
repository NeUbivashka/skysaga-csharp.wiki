# Worlds and Travel

How the 36731 client moves between worlds, and how the emulator hosts many worlds in one game
server process.

## Client side: leaving a world for another

The client never picks a game server by itself while in a world. The server tells it where to go
with two RPCs, sent in this order on the current connection:

1. **RPC 140 TransferToServer** (server to client). Handler `FUN_007D2E20`, registered by
   `FUN_007DDEF0`. It only stores the destination in the network client's endpoint record
   (`FUN_007CE4A0`): world UUID, server UUID, host string, port (16 bits are kept), token blob.
   Nothing else happens yet.
2. **RPC 35 TeleportBegins** (server to client). It is not in the
   [client handler table](RPC-Ordinals#client-handlers): every game state registers it for
   itself when entered. The base game state's enter function (`FUN_009644F0`) calls
   `RPC_Register_TeleportBegins` (`FUN_00964C00`, ordinal `0x23`) with
   `RPC_TeleportBegins_Handler` (`FUN_00964BA0`). The handler sets bit `0x02` of the state's
   flags at `+0x38` and passes its argument to `FUN_007176F0`.

From there the client leaves on its own:

- The base state update (`FUN_00964010`) sees bit `0x02`, starts the level unload and, unless
  the teleport screen (UI `0x42`) is still playing, sets bit `0x04`. With bits `0x01` and `0x04`
  set it switches to game state `0xC` UnloadWorld (`FUN_00718D00(0xC)`).
- UnloadWorld's update (`FUN_0080F9A0`) switches to state 3 when the unload is done.
- State 3 (`FUN_0080C580`) checks that no shutdown is pending (`DAT_01440E98 + 0x70` clear) and
  that the endpoint record has a port (`FUN_007CE640`). If so it frees the old network client
  and switches to state 4, ConnectToServer.
- ConnectToServer (`FUN_0080CDF0`) creates a new network client to the stored host and port and
  logs "Creating a client to connect to server". The usual handshake follows
  ([Connection](Connection)), including RPC 85/86 ([Authentication](Authentication)).

Game state numbers used above: 3 after unload, 4 ConnectToServer, 5 LoadWorld, 9 Gameplay,
`0xC` UnloadWorld, `0xE` CharacterCreation.

### Departure animation

Before TransferToServer and TeleportBegins, the emulator plays the player's teleport animation. It
runs when the current world and the destination are both an Island, Hub or Adventure
(`WorldTravel.HasDepartureAnimation`), so the FTUE and character creation travel at once.
Tested in game: the animation plays and the travel follows.

1. `WorldTravel.Request` calls `PlayerConnection.BeginAnimatedWorldTravel`.
2. It sets `TeleportingMethod` to 1 and sends an [EntitySync](Entity-Sync) of that one parameter to the
   owner. The parameter belongs to `clientplayeraspectscomponent`, sync index 156, ranged max 4, default 0.
   The enum is `pv::component::TeleportingMethod`, its reader `FUN_00ADB360`.
3. It sends [EntityEvent](Server-RPCs#74-entityevent) `0xA4` on the player.
4. `PlayerConnection.Tick` waits 2500 ms, then calls `WorldTravel.Send`, which does the travel described
   above. It checks first that the character and the world are still the same.

While the travel is pending, `Request` answers further travel requests with success and does nothing.
The player can still move and act during those 2500 ms.

| Value | Status |
|---|---|
| Method 1 | found by testing, the enum's value names are not known |
| Event `0xA4` | found by testing, name not known (CRC `0x3515294E` in the event table) |
| 2500 ms | emulator choice, the length of the animation was not read from the client |

What the client does with these values was not traced. `TeleportingStartTime` (sync index 157) belongs
to the same component and is not sent. The client's sound catalogue has `Play_player_teleport_leaving`
and `Play_player_teleport_arriving`, and the effect names `Env_Teleport_Out` and `Env_Teleport_In` are
in `FUN_0083CE40`.

Only the player leaving gets these packets, so other players do not see the animation. The player
entity is rebuilt in the destination, so `TeleportingMethod` is never reset.

Things that are **not** a world change:

- RPC 0 QuitGame sets `+0xE8` on the network client; `ClientNet_Tick` (`FUN_007D0430`) then sets
  the shutdown flag (`DAT_01440E98 + 0x70`) and the game quits ("ShuttingDown").
- Losing the connection opens the lost-connection dialog (UI `0x2F`).
- The "return to menu" path (`FUN_00715E10`) clears the endpoint record (`FUN_007CE550`) before
  unloading.

### TransferToServer and TeleportBegins payloads

The emulator writes (taken from PR #28, the client accepted it in the author's tests; the reader
was not decoded field by field):

| RPC | Field | Encoding |
|---|---|---|
| 140 | world UUID | optional UUID |
| 140 | server UUID | optional UUID |
| 140 | host | string, the host the client used for this connection |
| 140 | port | full-width u32; the client keeps the low 16 bits |
| 140 | token | u32 big-endian length, then the bytes; the emulator sends none |
| 35 | spec | the destination's MapSpec, encoded as in MapDefinition |

## Client side: asking to travel

`FUN_007B7550` sends the travel requests. After sending it opens UI 99 (teleport pending).

| Case | RPC | Sender | Payload |
|---|---|---|---|
| 0 | 137 RequestWorldTeleport | `FUN_007B9A60` | optional UUID (world), full-width u32 triggering entity, then further fields the emulator does not read |
| 1 | 134 JoinSocialHub | `FUN_007B91F0` | full-width u32 triggering entity |
| 2 | 135 JoinDestinationSelectionWorld | `FUN_007B85E0` | full-width u32 triggering entity |
| 3 | 133 JoinHomeWorld | `FUN_007B8990` | full-width u32 triggering entity |
| 4 | 136 RequestAdventureStart | `FUN_007B95A0` | not decoded yet |
| 5 | 132 JoinPvPWorld | `FUN_007B8D40` | not decoded yet |

The triggering entity is the player's own entity.

## Emulator: many worlds in one process

One game server process listens on one UDP port (42069) and holds any number of worlds. A world
is a `WorldInstance` with its own chunks, entities, creature AI, connections and tick. Static
game data (entity templates, tables) is loaded once per process and shared.

- A connection starts without a world. On ClientConnected the server reads the character UUID
  the client sent, picks the world for that character, loads it if needed, and joins the
  connection to it before sending ServerInfo and MapDefinition.
- SetUserToken must name the account that owns that character, otherwise QuitGame.
- Travel within the process is TransferToServer to the same host and port, then TeleportBegins.
  The character's `current_world_id` is set first, so the reconnecting client lands in the
  destination.
- Each loaded world is ticked separately; an exception in one world's tick is logged and does
  not stop the others. An empty world is not ticked.
- A world with no players for 2 minutes is unloaded, except the hub.
- Chat (IRC on port 444) stays in the process; `!` commands run in the world of the player whose
  name matches the IRC nickname.

### World kinds

| Kind | Instances | Map | Saved | Build |
|---|---|---|---|---|
| CharacterCreation | one per player, in memory only | template | no | no |
| Ftue | one per player, in memory only (not routed to yet) | template | no | yes |
| Hub | one, a row in `worlds` | template, always the current file | no | no |
| Island | one per owner, a row in `worlds` | the template version taken when it was created | voxel edits, devices, checkpoints | by access |
| Adventure | one per request, owned by the player who started it | template | no | yes |

Templates per kind are listed in `Data/WorldTemplates.txt` (`<Kind> <template>`, the template
is `Data/<template>.json` or `.json.gz`):

| Kind | Template |
|---|---|
| CharacterCreation | `TestZoo` |
| Ftue | `ftue` (`Bundled/36731/Worlds/ftue/WorldMap.json`) ; see [FTUE start](Test-Maps#ftue-start-in-the-old-city) |
| Hub | `SocialHub` |
| Island | `TestZoo` |
| Adventure | `TestZoo` |

`SocialHub.json` is a placeholder map built by the author of PR #28, not an original map.

### Template versions

An island is a snapshot of its template. When an island is created, the template file's bytes are
hashed (SHA-256, lowercase hex) and stored once in `map_templates` (gzip) under that hash; the
island keeps the hash in `worlds.template_version`. Its voxel edits, devices and checkpoints are
stored on top. Changing the template file later creates a new version for new islands only.
Worlds without a version (the hub, instances, islands from before versions existed) load the
current file, and a world loaded from a file reloads when the file is saved.

### Which world a character enters

1. The character's `current_world_id`, if that world is loaded or is a row in `worlds`, and the
   character may visit it.
2. Otherwise the hub when the character is customised, or a new CharacterCreation instance when
   it is not. The choice is written to `current_world_id`.

An instance that was unloaded no longer exists; its id falls through to rule 2.

### Travel requests

| Request | Destination (emulator choice) |
|---|---|
| JoinDestinationSelectionWorld | the hub: in the story, character creation ends in the city |
| JoinSocialHub | the hub |
| JoinHomeWorld | the character's island, created from the Island template on first use |
| RequestWorldTeleport | the named world, if it exists and the character may visit it |
| [RequestAdventureStart](#requestadventurestart-136-ff-0f) | a new Adventure instance with the requested spec |

A request is ignored if the triggering entity is not the sender's player or the destination may
not be visited. An ignored request leaves the client on UI 99 waiting for the transfer; no reply
that closes it has been found yet. A request for the world the player is already in is carried
out like any other, so the client reloads that world (emulator choice, so the client does not
wait forever).

### Ownership and access

`worlds` has `owner_character_id` and `owner_guild_id`, and two access levels:
`visit_access` (default `Everyone`) and `build_access` (default `Owner`). Levels are `Owner`,
`Friends`, `Guild`, `Everyone`. `Guild` allows the members of the owning guild
([Guild islands](Guilds#islands)); `Friends` currently allows only the owner.

- Visit: the hub is open to all; an island follows `visit_access`; an instance only to its owner.
- Build: never in the hub or character creation; an island follows `build_access`; elsewhere
  yes.
- The build right sets `CanEditMap`, `CanCreateDevices` and `CanDamageDevices` of the player's
  `clientplayeraspectscomponent`. The server also ignores voxel actions from players without it.

ServerInfo carries the world's owner (`ServerOwnerGUID`, `ServerOwnerName`; none for the hub),
the world id as WorldUUID and the process id as ServerUUID.

### Hub MapSpec

The hub uses the home island spec with these slots changed. Every value is a GeoData index plus
one (the same rule gives 79 for `FTUE_The_Old_City`, index 78).

| Slot | Value | GeoData entry |
|---|---:|---|
| 0 biome | 5 | biome `NPCfriend`, index 4 |
| 2 adventure | 110 | `NPC_Friend_Adventure`, index 109 |
| 4 palette | 43 | `BiomePalette_SocialHub`, index 42 |
| 8 time of day | 11 | `MidMorning`, index 10 (the adventure's `TimeOfDayPreset`) |
| 11 map size | from the map's chunk size | `NPC_Friend_Adventure` uses `MapSize_10x5x10` |

FeatureName is `City_Social_Centre_Area`, the adventure's `RootFeature`. These values first
appeared in PR #28 and were checked against the 36731 GeoData.

## Adventures

### MapSpec slots

The MapSpec is the same structure in MapDefinition, TeleportBegins, SetMapRotationList and
RequestAdventureStart. The client writer is `FUN_007BA780` (searchable part), `FUN_007BA710`
(non-searchable part), `FUN_00CBC770` (mastery levels), then a string (version). The slot names
come from the client's JSON writer `FUN_007BA2E0`, which reads the same struct offsets.

Each slot is a ranged index into a GeoData table: the value is the entry's `Index` plus one, and
0 means none. The range is the table's entry count plus one.

| Slot | Struct offset | JSON name | GeoData table | Range |
|---:|---|---|---|---:|
| 0 | +0x26 | `biome` | `Biomes` | 6 |
| 1 | +0x16 | `region` | `Regions` | 25 |
| 2 | +0x28 | `adventure` | `Adventures` | 145 |
| 3 | +0x04 | `difficulty` | enum, see below | ranged max 3 |
| - | +0x08 | `adventureType` | string | |
| - | +0x00 | seed | full u32, big-endian | |
| 4 | +0x24 | `palette` | `BiomePalettes` | 46 |
| 5 | +0x1E | `featureCreatureSet` | `CreatureSets` | 46 |
| 6 | +0x20 | `terrainCreatureSet` | `CreatureSets` | 46 |
| 7 | +0x22 | `caveCreatureSet` | `CreatureSets` | 46 |
| 8 | +0x12 | `timeOfDayPreset` | `TimeOfDayPresets` | 17 |
| 9 | +0x10 | `timeOfDayPresetList` | `TimeOfDayPresetLists` | 6 |
| 10 | +0x18 | `mapSizeCategory` | `MapSizeCategories` | 6 |
| 11 | +0x1A | `mapSize` | `MapSizes` | 32 |
| 12 | +0x14 | `terrainGenerator` | `TerrainGenerators` | 11 |
| - | +0x0C | `featureName` | string | |
| 13 | +0x1C | `activeEvent` | `Events` | 4 |

The writer order on the wire is slots 0, 1, 2, 3, adventureType, seed, slots 4 to 12,
featureName, slot 13. The non-searchable part follows: a string, then a ranged index into
`AdventureCosts` (range 28), which is the card's entry cost. The mastery levels are an escaped
count (escape 12), that many biome indices (range 6), then that many full u32 levels.

Difficulty is a byte written with ranged max 3. The names come from the table at `0x014048C8`
(`FUN_00BE8260`): 0 `Easy`, 1 `Medium`, 2 `Hard`, 3 `Noof`.

### Adventure cards: SetMapRotationList (26)

The Select Adventure screen shows the specs from
[SetMapRotationList](Server-RPCs#26-setmaprotationlist). Without it the map is empty and only
"Realm dungeons: Currently unavailable" is shown.

The handler `FUN_007D4250` turns the trailing u32 into a clock time:
(value − now in seconds, `FUN_00B403A0`) × 1000 + the client clock. It replaces the stored list
(`FUN_007E0C60`) and raises the "rotation changed" event (`FUN_007DE8F0`) **only when that time
differs from the stored one**. A second list with the same time is ignored.

GeoData has the cards: every biome's `Adventures` array has entries with `AlwaysAvailable` and
`MapData`, which holds a `MapSpec` (the JSON names above, as names) and a `Cost` (an
`AdventureCosts` name). 36731 has 45 cards:

| Biome | Cards |
|---|---|
| Desert | AQ_Desert_Mastery_01 to 10, EndGame_Adventure_Desert |
| Forest | AQ_Forest_Mastery_01 to 10, EndGame_Adventure_Forest, FTUE_Adventure |
| Jungle | AQ_Jungle_Mastery_01 to 10, EndGame_Adventure_Jungle |
| Mountain | AQ_Arctic_Mastery_01 to 10, EndGame_Adventure_Mountain |

Example: AQ_Forest_Mastery_01 is biome 2, region 7 (`ForestRegion1`), adventure 31, Easy, palette
26, terrain creature set 24 (`CreatureSet_Forest_Rabbits`), time of day 12
(`MidMorning_Fixed`), map size category 2 (`Large`), map size 10 (`MapSize_12x4x12`), event 3
(`NoEvent`), cost 10 (`Adv_Cost_Forest_Generic_Easy`), feature name `Adventure_Terrain`.

### Entry cost

An `AdventureCosts` entry has `BiomeMasteryLevel` and `Cost.List.Items`, a list of item specs
with quantities. The `Generic_Easy` costs and `Adv_Cost_End_Game` have no items. The
`Mastery_<Biome>_Progression_Easy` costs ask for 5 `Keystone_Fragment` of the biome's material
(Arctic uses `Mountain`) and 1 `Realm_Travelling_Object` ("Fiery Heart"); Medium asks for 9
fragments, Hard for 12.

The card and its tooltip count the player's items live (`FUN_008A31C0` for the card,
`FUN_0087BD90` for the tooltip): for each cost item, `FUN_00C3CE10` sums the amounts of the
entries of the player's `ClientInventoryComponent` whose item spec equals the cost's item spec.
The comparison is described in [Items](Items#matching-an-item-spec). It includes the item's UUID,
so a cost can only be paid with items that have no UUID.

### RequestAdventureStart (136, `FF 0F`)

Stub `FUN_007B95A0`, sent by `FUN_007B7550` for request type 4. The two callers are the Select
Adventure screen (`FUN_009B5F00`) and `FUN_00907CE0`.

| Field | Encoding |
|---|---|
| spec | the chosen card's MapSpec, as above |
| entity | full u32: an entity id from the screen (`+0x88` of its target entity), 0 when none |
| flag | 1 bit: 0 from `FUN_00907CE0`; from the screen, set when `FUN_00CD2330` is true for the player's group |

Example (FTUE_Adventure, seed 1120744009): `FF 0F 40 4E 20 94 16 47 66 56 E7 47 57 26 54 2C D3 24
95 C0 00 06 0A 30 85 90 59 1D 99 5B 9D 1D 5C 99 57 D5 19 5C 9C 98 5A 5B 97 D1 95 15 51 72 80 00 00
00 00`.

### Emulator

- `Tools/maps/make_adventure_rotation.py` writes `Data/AdventureRotation.txt`, one card per line:
  adventure name, the 14 slot values, the cost index, AdventureType (`-` when GeoData has none),
  FeatureName (the adventure's `RootFeature`).
- Where a card leaves `TimeOfDay` empty, the adventure's own `TimeOfDay` is used; the palette is
  always the adventure's `BiomePalette`. GeoData cards have no palette field (emulator choice).
- The server sends all 45 cards after ClientReadyToPlay in every world (emulator choice: how the
  original server picked a rotation is unknown). The time is the next UTC midnight, and the
  seeds come from a generator seeded with the day number, so the list changes once a day.
- RequestAdventureStart decodes the whole spec (each slot is checked against its range) and
  sends the player to a new Adventure instance made with that spec, through the normal
  [travel](#travel-requests). The map is the [region's map](Test-Maps#region-maps), or the Adventure
  template (`TestZoo`) for a card without a region; the map size slot is replaced with the map's
  size, and biome, region, palette and time of day with the
  [map's settings](Test-Maps#map-settings) when it declares them. Cards with the feature `Adventure_Terrain`
  open a procedural island instead, see [Terrain Generation](Terrain-Generation).
- The server takes the entry cost on RequestAdventureStart (`AdventureCosts.cs`, data
  `AdventureCosts.txt` from `make_adventure_rotation.py`). It uses the cost of its own card for the
  adventure, not the one in the packet, and refuses the start when an item is missing. Members who
  follow a group leader pay nothing (emulator choice). Checked in game: Memories took 5 desert
  fragments and 1 Fiery Heart.
- The protocol for adventures was first found by the author of PR #28 (idkb8907), who built the
  three Mastery 01 cards by hand.

## Conductor: the first world

Before connecting, the client polls `POST /api/game-conductor/retrieve` (HTTPRPCPlayerWorldPoll, parser `FUN_00818C70`). It reads `retryInMillis`, `world`, `ip`, `port`, `server` and `publicKey` from `result` and stores them in the same endpoint record as TransferToServer (`FUN_007CE4A0`): `server` goes into the first UUID, `world` into the second. The chat channel `#world_<uuid>` is built from the first UUID (`FUN_007CED90` → `FUN_00C706A0`, format `world_%s`), which is the first field of TransferToServer.

SkySaga.Auth answers retrieve: the session's character, its `current_world_id` (or the hub when customised and unset), the host the client used, port 42069. With one instance per world the emulator puts the world id in both `world` and `server`, and in both UUIDs of TransferToServer, so everyone in a world shares its chat channel.

## World cards (web API)

The Home Islands screen asks the web API, not the game server. SkySaga.Auth answers both calls
from the `worlds` table (`server.py` forwards them):

- `GET /api/persistent-record/worlds/listforowner/{character}` returns an array with the
  character's island card. If the character has no island yet, it is created here (from the
  Island template, with a template version), the same way JoinHomeWorld creates it. An unknown
  character gets `[]`.
- `POST /api/persistent-record/worlds/getSpecific` takes the world UUID as `uuid` or
  `params.uuid` and returns the card both at the top level and under `result`. An unknown UUID
  gets a card for an unnamed world without an owner.

A card:

| Field | Value |
|---|---|
| `uuid` | world id |
| `mapSpec` | the MapSpec of the loaded world as names, see [below](#the-map-spec-of-a-card). For a world that no server has loaded: `[[17 named slots], ["", 0], [], ""]` with the named slots `"Forest", 0, "Home_Island_Adventure", "Easy", "", <seed>, "BiomePalette_Forest_HomeIsland", 0, 0, 0, "Home_Island", 0, "Special", "HomeIsland_6x4x6", 0, "Home_Island_World", "NoEvent"` |
| `owner` | owner character id, or `""` |
| `ownerName` | owner character name, or `""` |
| `ownerType` | `"C"` (character) |
| `name` | `worlds.name`; without one, `"The City of Last Light"` for the hub, `"Forest Ruins"` for an island, else `""`. The island name only: the client adds the owner itself |
| `homeWorld` | true for an island |
| `published` | false |

After the list the client sends batch requests for the listed worlds. The list screen counts
them, and one failed request puts it into the error state ("Try Again"; counter in
`FUN_009ac9c0`, state read by `FUN_009aca50`). A response counts as failed when its key is
missing, for example `FUN_00970de0` logs "'worlds' data missing from response" and marks the
request failed. The emulator answers each one with an empty list under its key, at the top level
and under `result` (emulator choice, from PR #28):

| Request | Key |
|---|---|
| `worlds/visits/multicount` | `worlds` |
| `worlds/engagements/worlds` | `worlds` |
| `world/like/find/batch` | `worlds` |
| `world/like/character/batch` | `worlds` |
| `character/favourite/find/batch` | `favourite` |
| `world/buildpermission/batch` | `worldPermission` |
| `world/buildpermission/character/batch` | `characterPermission` |
| `worlds/engagements/numberPromotions` | `promotions` |
| `worlds/engagements/engagement/multiavailable` | `ugcIds` |
| `curatedcontent/dsscontent/_search` | `worlds` |

The key strings and the three "data missing" messages (`worlds`, `promotions`, `ugcIds`) are in
the client. Only the `worlds` check of engagements was read in the code.

### Island names

The client's string tables build an island title as `HOME_ISLAND_TITLE_FORMAT_NO_INDEX`,
`{biomename} {Islandname}` in English, where the island name is one of the
`HOME_ISLAND_TITLE_NAME_*` strings (`HOME_ISLAND_TITLE_NAME_RUINS` is "Ruins"). A new island is
stored with the name "Forest Ruins": the Island template uses the Forest biome, and Ruins is an
emulator choice of title.

The owner is not part of the name. The client shows another player's island as
`OTHERS_ISLAND_NAME`, `{playerName}'s {islandName}`, and the minimap as `MINIMAP_OWNED_LOCATION`,
`{worldownername}'s {mapname}`, so the island above is shown as "NeUbivashka's Forest Ruins".

The client adds the owner only when MapDefinition sends the HomeIsland game mode (see
[Connection](Connection#mapdefinition-8)). While the emulator sent Adventure for every world, the HUD showed just
"Forest Ruins". Since islands are sent as HomeIsland, the title with the owner shows in game.

### The map spec of a card

The HUD builds the island title from the card's `mapSpec`, not from RPC 8 MapDefinition
(`FUN_0078A700`, `FUN_0078A130`). While every card carried the home island's spec, every adventure
was called "Forest Ruins".

`[[named slots], [cost name, cost], [], version]`, with table rows by name and `0` for an empty
slot:

| # | Slot | # | Slot | # | Slot |
|---:|---|---:|---|---:|---|
| 0 | Biomes | 6 | BiomePalettes | 12 | MapSizeCategories |
| 1 | Regions | 7 | CreatureSets | 13 | MapSizes |
| 2 | Adventures | 8 | CreatureSets | 14 | TerrainGenerators |
| 3 | difficulty | 9 | CreatureSets | 15 | feature name |
| 4 | adventure type | 10 | TimeOfDayPresets | 16 | Events |
| 5 | seed | 11 | TimeOfDayPresetLists | | |

The game server writes the spec of every world it loads to the `loaded_worlds` table
(`MapSettings.ToJson`), and the web API copies it into the card. Checked in game: "The Old City",
"Memories", "Brothers in Arms", "Missing" and "Treasure Hunter".

The slot order comes from the earlier `server.py` stub. The parts the title needs (biome,
adventure) are confirmed by the game; the rest is not decoded from the client.

## Not done yet

- FTUE routing, PvP and the destination selection airship.
- Matchmaking for adventures; features and chests on the [generated islands](Terrain-Generation).
- SkySaga.Host to run several game server processes and give each its worlds.
