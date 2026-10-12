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
