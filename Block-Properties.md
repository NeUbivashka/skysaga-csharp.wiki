# Block Properties

Alpha 10 (client 36731). What each block does when a player touches it, walks on it or lands on it, and which part is the server's job. For durability and cracks see [Voxel Damage](Voxel-Damage). For water see [Water](Water).

| Part | State |
|---|---|
| Friction, stickiness, slide judder | The client applies them. No server work. Checked in game. |
| Magma touch damage | Server. Works. Checked in game. |
| Spike and spring traps | Server. Work. Checked in game. |
| Soft landing (`FallDamageScale`) | Server. Works. Checked in game on Honey. |

## Where the data is

`GeoData.json`: `Voxels[].SharedVoxelData` names a row of `SharedVoxelDatas` (40 rows for 147 voxel types). The client reads a row in `FUN_00DAE840`.

| Field | Meaning |
|---|---|
| `Friction` | 1 is normal, 0 is no grip |
| `Stickyness` | Slows movement and jumps. Limits are `MaxStickynessSpeedFactor` and `MaxStickynessJumpHeightFactor` (read in `FUN_00BAF1C0`) |
| `SlideJudderAngle`, `SlideJudderMagnitude` | Judder while sliding |
| `FallDamageScale` | Multiplies fall damage. Only four rows set it |
| `TouchAction` | Name of a `VoxelTouchActionDatas` row, empty for no action |

Blocks that differ from the normal values:

| Voxel | Type | Friction | Stickyness | FallDamageScale | SlideJudderAngle | SlideJudderMagnitude | TouchAction |
|---|---:|---:|---:|---:|---:|---:|---|
| Ice | 8 | 0 | 0 | not set | 0 | not set | |
| Mud | 131 | 1 | 1.0 | not set | 0 | not set | |
| Honey | 132 | 0 | 2.8 | 0.5 | 0 | 0 | |
| Hexapus | 133 | 1 | 3.0 | 0.5 | 90 | 3 | |
| Soap | 134 | 0.25 | 0.1 | 1.0 | 90 | 4 | |
| Magma | 135 | 1 | 0 | 1.0 | 0 | 0 | `Magma` |

## TouchedVoxelTrackingSyncUp

The client reports the blocks the player touches in [RPC 170](Client-RPCs#170-touchedvoxeltrackingsyncup). Each packet carries the full current list, not a change: it repeats about once a second while the player stays on the same blocks, and an empty list (`00`) means nothing is touched.

**Block id.** `x + z * sizeX + y * sizeX * sizeZ`, where the sizes are the map size in blocks. Checked on a 6 x 4 x 6 chunk map (192 x 192): id 387280 is (16, 10, 97) and 424144 is (16, 11, 97), a vine the player was climbing. The order of x and z on a non-square map was not checked.

**Upper bits.** The 32 bits are not only the index. The lower 26 are the index above, the upper 6 are the client's number of the
map size, the same packing as the voxel id of [Voxel Damage](Voxel-Damage) (home island 0, 12 x 4 x 12 = 8, 9 x 7 x 9 = 26,
10 x 5 x 10 = 27). A server that reads all 32 bits as the index finds the right block only on a home island: until this was fixed,
Magma did nothing in adventures and dungeons.

**Second field.** One bit per touched side. Seen values are 1, 2, 4, 16 and 32, with 4 by far the most common. Which bit is which side was not traced, and the server does not need it, because no block in use limits its active sides.

## Touch actions

`VoxelTouchActionDatas` has six rows: Hexapus, LandMine, Magma, SpikeTrap, SpringTrap, StepOnCrumbleVoxel. Among blocks, only Magma references one, so the Hexapus row is unused by the Hexapus block. Traps are entities, see [Traps](#traps). The rows `LandMine` and `StepOnCrumbleVoxel` are not implemented.

The Magma row:

| Field | Value |
|---|---|
| `ActivationStyle` | `SharedCooldown` |
| `TouchingEntityActionPhysicalProperties` | `Action_Magma` |
| `TouchingEntityActions.EntityActions` | `VoxelAttack_Magma` |

`VoxelAttack_Magma` is an `AlterHPAction`: negative, quantity 120 HP. `GlobalConstants.Environment.TouchInteraction.VoxelInteractionSharedCooldownSeconds` is 1.0.

The action has no effect or sound of its own in the data. What the player sees comes from the packets below.

### What the server does

1. On RPC 170, replace the player's touched list with the new one.
2. On each player tick, if the player is alive, the cooldown has passed and any touched block is type 135, then start the 1 second cooldown and apply 120 damage.
3. Send [HitOccurred](Health-and-Death#hitoccurred-37) and [CombatResult](Health-and-Death#combatresult-48) to all players. Without them the health bar drops silently. With them the damage number and the hit reaction appear. Checked in game.
4. If the player died, send [KillOccurred](Health-and-Death#killoccurred-36).

Emulator choices:

- The cooldown is kept per player.
- The player is both source and target, because a block has no entity.
- The damage reason is `TemperatureHot` (5), which shows "You got too hot!". The client has no reason or text for blocks, and how the original server reported this is unknown.
- `HitOccurred.Kind` is the same reason.

## Traps

Trap entities put a block of type 130, `Entity_Hazardous`, into the world; only they use it. When a player touches such a block, the
server looks for the trap entity that owns the cell.

| Entities | Row | Effect |
|---|---|---|
| `Spike_Trap`, `Spike_Trap_Large` and their `_Titan` forms | `SpikeTrap`, `SharedCooldown` | `PropAttack_SpikeTrap`: hits also a dodging player, cancels attacks, knockback distance 2, strength 100 (`Action_SpikeTrap`) |
| `Spring_Trap`, `Spring_Trap_Large` | `SpringTrap`, `Always` | equipped action `Spring_Trap` with `PropAttack_SpringTrap_NoDamage`: no damage, knockback distance 20, strength 100 (`Trap_SpringTrap`), straight up (`OffsetPitch` 90) |

Which row belongs to which entity is by name; the exported entities have no reference.

**Spikes** use the normal attack formula with the trap as attacker. All levels of `Device_SpikeTrap` are 0, so a player without
armour loses 125 HP per hit. The cooldown of 1 second is shared with Magma. The push is 1.6 m away from the trap.

**Springs** use the times of `Trap_SpringTrap`: 1 s active and 3 s recovery, so one trap throws every 4 seconds. The server sends
`EntityPerformedAbility` for the trap and `ApplyImpulse` for the player: 16 m at 17.89 m/s, which gave a fall of 8.4 blocks and 222 fall
damage in the test.

The mesh of `Spring_Trap` is exported unfolded, 3 blocks high. The cells for placing come from the entity (`voxels`), 1 block;
with the mesh the server never found room for it.

Checked in game: `Spike_Trap_Titan` and `Spring_Trap`, touched by a player. Not tested: the large forms, a trap placed by hand from
the inventory, how the spring animation looks. Not done: traps do not hurt creatures, because only players report touched blocks.

## Soft landing

The client sends only the two heights in [EntityLanded](Client-RPCs#entitylanded-40), so the server finds the block: x and z from the player's position, y from the landing height minus 0.1. If the block is Honey or Hexapus, the damage is halved. Soap and Magma have a scale of 1.0, and rows without the field are treated as 1.0.

## Test row

`Data/TestZoo.json` has strips 3 blocks wide, x 14 to 31, z 57 to 59 at ground height, in the order Magma, Honey, Ice, Soap, Mud, Hexapus. A wall of the same materials stands behind them at z 60, y 7 to 9. Use `!tp 22 7 55`.
