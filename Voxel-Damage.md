# Voxel Damage

Alpha 10 (client 36731). How a block shows cracks, what the client does with a damaged block, and
how to put already damaged blocks into a map.

If you only want to add damaged blocks to a map, read [Adding damaged blocks to a map](#adding-damaged-blocks-to-a-map).
The rest of the page is for people who change the server or write their own.

## Status in the emulator

Working:

- A map voxel can carry a `health` value. The server sends those blocks to every player who enters.
- Every dig hit that does not break the block is sent to all players, and the break clears the record.
- A block damaged only by player hits heals back. A block with a map `health` or `!crack` stays damaged.
- `!crack <health>` damages the block you look at, for live tests.
- The test zoo has seven samples, Stone with health 219 down to 31, in a row at z = 54, x 14 to 26,
  y = 32.

Tested in game on the test zoo with one client: the blocks load, the client does not crash, and the
block with 31 of 250 health broke in one hit. A Stone block hit by a player healed between hits, and
broke when the server's total reached its durability.

Not confirmed yet:

- **How many different crack pictures a player can see.** See [Visual states](#visual-states).
- Anything with more than one player.
- Map sizes other than the home island.
- Which effects play when the blocks arrive. See [Hit effects](#hit-effects).

## Adding damaged blocks to a map

No chat command, tool or server change is needed. Add `health` to the block's entry in the map's
`voxels` list. The file format is described in [Test Maps](Test-Maps#map-file).

```json
{
  "mapSizeChunks": { "x": 6, "y": 4, "z": 6 },
  "voxels": [
    { "x": 14, "y": 32, "z": 54, "block": 2, "meta": 0, "health": 125 },
    { "x": 16, "y": 32, "z": 54, "block": 2, "meta": 0 }
  ]
}
```

The first block has 125 health left. The second one is undamaged.

### The `health` field

| Rule | Details |
|---|---|
| Optional | Leave it out for an undamaged block. Do not write the full durability. |
| Type | Whole number. |
| Meaning | The health **left**, not the damage done. |
| Valid range | 1 to the block's durability − 1. |
| Which blocks | Only types with `IsDiggable` set. |
| Out of range or not diggable | The block is placed undamaged and the server logs `[WorldMapLoader] Ignoring health ...`. |

### Finding the durability

Use `Data/VoxelStats.txt`. Each line is `<block> <durability> <resistance> <mining tier> <diggable> <name>`:

```
0 160 5 2 1 Dirt
1 175 0 1 1 Grass_Lime
2 250 10 5 1 Stone_Blue
```

So `Stone_Blue` (block 2) takes `health` from 1 to 249. The file is built from GeoData
`Voxels[].SharedVoxelData` → `SharedVoxelDatas[].Durability` by `Tools/maps/make_geo_tables.py`.

Common durabilities:

| Family | Durability |
|---|---:|
| Dirt | 160 |
| Bark, Grass, Wood | 175 |
| Ice | 200 |
| Stone | 250 |

### Choosing a value

Crack strength is `1 − health / durability`, so:

| Wanted look | Stone (250) | Dirt (160) |
|---|---:|---:|
| Lightly damaged, 1/4 | 188 | 120 |
| Half broken | 125 | 80 |
| Nearly broken, 3/4 | 63 | 40 |

An editor can offer steps or a percentage and still write a number:
`health = max(1, round(durability × (1 − damage)))`. A damage of 0, or a result equal to the durability,
means no `health` field.

The durability table comes from game data. A map stores absolute health, so if the data ever changes,
the look of existing maps changes with it.

### Editors and tools

- An editor must keep `health` when it loads and saves a map. A tool that writes only `x`, `y`, `z`,
  `block` and `meta` silently repairs every block.
- `health` belongs to the block in the same entry. There is no separate list.
- Do not list one position twice. The later entry sets the block type, and damage from the earlier
  entry stays.
- A map block replaced through `PerformVoxelActions` keeps its damage for the new block. This is a known
  gap in the emulator.
- `Tools/maps/make_test_zoo.py` shows how a generator writes it: see `damaged_blocks()`.

### When the damage applies

- The server reads `health` when it loads the world, and sends the blocks when a player finishes
  the initial sync.
- A world whose template has no fixed version reloads when the file is saved, see
  [Test Maps](Test-Maps). Players then have to re-enter to get the new damage.
- A block the player has edited wins over the map: if a saved edit exists at that position, the
  map's `health` is ignored.
- A block with a map `health` does not heal, and stays that way after further hits until it breaks.
- Hits by players are kept in memory only. After a server restart a block goes back to its map
  `health`, or to full health if the map has none.

### Checking a value in game

Look at a block and type `!crack <health>`. The reply gives the position, the health and the packed
id. It works on the running server, and the value lasts until the block breaks, the world reloads or
the server restarts. It is the quickest way to pick a value before writing it into a map.

### Performance

Each damaged block is one [UpdateVoxelDamage](#updatevoxeldamage-32) of 29 bytes on entry and one live
crack model in the client. The client's record pool grows when needed, so no hard limit was found,
but a large number of them has not been tried. Use them as decoration, not across whole terrain.

## Visual states

The client has **no fixed number of damage states in code**. On each update it computes one float
(`FUN_00A52390`):

```
fraction = health / (durability + 1.1920929e-07), clamped to 0..1
weight   = 1 - fraction
```

and passes `(weight, 0, 0, 0)` as the shader value `cMorphPlayback` to the block's crack model
(`FUN_00B16AE0` → `FUN_007B5700`). Health is a whole number on the wire, so the protocol allows one
value per point of durability: 249 values for Stone.

What a player sees depends on the morph asset, and that was not inspected. It could look smooth, or
it could show only a few distinct stages. A map should not rely on either. To find out, compare the
seven samples in the test zoo.

The model comes from `[0x01487BCC] + 0x4BE0 + type × 0x3C`, field `+0x24`. It is created
(`FUN_00A52000`) only when the voxel type has its bit set in both bit sets at `[0x01487BCC] + 0x87DC`
and `+ 0x87FC`. What those two sets mean was not traced. A type without those bits has health but no
visible cracks. The rotation of the model is random per record, chosen from six directions.

## UpdateVoxelDamage (32)

Server to client, wire id `A6`, reader `FUN_00801C20`, handler `FUN_007D3310` → `FUN_00945740`.
Creates or updates the record for one voxel.

| Field | Bits | Encoding | Meaning |
|---|---:|---|---|
| voxel id | 32 | full-width u32 | packed position, see below; the record's key |
| health | 15 | ranged max 0x7FFF | health left |
| attacker entity | 32 | full-width u32 | looked up with `EntityManager_FindById`, may be 0 |
| source entity | 32 | full-width u32 | looked up the same way (`FUN_00BE0340`), may be 0 |
| position | 49 | X 17, Y 15, Z 17 | where hit effects play, see [Packet Format](Packet-Format#fixed-point-values) |
| timestamp | 64 | big-endian | when regeneration starts |

Total 224 bits, 29 bytes with the id. The handler ignores the packet unless bits `0x60` of the
connection's `+0x1C` are both set; sending after `ClientInitialSyncFinished` works.

**Older versions of this page were wrong on three points.** The first field was called a free
damage id, `amount` was called the total damage, and the crash on this packet was blamed on the
position. The server used to send `1 << 30 | x << 20 | y << 11 | z` in the first field. The client
decoded that as a position far outside the world, found no chunk, and crashed at `0x0082CDE3`
reading `0x3C0`. The position field is not used to find the block.

### Packed voxel id

```
id = (((sizeZ × y + z) × sizeX + x) & 0x3FFFFFF) | (mapSize << 26)
```

`sizeX` and `sizeZ` are the map size in voxels (chunks × 32). The writer is `FUN_00835160`, the
reader `FUN_00809150`:

```
mapSize = id >> 26                  (30 means no voxel, and decodes to 0, 0, 0)
index   = id & 0x3FFFFFF
x = index % sizeX
y = index / (sizeZ × sizeX)
z = (index / sizeX) % sizeZ
```

An unset id in the reader is `0x78000000`, which is 30 << 26.

`mapSize` is the client's own map size enum, names at `0x01405548`, sizes at `0x013FA9F8`. It is not
the GeoData `MapSizes` index or the wire index in the [MapSpec](Worlds-and-Travel).

| Enum | Name | Chunks | Enum | Name | Chunks |
|---:|---|---|---:|---|---|
| 0 | HomeIsland_6x4x6 | 6 × 4 × 6 | 15 | MapSize_10x4x8 | 10 × 4 × 8 |
| 1 | Small_6x3x6 | 6 × 3 × 6 | 16 | MapSize_11x4x7 | 11 × 4 × 7 |
| 2 | UnitTest_2x2x2 | 2 × 2 × 2 | 17 | MapSize_4x4x8 | 4 × 4 × 8 |
| 3 | VoxelModelEditor | 12 × 8 × 12 | 18 | MapSize_5x4x7 | 5 × 4 × 7 |
| 4 | BlueprintStudio_10x5x10 | 10 × 5 × 10 | 19 | MapSize_6x4x6 | 6 × 4 × 6 |
| 5 | MapSize_8x4x16 | 8 × 4 × 16 | 20 | MapSize_7x4x5 | 7 × 4 × 5 |
| 6 | MapSize_10x4x14 | 10 × 4 × 14 | 21 | MapSize_8x4x4 | 8 × 4 × 4 |
| 7 | MapSize_11x4x13 | 11 × 4 × 13 | 22 | MapSize_1x1x1 | 1 × 1 × 1 |
| 8 | MapSize_12x4x12 | 12 × 4 × 12 | 23 | MapSize_4x4x4 | 4 × 4 × 4 |
| 9 | MapSize_13x4x11 | 13 × 4 × 11 | 24 | MapSize_6x3x6 | 6 × 3 × 6 |
| 10 | MapSize_14x4x10 | 14 × 4 × 10 | 25 | MapSize_6x6x6 | 6 × 6 × 6 |
| 11 | MapSize_16x4x8 | 16 × 4 × 8 | 26 | MapSize_9x7x9 | 9 × 7 × 9 |
| 12 | MapSize_7x4x11 | 7 × 4 × 11 | 27 | MapSize_10x5x10 | 10 × 5 × 10 |
| 13 | MapSize_8x4x10 | 8 × 4 × 10 | 28 | MapSize_17x2x17 | 17 × 2 × 17 |
| 14 | MapSize_9x4x9 | 9 × 4 × 9 | 29 | FTUEAdventure_4x4x5 | 4 × 4 × 5 |

Example: voxel (18, 32, 54) on a home island, 192 × 128 × 192 voxels, enum 0:
(192 × 32 + 54) × 192 + 18 = 1190034 = `0x00122892`.

The client builds its own ids with `[[manager + 0x4C] + 0x54]` as the enum. The enum sets the decoded
position only through its sizes, so 0 and 19 decode the same. It also has to equal the client's own
value, or a hit by the client would start a second record for the same block.

**Emulator choice, not traced:** where the client gets that value from MapDefinition was not followed.
`UpdateVoxelDamage.TryPackVoxelId` uses 0 for the home island and otherwise picks the `MapSize_*`
entry with the map's chunk size. A size that is not in the table sends nothing.

### Client record

The manager's vtable is `0x012F6A00`. It is reached from the net object through `FUN_007B6F20`, then `FUN_0093FF30`.

| Vtable slot | Function | Purpose |
|---:|---|---|
| +0x04 | `FUN_00945800` | record created: builds the crack model |
| +0x08 | `FUN_009458B0` | health changed: effects and crack weight |
| +0x0C | `FUN_00945EF0` | record removed |
| +0x10 | `FUN_00945F70` | pool grown |
| +0x14 | `FUN_00946000` | returns 1000, the regeneration delay in ms |

An update (`FUN_00C78D40`):

1. `FUN_00C79220` finds the record by voxel id. If there is none, it takes a slot, stores the id,
   reads the voxel type at the decoded position (`FUN_00780F70`) and starts at full durability.
2. It stores health, entity, position and timestamp, and calls slot `+0x08` with health change
   `new − old`.

### Hit effects

In `FUN_009458B0`, a negative change runs the effects. With no attacker this reaches `FUN_007C8230`
at the packet's position, or `FUN_007C85B0` when health is 0. Since a new record starts at full
durability, every pre-damaged block counts as a hit when it arrives. Those two functions were not
traced, and whether a player notices anything on entry has not been checked.

A change of 0 or more skips the effects. The hitter's own update does that when the server and client
agree on the damage, because the client has already applied it.

### Regeneration

The client heals damage by itself. `FUN_00C78B00` runs every tick through `FUN_0093FEF0`, for records
in timestamp order:

```
if now < timestamp: stop
health = base + (now - timestamp) in ms × 0.005
```

`base` is the health in the last update. That is **5 health per second**, starting at the timestamp.
At full durability the record is removed.

The client's own hit (`FUN_00C788C0`) sets the timestamp to the current time + 1000 ms, and
`FUN_00C78990`, which sets health to 0 directly, does the same. Without a server update, healing
therefore starts one second after the last hit.

`now` is the client's own clock (`FUN_00EA8C90`). The reader `FUN_00C715B0` subtracts the connection's
clock difference from the wire value, when a connection is known.

**Emulator choice.** The server does not try to convert times to the client's clock. Every packet
has `long.MaxValue / 2` as the timestamp, so the client's own regeneration never runs, and the server
sends the health instead. It is not known what the original server sent.

- `WorldManager.VoxelRegeneration` holds the voxels that heal, with the time healing starts.
- `HitVoxel` adds a voxel on a hit, 1 second ahead, the same delay as the client. A voxel that already
  has damage and is not in that list came from a map or `!crack`, and it is left out, so it never heals.
- `RegenerateVoxels` runs once a second. It lowers the damage by 5 per second, the client's rate, and
  broadcasts UpdateVoxelDamage. At no damage left it broadcasts RemoveVoxelDamage.

Health only goes up in these updates, so they play no hit effects.

## RemoveVoxelDamage (33)

Server to client, wire id `A7`, registered in `FUN_007DCC90`, handler `FUN_007D33F0` → `FUN_00C78A30`.
One full-width u32: the voxel id. An unknown id does nothing.

The record is also removed by `FUN_0082C6C0` for each voxel in a
[PartialChunkEditsSync](World-Edits#partialchunkeditssync). Removing a record (`FUN_00A524F0`) looks up
the chunk at the decoded position and uses it without a check, which is why a bad id crashes the client.

## Server side

| Code | Purpose |
|---|---|
| `WorldMapVoxelData.Health` | the map field |
| `WorldMapLoader.TryLoad` | checks the value, sets `VoxelDamage[position] = durability − health` |
| `WorldManager.InitializeWorld` | clears `VoxelDamage`, loads the map, then drops positions with a saved edit |
| `WorldManager.VoxelDamage` | damage done per voxel, shared by map values and player hits |
| `WorldManager.RegenerateVoxels` | heals voxels hit by players, called from `WorldInstance.Tick` |
| `UpdateVoxelDamage.SendAll` | sends all records from `ClientInitialSyncFinished` |
| `UpdateVoxelDamage.For` | builds a packet: health rounded up, timestamp as above |
| `UpdateVoxelDamage.TryPackVoxelId` | the id formula and enum choice |
| `RunActionListReceived` | dig hits: broadcasts the update or, at 0 health, the removal |
| `ChatCommands.Crack` | `!crack` |

`VoxelDamage` stores damage done, and the packet carries health left, so `For` is called with
`durability − damage`. How much a tool takes per hit is in
[World Edits](World-Edits#digging). A block with a map `health` needs fewer hits, as the same
total applies.

To send this from another server:

1. Send all chunks.
2. Wait for `ClientInitialSyncFinished`.
3. For each damaged block send UpdateVoxelDamage with the packed id, the health left, entities 0, the
   voxel's corner as the position and a far-future timestamp.
4. Remember the damage on the server too, or the block will break later than the crack shows.

## Damaged_Stone_Voxel

This is a different thing from a damaged block. It is a placeable entity whose model looks like cracked stone. It is one block in size, and it is not a voxel with lowered health.

| Field | Value |
|---|---|
| Mesh | `o_scen_Damaged_Stone_Voxel`, 1 × 1 × 1 |
| `EquippedAction` | `PlaceVoxelProp`, whose voxel action `CreateEntity` has category `CreateEntityAction` |
| Voxel link | one cell of type 39 (`Entity`) |
| `physicalproperties` | `prop_stone`, 175 HP |
| `canbepickedup` | false |
| Material category | `Stone` in the Primary slot; `Data/Materials.txt` default `Stone_Blue` |
| Loot | `DamagedStoneVoxel_LootList`: one of itself, material `@entity` |

The colour comes from the item's material, so the same entity works for every stone colour. There is no recipe for it.

The other items with `PlaceVoxelProp` are `CrumbleVoxel` and `Tiles_Surround_A` to `D`. `Tools/maps/make_devices.py` now adds every resource whose `EquippedAction` creates an entity. It used to look only for the `Create_` prefix. This adds `Damaged_Stone_Voxel` and `CrumbleVoxel` to `Data/Devices.txt`. The `Tiles_Surround_*` items have no entity, so they are still left out.

Placing one under your own feet pushes the player sideways, while a normal block lifts the player onto it. The server sends the same chunk edit in both cases, so the difference comes from the voxel type: block types have `CanStandOn` true, and type 39 has it false. The client code that moves the player was not found, so this link is inferred. All 528 entities with voxel type 39 share these values.

To give one with a colour:

```
!give Damaged_Stone_Voxel 5 Stone_White
```

In a map, the `materials` list on a device entity overrides the default:

```json
{ "name": "Damaged_Stone_Voxel", "x": 46, "y": 7, "z": 57, "materials": ["Stone_White"] }
```
