# Health and Death

## Maximum health

The client computes full health itself from the entity's PhysicalProperties `Health`
(Creature_Player 1000). The server does not send health until the first damage. Sending
`syncedfullhpvalues` earlier overrides the client's own value.

## syncedfullhpvalues (sync 150)

Writer `FUN_00BEE960`.

| Field | Bits | Encoding |
|---|---:|---|
| current HP | 15 | ranged max 0x7FFF |
| has second value | 1 | |
| second value | 15 | ranged max 0x7FFF, only when the bit is set |

`isdead` is 1 bit.

## Fall damage

See [EntityLanded](Client-RPCs#entitylanded-40). SafeFallHeight 5, DamagePerVoxel 66.

## Regeneration

GlobalConstants: BaseHealthRegenRate 12.5 per second, after HealthRegenPauseTime 7.5 seconds
without damage. The server regenerates and syncs once a second.

## Respawn

Game mode 1 is GameMode_BlueprintStudio, with AutoRespawn true and RespawnDelay 10. In this mode
the death screen (tick `FUN_008FBB10`) counts down and the client does not send
RequestRespawn (ordinal 142, sender `FUN_00773AA0`). The server revives the player itself 10
seconds after death: full health, `isdead` false, and a PlayerSpawned (159) at the spawn point.
PlayerSpawned also works as a teleport.

## Spawn point

The Airship entity has a `landingpadcomponent` with `positionoffset` [0, 0, 2],
`yawoffsetdegrees` 0 and `isgenericlandingpad` false. Other landing pads in `Entities.json`:

| Entity | positionoffset | yawoffsetdegrees | isgenericlandingpad |
|---|---|---|---|
| HomeTeleporter | [0, 0, 3] | 0 | false |
| PVP_Post, PVP_Post_Builder | [0, 0, 1] | 180 | false |
| LandingPad, Team2LandingPad | none | 0 | true |

The client only has the component's data descriptors, so the landing logic ran on the server.
The emulator puts players at the airship pad on first login (no saved position), after death,
and after falling below y = −16. The offset is turned by the airship yaw, with forward
(sin yaw, 0, cos yaw), the same convention the server uses for creature facing. The player yaw is
the airship yaw plus `yawoffsetdegrees`. The point is then moved onto the nearest column within
16 voxels that has a solid voxel with two free voxels above it, searching down from 4 voxels
above the pad. Treating the offset as local to the entity is an assumption: PVP_Post's
180° yaw offset only makes sense that way.
