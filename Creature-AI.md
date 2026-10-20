# Creature AI

Alpha 10 (client 36731). What the client expects from the server so that creatures move, notice
players and attack. The server decides everything; the client only plays what it receives.

## Status in the emulator

Creatures stand still. They take damage, are knocked back, die, drop loot and respawn. They do
not notice players, chase or attack. The old chicken wander and flee code in `AiManager` is
inherited and never runs: it checks an `AiCapabilities` value that no creature has.

## Data

Every creature's `clientenemyaicomponent` names its `EnemyAIComponentData` through
`constantdata` (for example `wolf_fighter`). From there:

| GeoData | Field | Meaning |
|---|---|---|
| `EnemyAIComponentData` | `AICapabilities`, `EntityTypes`, `RelationshipTable` | the creature's AI profile |
| `AICapabilities` | `AIFightingAbility`, `AwarenessTrait`, `AIHearingTrait`, `AIPersistenceTrait`, `MovementTrait`, `AvoidanceRange`, `TerritorialType`, `TimeSegmentDefault` | traits |
| `AIAwarenessTraits` | `AggroSeenDistance`, `AggroSeenMinAngle`, `AggroCloseRangeDistance`, `AggroCloseRangeAngle`, `WakeFromSleepDistance` | when a player is noticed |
| `AIHearingTraits` | quiet, normal and loud ranges, awake and asleep | |
| `AIPersistenceTraits` | `HuntTimeAfterHitInSeconds`, `IgnoreAfterLostTime`, taunt values | how long a target is chased |
| `AIFightingAbilities` | `AbilitySelectionTable`, `AttackTime` (next attack 1.5 to 3 s and others), near and far range zones, `DodgeProbability`, `IsRangedFighter`, squad values | how it fights |
| `AbilitySelectionTable` → `AbilitySelectionList` | rules: a condition (`Condition_AiInMeleeRange`, `Condition_AiIsInMeleeBehaviour` and others) selects actions by tag (`ActionMelee`, `ActionSwipe`, `ActionProjectile`, `ActionKick`) | which attack |
| `Abilities` | the entity's `defaultactions` (for example `abilities_wolf`) lists its EquippedActions (`Ai_Bear_Claw`, `Ai_Bear_Swipe`) | the attacks it has |

Example, `Forest_Skitterling_Fighter_0`: `Skitterling` → `Ai_Beast_Spider`; awareness
`Awareness_Prey` (seen within 12, angle 270, close range 2); persistence 15 s after a hit;
fighting `FightingSkill_Spider` (next attack 1.5 to 3 s, near zone 4 to 7, far zone 7 to 10),
selection table `Beast_withMelee` → list `HasMeleeAttacks` while
`Condition_AiCanPathToTarget` holds.

## RPCs for creature actions

The client registers handlers for these (see [RPC Ordinals](RPC-Ordinals#client-handlers)).
All of them need net `+0x1C` bits 5 and 6 and look the entity up, then its ActionComponent.

| RPC | Handler | Effect |
|---|---|---|
| 77 EntityPerformedAbility | `FUN_007D1430` | the entity performs an action: action context (position, direction, target), the action looked up by the optional u32 (`FUN_007D8540`), started through `FUN_00C67550` |
| 78 EntityStartedSequentialCombo | `FUN_007D1730` | starts a sequential combo (`FUN_007D8620`, `FUN_00B4CBF0`) unless the ActionComponent says no (virtual `+0x44`) |
| 79 SetEntityActionState | `FUN_007D1610` | moves a running action to another state (`FUN_00B46A50`) |
| 80 EntityActionRecovery | `FUN_007D16A0` | recovery for a running action (`FUN_00C740F0`, value × `DAT_0125A69C`) |

The server-to-client payload of 77 (reader `FUN_007F21E0`) has the same fields as the
client's own [EntityPerformedAbility](Client-RPCs#77-entityperformedability): entity, a second
u32 (the handler looks it up as an entity, `FUN_00C73080`), the action context
(`FUN_007E80E0`), an optional u32 (the action), one bit and a value ranged max 8. Readers of
78, 79 and 80: `FUN_007F2A70`, `FUN_007FEDC0`, `FUN_007F0C60`.

Not yet decoded: the field meanings of 78 to 80, how the attack's hit reaches the player
(damage is the server's: `GlobalConstantsCombat.CreatureVersusPlayerDamage`), and what the client
needs to animate a creature walking.
