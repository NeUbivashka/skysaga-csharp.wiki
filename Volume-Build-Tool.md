# Volume Build Tool

The Earthshaper Gauntlet, `Tool_Settler_Generic_VolumeBuild`, marks a box of up to 16×16×16 blocks and
fills or digs it at once. The item in the other hand decides which: a block fills, a tool digs.
Client class `VolumeBuildToolAction`: `FUN_00A7C5F0` click, `FUN_00A7C010` update, `FUN_00A7D250`
cancel, `FUN_00A7EDE0` send.

The recipe `Build_Tool_Settler_Generic_VolumeBuild_Basic` (1 Stone, 1 `LogicNetwork_Ingredient_Titan`,
crafting device) is the reward of job rank 5 (`Settler_Gear_Recipe_Reward_VolumeBuild`).

## Using it

1. The first click marks a block. For a block in the other hand it is the empty cell in front of the
   hit face, for a tool the hit block itself. The face gives the axis of the plane.
2. Looking around stretches the plane. The second click locks it.
3. Looking along the axis stretches the depth. The third click fills or digs.

The box is white when it can be done and red when it cannot. The client starts only when
`Condition_SettlerModeActiveOnSource` holds. It cancels when the item in the other hand changes, and
when a key bound to `FreeCameraRotationDrag` is down over no window (input object +0x81D).

**Quirk of the client:** after any use of the inventory window, every first click is cancelled in the
same frame (state 5 arrives and no state 0) until the next login. The flag is the one above. Nothing
the server sends was found to cause it. Seen with the inventory opened and closed by I and by Escape;
the cause inside the client is not known.

## 340 RequestBuildVolume

Client to server, `FF DB`.

| Field | Bits | Notes |
|---|---|---|
| min | 32 | full-width u32, packed voxel id as in [Voxel Damage](Voxel-Damage); `0x78000000` on cancel |
| max | 32 | the opposite corner, inclusive |
| voxelType | 8 | the block to place; `FF` for digging with a click; a stray `00` in the updates while digging |
| axis | 2 | ranged, max 3. 0 x, 1 y, 2 z: the axis of the depth |
| state | 3 | ranged, max 6 |

| State | Meaning | `Mode` of the challenge |
|---|---|---|
| 0 | the plane changed | PlaneDrag |
| 1 | the plane is locked | PlaneLock |
| 2 | the depth changed | ExtrudeDrag |
| 3 | fill the box | PlaceVolume |
| 4 | dig the box | DigVolume |
| 5 | cancelled; also follows every 3 and 4 | |

Example: `FF DB 00 04 36 9A 00 04 C6 9C 02 58` fills (26, 7, 94)..(28, 8, 94) with block 2 on a map of
192×192, plane axis 1.

There is no answer. The client waits for the voxel changes.

### Rules of the client

- Filling (`FUN_00A7E310`): only empty cells count. The player must own at least that many blocks of
  the same kind, and nothing may stand in the box (`FUN_00D2F350`).
- Digging (`FUN_00A7EC50`): every diggable block whose `MiningToughnessTier` is not above the tier of
  the tool goes; harder ones stay. One block takes ceil(`Durability` / `LUT`(`DigLevel` − `Resistance`))
  hits, the same `LUT` as in [World Edits](World-Edits). The durability of the tool must be at least the
  sum of the hits. The strength is that of the tool in the other hand; the gauntlet itself has
  `DigLevel` 21 and tier 6, so two gauntlets dig as well.

### Server

`Packets/RequestBuildVolume.cs`. The type in the packet is not trusted; the block or tool is the item
in the other hand.

- Refused: a corner outside the map, a side over 16, a box more than 32 blocks away, no gauntlet in
  hand, a player who may not build in this world.
- Fill: empty cells without a device, door or edit protection. The blocks are taken from all stacks of
  the same item and materials, the held stack last. If they are not enough, nothing is placed.
- Dig: the rules above. The tool loses one durability per hit and is refused below the sum. Blocks drop
  as one pickup per item, material and stack limit, not one per block. Ore veins and trees give what they
  give when dug by hand.

## Challenges

`UseVoxelCreationTool` has `Mode` and `Size`. `SettlerGearIntro_Volume_Tool_001c_01`…`_05` teach filling
(PlaneDrag 2, PlaneLock, ExtrudeDrag 2, ExtrudeLock, PlaceVolume 20), `002c_*` digging (DigVolume 8).
The mode names are the table at `0x01406EF0`; it also has `Volume`. The size is the shorter side of the
plane, the depth, or the number of blocks changed. `ExtrudeLock` has no state of its own on the wire, the
server counts it with states 3 and 4.

## Tested

With two clients, 26 December 2026: filling 6 blocks; filling a box of 12 with 2 blocks already in it
(10 placed, 10 taken); digging 1 stone and a 3×2×2 pit (6 grass and 6 dirt as two pickups, 24 hits, 24
durability); cancelling; a second player sees the changes; they stay after a server restart; challenges
001c_01…04 and 002c_01…05.

Not tested: filling 20 or more blocks for 001c_05, a box of the maximum size, digging ore veins, trees and
devices, refusal of a visitor, too little durability or too few blocks (the client does not send these).
