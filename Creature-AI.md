# Creature AI

Alpha 10 (client 36731). What the client expects from the server so that creatures move, notice
players and attack. The server decides everything; the client only plays what it receives.

## Status in the emulator

Every creature with a `clientenemyaicomponent` runs a server-side brain, driven only by the data
below (`Tools/maps/make_creature_ai.py` → `Data/CreatureAi.txt`). Tested in the zoo: the
skitterling notices the player, runs to them and bites (125 damage on an unarmoured player);
chickens flee when hit.

| Step | What the server does |
|---|---|
| Notice | A player within `AggroCloseRangeDistance` inside `AggroCloseRangeAngle`, or within `AggroSeenDistance` inside `AggroSeenMinAngle`, angles centred on the creature's yaw. The reaction is the relationship description's `OnCloseRange` or `OnSight`. |
| Hit | The `OnHit` reaction, and the target is kept for `HuntTimeAfterHitInSeconds`. |
| Keep target | While inside `AggroSeenDistance` or the hunt time. |
| Alert | On noticing a player as Aggressive, an ability tagged `EmoteAlert` plays first, for the `AIAnimStates` `AlertTime` of the capability's `AnimState`. |
| Aggressive | The attack is chosen by the fighting ability's selection table ([Ability selection](#ability-selection)): when an attack is ready the creature picks one ability from the selected pool at random, then runs to its attack range (3D distance) and uses it. Next attack after `NextAttackMinTime` to `NextAttackMaxTime`. Attacks are abilities tagged `ActionMelee`, `ActionShieldBreaker` (super attacks, claws, slams, stampedes), `ActionKick` or `ActionProjectile`; the first three are resolved as melee hits. See [Attack motion and hit area](#attack-motion-and-hit-area). |
| Taunt | When the target cannot be reached (behaviour Taunt) the creature stands and faces it and makes one taunt: an ability of the pool that reaches (for example `Launch_Rock`), otherwise an `EmoteTaunt` ability for the anim state's `TauntTime`. When the taunt ends it ignores that player for `IgnoreAfterTauntTime` (persistence trait; 5 s for the bandit, 10 s for the skitterling): it drops the target, plays `EmoteLost`, does not see or hear that player, and takes it again only when hit or after the time. |
| Combat idle | Once per wait for the next attack, standing within reach, an `EmoteCombatIdle` ability; the next attack cuts it (it is sent with the remaining wait as its time). |
| Block | Defenders and guardians raise `Shield_Block_NPC` while the target player swings and the creature waits for its next attack; a hit within 60° of its facing does nothing. See [Blocking](#blocking). |
| Squad | Creatures with the same target share it out: up to `DesiredNearFighters` fight in the near zone, up to `DesiredFarFighters` hold the far zone with ranged attacks only, the rest stay out of combat range. See [Squads and range zones](#squads-and-range-zones). |
| Call allies | After the alert, a creature with an `EmoteBroadcast` ability plays it for the anim state's `BroadcastTime` and calls its allies to the target; again at most every `BroadcastDelay`. See [Calling allies](#calling-allies). |
| Dodge | A creature with `DodgeProbability` > 0 (only `FightingSkill_Biped_Rogue`, 100) may avoid a player's hit: no damage, it jumps aside with [281 EntityDodged](#dodging). See [Dodging](#dodging). |
| Lost | When a hunted (Aggressive) target is dropped, an `EmoteLost` ability plays (`LostTime`, or the ability's own time when it is 0). |
| Victory | When the target player dies, an `EmoteVictory` ability plays and the target is dropped. |
| Scared | Run away from the target at `RunSpeed`. |
| Hearing | Players make sensory events: footsteps from their `characterstateid` (Walk → WalkingFootsteps, Run → RunningFootsteps, Sprint → SprintingFootsteps, Swim), Attack (an action list with an attack), Dig, Build (block or device placed), Land. `GlobalConstants.SensoryEventLoudness` gives each event's loudness; the hearing trait gives the range per loudness (`Awake1QuietRange` 4, `Awake2NormalRange` 8, `Awake3LoudRange` 20 for the skitterling). An event in the `OnHearing` event list within range triggers the `OnHearing` reaction. |
| Movement type | Chasing uses the movement trait's `ToAttack` type when an attack is ready and `ToTarget` otherwise (Walk, Run or Sprint speed; Run when the trait has no such state). |
| Back off | Creatures whose movement trait has `BackOffAfterAttack` (bears, wolves, some bipeds) move away after a melee attack, turned by `MinAngleOffset` to `MaxAngleOffset` to a random side, until `NearRangeMin` or the next attack. `LookAtTarget` keeps them facing the target. |
| Low health | Below `RunFromTargetHealthThreshold` × max health a creature with a target flees (chickens 0.9). |
| Sleep | Without a target, a creature whose time slot's sleep trait `CanSleep` falls asleep after `MinTimeIdleToSleepInSeconds` to `Max…` and sleeps `MinTimeToSleepInSeconds` to `Max…` (mental state Sleep). The slot is `TimeSegmentDefault`, or a `TimeSegment` covering the time of day (`StartTime` 0.75 to `EndTime` 0.25 is night). It wakes on timeout, a player within `WakeFromSleepDistance`, a hit, or a sound within the `Sleep*Range`. Asleep it does not see. Tested: a zoo chicken slept 5 minutes. Creatures given a mental state by the map never sleep (they still wander). |
| Wander | Without a target, awake, a creature waits `MinTimeToIdleInSeconds` to `Max…` of its time slot's restlessness trait (`Default_Restlessness`, 3 to 16 s), then walks at `WalkSpeed` to a random point within `MaxDistanceFromSpawnPosition` of its spawn point. |
| Home range | A creature with a target further than `HomeRange` from its spawn point drops the target and returns at its `ToTarget` speed until within `MaxDistanceFromSpawnPosition`. Not while its hunt time after a hit (`HuntTimeAfterHitInSeconds`) runs: a hit on the way home makes it fight again, and it turns home only when that time is over. |
| Avoidance | A moving creature does not walk into other living creatures within its `AICapabilities.AvoidanceRange` (2.5 m for all fighters and prey, 0 for the rest): the part of its step that points at such a neighbour is removed, so it slides past; head-on it turns 90° to the right; when no direction is free it stands. See [Avoidance](#avoidance). |
| Circling | A creature whose fighting skill has `CircleTarget` (wolves, bears, raptors, rogues, defenders, guardians, flying bugs and others), in the near zone and in reach while it waits for its next attack, walks around the target at `WalkSpeed`, facing the way it walks (four-legged creatures have no sideways walk), instead of a combat idle emote. The side is chosen at random after each attack. |
| Crowded attacks | The wait for the next attack is multiplied by 1 + `AttackTimeModifier` × (near-zone fighters − `MinNumForAttackTimeModification`), never less than × 1 (`AttackTime`: 0.2 and 1 for every skill in 36731, so three near fighters wait 1.4 times longer). |
| Creature fights | Creatures notice, hit and kill each other by their relationship tables (wolves attack bandits and prey, bandits attack wolves and big cats, run from bears). See [Relationships between creatures](#relationships-between-creatures). |
| Spawn protection | A player is invisible to creatures (not seen, not heard) for `GlobalConstants.AIInvisibilityOnSpawnTime` (10 s) after entering the world and `AIInvisibilityOnRespawnTime` (5 s) after a respawn. A hit from the player still makes the creature react. Reading these constants as player protection is the emulator's interpretation of the names. Tested in game. |
| Friendly, Ignore | Nothing. |
| Movement | Position and yaw on `smoothedtransformcomponent`. A step may rise by `max(1, JumpHeight)` and drop by up to 6 m; walls are walked round and water is swum. See [Finding the way](#finding-the-way). Above empty space it falls at 20 m/s² (the player's measured fall acceleration) and acts only after landing. `inputmovementdirection`/`inputmovementspeed` and `characterstateid` (Idle 0, Walk 3, Run 4, Sprint 5, Swim 6) are synced as well. |
| Attack | [EntityPerformedAbility](Client-RPCs#77-entityperformedability) to all players (see below). During the attack the creature lunges by the action's charge group; the hit is checked at charge + `BeginFactor` × active time against the hit area. See [Attack motion and hit area](#attack-motion-and-hit-area). |
| Nothing to choose | When the selection pool has no attack (for example `Rawbone_Mage` outside melee range), the creature moves towards the target until a rule of its table selects something. |
| Territory | A creature with `TerritorialType` `Territorial` (pack leaders, beastmasters, scarab queens, Rawbone mages and summoners; 84 creatures) does not follow a target that is further than `HomeRange` from its spawn point: it takes the Taunt behaviour (stands, uses what reaches, taunts, then ignores the target for `IgnoreAfterTauntTime`). This follows `Condition_AiIsTaunting` = `!Condition_AiCanPathToTarget` or (`Condition_AiIsTerritorialType` and `Condition_AiTargetIsOutsideHomeRange`). The difference between `Defending` and `Free` is not known. Tested in game with `Forest_Bear_Leader_0`. |
| Damage | `GlobalConstantsCombat.CreatureVersusPlayerDamage` at creature level + weapon and action modifiers − player armour (see [Health and Death](Health-and-Death#combat-damage)). |

Only bipeds (40 ability sets) have alert, lost and victory emotes. Tested with
`Forest_Human_Fighter_0`: alert, two sword attacks, lost after the player ran away.

In the game, creatures come from spawners (`TerrainSpawnerMax2` to `4`, `GenericFeatureSpawner`
and others) whose GeoData `SpawnParams` hold `HomeRange` (20 for the terrain spawners) and
`MaxDistanceFromSpawnPosition` (5). The emulator places creatures one by one from the map, so
each map entity names its spawn params (`spawnParams`, default `GenericFeatureSpawner`) and the
spawn point stands in for the spawner. Reading `MaxDistanceFromSpawnPosition` as the wander
radius and `HomeRange` as the chase limit is the emulator's interpretation of the names; the
original server code is not available. The flock zones (`CanWalkaboutInFlockZone` is false for
`Default_Restlessness`) do not exist on emulator maps.

### Respawn

`SpawnParams[].RespawnStyle` and `RespawnDelay` (one value, or `MinMax`) say when a killed creature comes back: 360 s for
`GenericFeatureSpawner` and the terrain spawners, 60 s for `Quest_SpawnParams`, never for the `_NoRespawn` params. The emulator counts from
the removal of the corpse, 5 s after the death. `Quest_SpawnParams` is used for the creatures, bosses and crates of
[adventure landmarks](Adventure-Quests). The 60 s were checked in game, the 360 s were not.

Times: action `UseTime*` × creature `UseTime*` × `UseTime_Default`. Reach: action `Reach` ×
creature `Reach` (skitterling bite 0.8 × 2.2 = 1.76).

Relationship to a player: the table's row with `BlueprintName` `Player`, else its row with no
blueprint and no entity types, following `BaseTable`. Rows with a `Condition` come first and
apply only while it holds, see [What the player wears](#what-the-player-wears). Of the 689 creatures, 657 are FightOnSight-like (Aggressive on sight and close range).

`ChargeInOdds*` needs nothing: every real fighting skill has AttackWhenRange 1, Dummy 0, Swing 0,
so a creature always attacks in range. `TauntTracking*` is off in 36731 (`TauntTrackTime` 0 in
every persistence trait), as are `IgnoreAfterLostTime`, `RunSpeedModifier` and
`RunTimeFromTargetInSeconds` (0 everywhere). The client only loads the AI fields (for example
`FUN_00D67660`, `FUN_00D62FB0`); the AI code is not in the client.

Not implemented: `IsARelentlessAttacker` (bear, two colossaurs, plant) and `CanHide` (55 of 58 rows): only the flags are known, not what the original did with them. Creatures do not hear each other. `InstantResponseToHearingEventList` is empty in all 11 rows, so it needs nothing.

### What the player wears

Only `Relationship_Fennec` has rows for what a player wears (test `HasResourceEquipped` on the target):

| Condition | Items | Relationship |
|---|---|---|
| `Condition_AiTargetHasFullChickenSuitOn` | all four `Armour_Settler_Animal_Chicken_*` | FightOnSight |
| `Condition_AiTargetHasBunnyHeadEquipped` | `Armour_Settler_AnimalHat_BunnyEars_Head` | FriendlyOnSightFleeOnHit |

The generator writes them as `wearing <table> <items> <OnSight> <OnCloseRange> <OnHit> <OnHearing> <sounds>`; `CreatureAi.ReactionsTo(player)` takes the first row whose items are all worn, else the normal reactions. Tested: an arctic fennec ignored a player, attacked the same player in the chicken suit, and ignored them again with the bunny ears. The two `Condition` rows of `Relationship_DartTrap` are about traps, not clothes, and are not read here.
Whether the creature animates from `inputmovement*` or from the position updates is not yet
known.

## Finding the way

The AI code is not in the client and no original path data is known, so this is the emulator's reconstruction
(`Managers/World/GroundPath.cs`). Only the numbers named after a data field come from the game.

| Rule | Value |
|---|---|
| Step up | `max(1, JumpHeight)`. In the client `SharedVoxelDatas.CanStepUp` is true for every voxel but `Entity_Hazardous`, so one block is a step for everybody. Many bears have `JumpHeight` 0. |
| Drop | at most 6 m |
| Direct way | tried first, in steps of 0.4 m |
| Search | when the direct way is blocked: A* over cells, at most 24 m from the creature and 3000 cells, diagonals only when both sides are free |
| Budget | 3 searches per tick on the server; a path is kept for 2 s, a failed search is repeated after 1 s |
| Used by | chasing, holding a zone, wandering, returning home |
| Fleeing | straight away from the target; when that is blocked, turned directions are tried |
| No way | the creature counts as blocked: [Taunt](#status-in-the-emulator), then it ignores the target. The block is cleared as soon as a way appears. |

**Water.** Voxel 50 is not ground. Water one block deep is waded through. In deeper water a creature with
`PhysicalProperties.SwimSpeed` > 0 swims with its feet one block below the surface, at most at `SwimSpeed`, with character state Swim (6);
a creature with `SwimSpeed` 0 treats deep water as a wall. `CreatureAi.txt` holds the value as `swim`.

**Sight.** `OnSight` needs a free line between the creature and the target (sampled every 0.25 m, solid voxels block it, water does not).
`OnCloseRange` does not need it. Abilities tagged `ActionProjectile` are used only with a free line.

Tested in game: a bear behind a U-shaped wall did not see the player; after a hit it walked round the wall and struck, and later walked
round it again on the way home. A bear climbed three one-block steps to a player on a platform. Below a player on a 6 m pillar a bear
gave up after the taunt ("cannot reach, ignores it for 20 s"). Bears swam across a four-block-deep pool in both directions.

## Mood, look direction and sounds

What the server sends so that a creature looks as if it fights:

| Data | Values | Client |
|---|---|---|
| Mood on `clientenemyaicomponent` | 1 Aggressive | entity event 0x69, animation trigger `ToAnger`. With the local player as target it also drives the battle music (`FUN_007C2BD0`, `FUN_00A8D200`). |
| | 4 fleeing | event 0x68, trigger `ToFlee` |
| | any other (0) | event 0x6A, trigger `ToPassive` |
| Target entity | the hunted entity, 0 without one | see above |
| `clientlookatcomponent` | see below | turns the head, at most 70° |

`clientlookatcomponent` (reader `FUN_00C1E920`, users `FUN_00C1DF00`, `FUN_00C1E360`):

| Sync | Field | Encoding |
|---:|---|---|
| 0 | lookatmode | ranged max 5: 0 along the body, 1 entity, 2 voxel, 3 position, 4 pitch and yaw |
| 1, 2 | pitch, yaw | ranged max 0x6400, bias 0x3200, 1/32 units |
| 3 | voxel | position |
| 4 | position | position |
| 5 | entity id | uint32 |
| 6 | data | not studied |

The emulator uses mode 1 with the target while a creature hunts and mode 0 otherwise.

### 290 AiStateAudioEvent (`FF A9`)

Server to client. Reader `FUN_007D8F50`, handler `FUN_007D3440`. Entity id as uint32, then the audio state, ranged max 0xD (4 bits).

| State | Meaning | State | Meaning |
|---:|---|---:|---|
| 0 | Sleeping | 7 | Alert |
| 1 | Attack | 8 | Circle of death |
| 2 | Idle | 9 | Lost |
| 3 | Broadcast | 10 | Waking |
| 4 | Fleeing | 11 | Spawn attack |
| 5 | Running to target | 12 | Out of stamina |
| 6 | Taunt | | |

The emulator sends it when the state changes and for every performed ability. The packets were accepted by the client; the sounds
themselves were not listened to.

## Interrupting an action

`EntityActions[].AttackAction.AttackCancelling` says which running actions of the victim an attack cancels
(`Tools/maps/make_attack_effects.py` → `Data/AttackEffects.txt`).

| Attack | Cancels always | Cancels only in the charge phase |
|---|---|---|
| Kick | ActionBlock | |
| Super attacks (`SuperAttack_*`) | ActionBlock, ActionKick, Attack_Quick, Attack_Basic | ActionImmobilise, ActionProjectile, ActionSpawn, ActionTeleport, Attack_Heavy, Attack_Power, for some also ActionShieldBreaker |

When the victim's action is cancelled the server sends [80 EntityActionRecovery](#fields-of-78-to-80) with kind 1 and the action's
`UseTimeMiss` (the field holds at most 10 s; `Shield_Block_NPC` has 12 s and is cut to 10). The creature stands for that time. A shield also
gives the victim `Perk_Vulnerable_Shield` for the same time. The rule applies to players' actions too.

Every hit that does damage gives the victim `Perk_AttackedRecoverySlowdown` for 0.5 s; creatures, which the server moves, walk at half speed for that time.

Tested in game with `Arctic_HumanA_Defender_0`: three kicks into the raised shield, each broke it for 10 s. A super attack cancelled the rest of an `Ai_Bear_Swipe` (0.63 s recovery). Not tested: a player whose action is cancelled.


## Performers

An entity's ActionComponent keeps its performers in a sorted map (keys at `+0x40`, values at
`+0x54`, lookup `FUN_00B4CAB0`, insert `FUN_00B4C2F0`). The performer constructor
`FUN_00C72C50` takes the key; RPC 77 names the performer by that key in the first optional u32 of
the action context. Keys are `CalculateHash` of a name:

| Created in | Name | Key |
|---|---|---|
| `FUN_00B4BB50` (ActionComponent setup) | `Default Performer` | `0x29485EFC` |
| `FUN_00CEF9B0` | `Projectile Performer` | `0xC370169B` |
| `FUN_00D19550` (equip location) | `%s Equip Location Performer` | LeftHand `0x159EA33C`, RightHand `0x61E66FB0`, Legs `0x3C15640D` |

Location names come from the table at `0x0140C63C`: LeftHand, RightHand, Head, Torso, Legs,
Arms, Special, Backpack. The player's sword and dagger swings use the hand performers, its kick
the Legs one. Creatures use `Default Performer`.

For a creature attack the server sends: entity = the creature, item = 0, performer = Default
Performer, properties = CRC of the action's PhysicalProperties, position and direction of the
creature towards its target, power 32, target flag 1 with zeros, action = CRC of the
EquippedAction name, the bit 1, slot 0. The client plays the attack animation.

The client ignores RPC 77 while the performer is still busy (`FUN_00C73780`).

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

## Ability selection

Each `AIFightingAbilities` row names an `AbilitySelectionTable` (28 tables; for example
`Biped_Fighter`, `Beast_withMelee`, `Beast_withMeleeAndRanged`). `GlobalConstants.AIAbilityConstants`
names the tag of each ability role: `MeleeAbilityTags` ActionMelee, `RangedAbilityTags`
ActionProjectile, `TauntAbilityTags` EmoteTaunt, `CombatIdleAbilityTags` EmoteCombatIdle,
`AlertAbilityTags` EmoteAlert, `LostAbilityTags` EmoteLost, `VictoryAbilityTags` EmoteVictory,
`BroadcastAbilityTags` EmoteBroadcast, `BlockAbilityTags` ActionBlock, `ShieldBreakerAbilityTags`
ActionShieldBreaker, `SpawnAbilityTags` ActionSpawn, ActionSpawn_Attack, ActionSpawn_Defence,
`TeleportAbilityTags` ActionTeleport, `ImmobiliseAbilityTags` ActionImmobilise.

**Table.** `AbilityTableSelectionRule[]`: `{AbilitySelectionList, Condition {Condition, Invert}}`.

**List.** `AbilitySelectionRule[]`: `{ActionTagList, Condition {Condition, Invert}, SelectIfTrue,
Frequency}` (Frequency is 0 or 1 in 36731).

Example, `Biped_Fighter` (the forest bandit):

| Table rule | List | List rules |
|---|---|---|
| `Condition_AiCanPathToTarget` | `HasMeleeAttacks` | ActionMelee if `Condition_AiIsInMeleeBehaviour`; ActionMelee if `Condition_AiHasMeleeActionInRange`; ActionProjectile if `Condition_AiIsInRangedBehaviour` |
| `Condition_AiHasProjectileActionInRange` | `HasRangedAttack` | ActionProjectile, ActionMelee if `Condition_AiIsInMeleeBehaviour`; ActionProjectile if `Condition_AlwaysTrue` |

The conditions are ordinary `Conditions` rows with AI tests:

| Test | Arguments | Meaning |
|---|---|---|
| `Ai_IsInBehaviour` | `Behaviour`: Melee, Ranged, Taunt, CloseRange, SensoryEventResponse, Immobilise, Teleport, Spawn | the creature's current behaviour |
| `Ai_HasActionInRange` | `ActionTagList` | one of its abilities with one of the tags reaches the target |
| `Ai_CanPathToTarget` | | the creature can walk to the target |
| `Ai_IsEntityUsingAbilityTag` | `ActionTagList`, `EntityType` TargetEntity | the target is using an ability with one of the tags (attacking, or ActionBlock) |
| `Ai_HasImmobilisedPlayer` | | a perk applied by one of this creature's projectiles is still active on some entity (emulator: perks remember the creature that launched them) |
| `Ai_HasEnoughSpawnBudget` | | the creature may summon now (see [Summoning](#summoning)) |
| `Ai_TimeSinceLastSummonIs` | `Seconds` | more than this many seconds since its last summon |
| `CompareValue` | `Value1`, `Operator`, `Value2` | only one form is used by AI conditions: `Condition_SourceLowHealth` = SourceEntity `HealthFraction` LessThanOrEqual 0.25 |
| `ConditionAndList`, `ConditionOrList` | references with `Invert` | for example `Condition_AiShouldUseRanged` = Ranged or Taunt behaviour, or (not `Condition_AiCanPathToTarget` and `Condition_AiHasAnyActionInRange`) |
| `Constant` | `True` | `Condition_AlwaysTrue` |

The selection runs on the server; the client only receives the chosen action
([77](Client-RPCs#77-entityperformedability)). How the original server applied the tables is not
known, so these rules are the emulator's:

1. **Pool.** For each table rule whose condition holds, in order, take its list; for each list rule
   whose condition result equals `SelectIfTrue`, add every creature ability having **any** of the
   rule's tags. "Any" follows the name `Condition_AiHasAnyActionInRange` (tags ActionProjectile,
   ActionMelee) and is used for selection rules too.
2. **Behaviour.** SensoryEventResponse on the first decision after a sound picked the target;
   Immobilise when the creature has an ability tagged with one of `ImmobiliseAbilityTags`
   (ActionImmobilise) that reaches the target and nothing it launched holds a perk on anyone yet;
   Ranged when `IsRangedFighter`; Taunt when the target cannot be reached; Melee otherwise.
   "Cannot be reached": a step on the way is higher than `JumpHeight`, or a melee ability reaches
   the target horizontally but not in 3D (the target stands above). This is checked again on every
   decision: as soon as a melee ability reaches the target in 3D, the creature is no longer blocked
   and a running taunt no longer leads to ignoring the target. Without this, a player jumping onto a
   skitterling (jump height 2.5 m, bite reach 1.76 m) passed above its reach for a moment and then
   stood on it unharmed for the taunt and the 10 s of ignoring. How the original decides this
   (`Ai_CanPathToTarget`) is not known; the rule is the emulator's. Teleport is described
   [below](#teleporting). CloseRange and Spawn are never set.
3. **Target state.** `Ai_IsEntityUsingAbilityTag` is true when the target player's current action
   has one of the condition's tags (see [What the player is using](#what-the-player-is-using)).
4. **Choice.** When an attack is ready, one ability of the pool is planned at random and kept until
   used; a planned ability out of reach makes the creature run to it. A bandit with two swords and
   `Launch_Rock` (reach 12) in its pool therefore sometimes throws from range and sometimes runs in.
   Abilities without ActionMelee or ActionProjectile (emotes such as `Howl`) count as in reach.
5. Unsupported tests are false.

Data: `selectiontable`, `selectionlist` and `condition` lines in `Data/CreatureAi.txt`, and the
creature fields `selection`, `ranged` (`IsRangedFighter`), `taunt` (`AIAnimStates.TauntTime`) and
`ignoretaunt` (`AIPersistenceTraits.IgnoreAfterTauntTime`).

### Teleporting

The rooted spitting plants (`FightingSkill_Plant`, table `StaticBeast_withTeleporter`) are the only creatures that use it: `Ai_SpittingPlant_Teleport`, tag ActionTeleport, 1 s charge, then `OnActiveWindowEntered.VoxelActions` `Teleport`. That voxel action has the category `TeleportAction` and no parameters, and its handler in the client (vtable `0131D0E4`) does nothing of its own: the server moves the creature with the normal position sync, the client plays the action.

From the data: `TeleportCooldown` 5 s, `MaxYTeleportDistance` 5 blocks, list `HasTeleport` (ActionTeleport always, ActionProjectile when it reaches). `Condition_AiCanTeleport` (10 s since the last teleport) is not used by any list.

The rest is the emulator's reconstruction:

- the Teleport behaviour is set when the creature has an ActionTeleport ability, more than `TeleportCooldown` has passed since the last one, and no melee ability reaches the target;
- at the start of the active window it moves to a random place around the target, at least 3 blocks away and at most the reach of its melee attack (4.5). The place must be dry ground with 2 free blocks above, at most `MaxYTeleportDistance` higher or lower, inside `HomeRange`, 3 blocks from other creatures and in sight of the target. After 24 failed tries it stays where it is.

Tested on a home island: a `SpittingPlant_0` 11 blocks away teleported next to the player, hit with its swipe or spat, and did it again when the player had moved.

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
(`FUN_007E80E0`), an optional u32 (the action), one bit and a value ranged max 8; field meanings
on [Client RPCs](Client-RPCs#77-entityperformedability). Readers of
78, 79 and 80: `FUN_007F2A70`, `FUN_007FEDC0`, `FUN_007F0C60`.

### Fields of 78 to 80

All three start with the entity (full-width u32) and an optional u32 (`FUN_007EA4B0`: one bit, then
a full-width u32 when the bit is set; absent means "none", `DAT_01437418`), the same encoding as
the performer key of [77](Client-RPCs#77-entityperformedability).

| RPC | Fields after the entity | Client effect |
|---|---|---|
| 78 EntityStartedSequentialCombo (`D4`) | optional u32 combo CRC; 1 bit | looks the combo up in the entity's combo map (`FUN_00C833F0`, `FUN_007D8620`) and starts it with the bit (`FUN_00B4CBF0` → `FUN_00D4F380`); skipped while the ActionComponent's virtual `+0x44` returns true |
| 79 SetEntityActionState (`D5`) | optional u32 performer key; phase, ranged max 4 (3 bits) | finds the performer (`FUN_00B4CAB0`); unless the entity is locally controlled (`FUN_00C73780`), the performer already is in that phase or has no action (`+0xC`), sets the phase (`FUN_00B46A50`) |
| 80 EntityActionRecovery (`D6`) | optional u32 performer key; recovery kind, ranged max 3 (2 bits); time, ranged max 0xA00 (12 bits) × 1/256 s (`DAT_0125A69C`), so 0 to 10 s | if the performer has an action, stores the kind at performer `+0xE0` and puts the action into phase Recover for that time (`FUN_00C740F0` → `FUN_00B469D0(3, time)`) |

Phases (enum names at `0x01401948`): 0 Idle, 1 Charge, 2 Active, 3 Recover; 4 is the count.
Entering Active from Charge computes the charge strength (`FUN_00B46790`).

Recovery kind, read by `FUN_00851C60` when it chooses the phase animation (`FUN_00851CE0`,
four phase animations of 0x10 bytes per action):

| Kind | Animation during Recover |
|---|---|
| 0 | the action's normal Recover animation |
| 1 | the action's alternative recover animation (`FUN_00852A40`, table at `+0x10`); the client sets this kind itself when an action is interrupted (`FUN_00C73F50`) |
| 2 | the Idle phase animation |
| 3 | as 0 |

Example, 80 for entity 42 with the default performer `0x29485EFC`, kind 1, 0.5 s (128): bytes
`D6 00 00 00 2A`, then the bits `1`, `0x29485EFC` (32), `01` (2), `000010000000` (12).

The emulator sends none of 78 to 80: a creature attack is one 77 and the client plays the
action's charge, active and recover times itself. When the original server sent them (combo
creatures, a server-side stagger or block) is not known.

## Blocking

### Data

| Item | Where | Value in 36731 |
|---|---|---|
| `Shield_Block_NPC` | `EquippedActions` | tag ActionBlock, `ProgressionStyle` HoldActive, `ActiveWindow` All, properties `Action_Ai_Shield_Block` (all `UseTime*` 1), window-entered always-action `Block_NoParry` |
| `Shield_Block` (player) | `EquippedActions` | the same with always-action `Block` |
| `Block`, `Block_NoParry` | `AlwaysActions`, category BlockAction | `BlockAction.Angle` 120, `ParryAction` empty |
| `HasShield` | selection list | ActionBlock if `Condition_AiIsTargetAttacking`; ActionBlock if not `Condition_AiCanPathToTarget` |
| `Condition_AiIsTargetAttacking` | `Conditions` | `Ai_IsEntityUsingAbilityTag` TargetEntity, tags ActionMelee, ActionProjectile, ActionShieldBreaker |
| `Condition_AiTargetIsBlocking` | `Conditions` | the same with ActionBlock (used by `HasKick` and `HasShieldBreaker`) |
| `MinBlockKnockback` | `GlobalConstants.Combat` | `KnockbackDistance` 2, `KnockbackStrength` 100: the push a blocker gets |

Selection tables with `HasShield`: `Biped_Defender` and `Biped_Guardian` (always), `AllAbilitiesSelector`
(when the target attacks). Creatures: `*_Defender_*` (32) and `*_Guardian_*` (17).

### What the player is using

The player's client sends [77 EntityPerformedAbility](Client-RPCs#77-entityperformedability) when a
swing starts and RunActionList at the hit (about 0.6 s later in captures with a two-handed sword).
The server reads the action CRC at the end of 77 (after entity, item, performer, properties,
position, direction, power and the target block), looks the EquippedAction up by CRC32 of its name
and keeps its tags as the player's current action.

The current action ends at the next RunActionList from that player (except an ActionBlock action,
which is held), or after the action's charge + active + recover time
(`UseTime*` × `Creature_Player.UseTime*` × `UseTimes`; 3 s for `Sword_Basic_1`, an upper bound
because player actions take their real length from the animation).

Data: `Data/ActionStats.txt` columns `Tags` and `PlayerDuration`.

### In the emulator

How the original server timed the block is not known. The emulator's rules:

1. A creature in the near zone that waits for its next attack (`NextAttack` not reached), whose
   target is using an ActionMelee, ActionProjectile or ActionShieldBreaker action, and whose
   selection pool holds an ActionBlock ability, stops, faces the target and performs that ability
   ([77](Client-RPCs#77-entityperformedability)) with the remaining wait as its time. The shield is
   down when the next attack is due.
2. While that ability runs, a player hit is blocked when the attacker is within half of the block
   angle (60°) of the creature's facing: no damage, no HitOccurred, no knockback. It counts as a hit
   for targeting (the creature takes the attacker as target).
3. The shield counts as up for the whole ability; the raise animation is not waited for.
4. A creature can not block during its own attack, so it is open to hits while it swings, and
   from the side or behind.

Tested in game with `Forest_Human_Defender_0`: two front hits blocked (0° off its facing), the
hits during its attack went through.

**Players** block the same way: while the player holds an ActionBlock action (from 77 until 78, 79 or 80 of the same player) a creature's
hit from within 60° of their facing does no damage. The server sends [CombatResult](Health-and-Death#combatresult-48) with BlockResult 1 and pushes the
blocker by `MinBlockKnockback`. Tested with `Weapon_Forest_Royalist_Shield_0`: a bear claw from 55° off was blocked, 0 damage, 1.6 m push.

## Avoidance

`AICapabilities.AvoidanceRange` is 2.5 for 50 capabilities (every fighter and prey) and 0 for
the others. 36731 has no body radius for creatures in GeoData or in the entity blueprints, and
the client has no avoidance code (the AI runs on the server). Without it creatures walk through
each other on the server, and the client, which collides characters itself, shows them jumping
in front of the creature they pass.

The emulator's rule (separation steering, its own design), applied to every step a creature
takes (chase, wander, return home, hold, circle; not to dodges and knockbacks). `d` is the wanted
unit direction:

1. Neighbours are the other living creatures (`clientenemyaicomponent`, not dead) within
   `AvoidanceRange`, measured horizontally, except the creature's own target.
2. For each neighbour at distance `r`, with `away` the unit vector towards it and
   `push = 1 − r / AvoidanceRange`: `steer -= away × push`. When the neighbour is ahead
   (`a = dot(d, away) > 0`), `steer += side × perp(away) × push × a`, where `perp(away)` is
   `away` turned 90° and `side` picks the turn away from the neighbour's side of `d` (right when
   it is exactly ahead).
3. `steer` starts as `d`. Its length (clamped to 1) scales the speed and its direction is the
   step and the facing. Below 0.15 the creature stands for this update.

Every term changes smoothly with the distances, so the direction does not flip between updates
and the target's pull is never switched off. Two earlier rules failed in game: removing the
closing component of the step and turning 90° head-on made crowds shake left and right; standing
whenever the step would close in on a neighbour froze whole groups.

Tested in game: a group of bandits walks around each other and to the player, without shaking.

Data: creature field `avoidance` in `Data/CreatureAi.txt`.

## Squads and range zones

### Data

`AIFightingAbilities`, per fighting skill:

| Field | Biped_Fighter | Biped_Archer | Beast_Wolf | Meaning in the emulator |
|---|---|---|---|---|
| `NearRangeMin`, `NearRangeMax` | 4, 7 | 10, 13 | 7, 7 | near zone; `NearRangeMin` is also where back-off ends |
| `FarRangeMin`, `FarRangeMax` | 7, 10 | 10, 13 | 7, 10 | far zone ring (min and max are swapped for Biped_Rogue: 10, 3; the emulator takes the smaller as inner) |
| `SquadAttackScoring.AttackPriorityScore` | 0 | 0 | 0 | added to the creature's rank (10 for Beastmaster, Bug_Queen, Bug_Veteran, Raptor_Leader, Rawbone_Mage, Rawbone_Summoner) |
| `SquadAttackScoring.HitRecentlyScore` | 2 | 2 | 2 | added to the rank while hit within `AICapabilities.TimeForHitRecently` (30 s for bandits) |
| `SquadAttackScoring.NearRangeZoneScore` | 3 | 1 | 3 | value of the near zone |
| `SquadAttackScoring.FarRangeZoneScore` | 1 | 4 | 1 | value of the far zone |
| `SquadAttackScoring.OutOfCombatZoneScore` | 0 | 5 | 0 | value of staying out of combat range |
| `SquadLeaderValues.DesiredNearFighters` | 3 | 3 | 4 | places in the near zone |
| `SquadLeaderValues.DesiredFarFighters` | 2 | 2 | 2 | places in the far zone |
| `SquadLeaderValues.MinAngleToNextAI` | 30 | 30 | 30 | least angle between holders around the target, degrees |

A skill with `NearRangeMax` 0 or both far values 0 (Bug_Queen, Plant) has no zones: it always
fights as Near. The client has no squad logic and no squad RPC; all of it is server AI.

### In the emulator

How the original server used these values is not known. The emulator's rules, run every AI
update (100 ms):

1. **Squad.** All creatures with a target and the Aggressive reaction, grouped by target (any
   entity family).
2. **Rank.** `AttackPriorityScore`, plus `HitRecentlyScore` when the creature was hit within
   `TimeForHitRecently`; ties: the creature already nearer in zone order (Near before Far before
   Out), then the one nearer to the target.
3. **Leader.** The first creature in rank order; its `SquadLeaderValues` set the places for the
   whole squad.
4. **Zones.** In rank order each creature takes the zone with the highest score of its own
   `SquadAttackScoring` among those with a free place (Out always has one). Equal scores take the
   nearer zone. A bandit squad of six: three Near, two Far, one Out. Every ranged skill (archers,
   bombardiers, spitters: Out 5 > Far 4 > Near 1) always takes Out.
5. **Near** fights as before (chase, attack, back off).
6. **Far and Out** use the Ranged behaviour and drop melee abilities from the selection pool.
   The selection lists rely on this: `HasMeleeAttacks` holds
   `ActionProjectile:Condition_AiIsInRangedBehaviour`, which is the only way a bombardier
   (ranged=0) ever selects its bomb. When an attack is ready but the target is beyond the
   projectile's range, the creature moves towards the target until it is in range. Otherwise
   they hold a point around the target:
   - Far: on the far ring; if the creature is outside it, it moves to the middle of the ring.
   - Out: never nearer than the outer far radius; further out it stays where it is.
   - Bearing: its own bearing from the target. Holders are sorted by bearing, and each is pushed to
     at least `MinAngleToNextAI` past the previous one.
   - It walks there at its `ToTarget` speed and faces the target once there.
7. A change of zone is logged: `squad zone Far (target 1704, near 3/3, far 2/2)`.

Tested in game with six `Forest_Human_Fighter_0`: three attacked, two held at 7 to 10 m and threw
rocks, one stood further out; when a near fighter dropped out, the next one moved in.

Data: creature fields `nearmin`, `nearmax`, `farmin`, `farmax`, `squad` (`Attack:Near:Far:Hit:Out`
scores), `leader` (`Near:Far:Angle`), `hitrecently` in `Data/CreatureAi.txt`.

## Calling allies

### Data

| Field | Where | Values in 36731 |
|---|---|---|
| `BroadcastAbilityTags` | `GlobalConstants.AIAbilityConstants` | EmoteBroadcast |
| EmoteBroadcast actions | `EquippedActions` | `Ai_Human_Broadcast`, `Ai_Human_Broadcast_Bow`, `Ai_Human_Broadcast_Hammer` (no area of effect, no window actions; only the animation) |
| `BroadcastTime` | `AIAnimStates` | Default 2.0, BigBiped 2.4, Rawbone 2.0, Bug 2.86, Wolf 3.33, BigCat 3.3 and others |
| `BroadcastDelay` | `AIAnimStates` | 45 s (Default, BigBiped, Rawbone), 90 s (the others) |
| `EntityTypes` | `EnemyAIComponentData` | for example `EntityType_Bandit-Standard`, `EntityType_Beast-Wolf` |

Only bipeds and rawbones have an EmoteBroadcast action (394 creature abilities), so only they
call. The `broadcast` and `broadcast_wolf` clips exist in the wolf and big cat animation sets,
but no action uses them. The client has no broadcast logic and no RPC for it: the call is server
AI, and the client only sees the emote ([77](Client-RPCs#77-entityperformedability)).

### In the emulator

How the original server chose who answers is not known. The emulator's rules:

1. A creature that notices a player as Aggressive plays its alert emote first. Then, if
   `BroadcastDelay` has passed since its last call, it plays a random EmoteBroadcast ability for
   `BroadcastTime` (sent as the time of 77) and calls.
2. Allies: other living creatures whose entity type has the same family, the part before the
   first `-` (`EntityType_Bandit-Standard` and `EntityType_Bandit-Defender` are both
   `EntityType_Bandit`). They must have no target, not be returning home, react Aggressive or
   Scared to hearing, and not be ignoring that player after a taunt.
3. Range: the ally's own loud hearing range, `Awake3LoudRange` (bandits 24 m), or
   `Sleep3LoudRange` when asleep (bandits 12 m; the call wakes it). The call is treated as a loud
   sound that only allies hear.
4. An ally that answers takes the caller's target with its `OnHearing` reaction, as if it had
   heard the player (behaviour SensoryEventResponse on its first decision). It keeps the target
   while the player is within the larger of its loud hearing range and its distance to the
   player at the call; otherwise a far ally would drop the target at once. It does not call
   again itself, because it already has a target and skips the alert.

Data: creature fields `type` (`EntityTypes`), `broadcast` (`BroadcastTime`), `broadcastdelay`
(`BroadcastDelay`) in `Data/CreatureAi.txt`.

## Dodging

### Data

| Field | Where | Value in 36731 |
|---|---|---|
| `DodgeProbability` | `AIFightingAbilities` | 100 for `FightingSkill_Biped_Rogue` (capabilities `Ai_Biped_Rogue`, `Ai_FTUE_Biped_Rogue`), 0 for the other 45 |
| `DodgeDistance`, `DodgeSpeed` | creature `PhysicalProperties.Stat` | `Creature_Base_Biped` 4 m at 7 m/s, `Creature_Base_Rawbone` 2 at 6, `Creature_Base_Raptor` and `Creature_Base_Skitterling` 3 at 9, `Creature_Player` 5 at 9 |
| `MinTimeBetweenDodges` | `GlobalConstants.Control.Dodge` | 0.33 s |
| `PrioritiseSideDodge`, `NoDirectionDodgeBackward` | `GlobalConstants.Control.Dodge` | true, false |
| `DodgeConsumption`, `ExhaustedDodgeFactor` | `GlobalConstants.Combat.Stamina` | 0, 0.01 |

Rogues in the 36731 entities: `Arctic_Human_Rogue_*`, `Arctic_HumanA_Rogue_*`,
`Forest_HumanA_Rogue_*`, `Desert_Cat_Rogue_*`, `Jungle_Lizard_Rogue_*`, `Rawbone_Rogue_*`,
`FTUE_Rawbone_Rogue_*` (31 entities).

### 281 EntityDodged (`FF A0`)

Server to client. Reader `FUN_007F15E0`, handler `FUN_007D3230` (registered by
`FUN_007DA530` from `ClientNet_RegisterRpcHandlers`).

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, as the entity of [77](Client-RPCs#77-entityperformedability) |
| direction | 4 | ranged max 8 |

Client behaviour: the handler finds the entity; if it has a `ClientPlayerAspectsComponent` whose
byte `+0x81` has bit 8 (the locally controlled player) nothing happens. Otherwise it calls the
entity's `CharacterStateComponent` virtual `+0x48` (`FUN_00B4A440`): stores the direction at
`+0x34` (`FUN_00C09300`) and enters movement state 7 Dodge (`FUN_00B4B880(7, 0, 0)`). The client
does not move the entity; the server moves it.

Direction: entering state 7, the animation code (`FUN_0070CBF0`) plays the transition at
`DAT_01449EB4[direction]`, a table built by `FUN_004140B0` from these names:

| Direction | Transition |
|---:|---|
| 0 | To Dodge Forward |
| 1 | To Dodge Right |
| 2 | To Dodge Right |
| 3 | To Dodge Back |
| 4 | To Dodge Back |
| 5 | To Dodge Back |
| 6 | To Dodge Left |
| 7 | To Dodge Left |

The table has 8 entries; 8 (the ranged maximum) is past its end. The labels of 1, 3, 5 and 7 as
diagonals (forward-right, back-right, back-left, forward-left) are an interpretation of the
order. The player's own [280 PlayerDodged](Client-RPCs#280-playerdodged) sends the same value
(`+0x34`).

Example, entity 42 dodges right: bytes `FF A0 00 00 00 2A`, then the bits `0010`.

### In the emulator

How the original server decided a dodge is not known. The emulator's rules:

1. Trigger: a player's attack hits the creature ([RunActionList](Client-RPCs#29-runactionlist) with
   a target entity; the client sends it at the hit). Before damage, `Combat.PlayerAttack` asks the
   AI.
2. The creature dodges when it has `DodgeProbability`, `DodgeDistance` and `DodgeSpeed` > 0, is
   awake, is not using an ability (attack, emote), its previous dodge ended at least
   `MinTimeBetweenDodges` ago, and a roll of 0 to 100 is below `DodgeProbability`.
3. On a dodge the hit does nothing (no damage, no HitOccurred, no knockback). The creature turns to
   the attacker, takes it as target as on a hit, and drops its planned ability.
4. Direction: `PrioritiseSideDodge` true, so left (6) or right (2) at random; otherwise back (4).
   Right is the creature's facing turned 90° clockwise seen from above: facing `(sin yaw, 0, cos
   yaw)`, right `(cos yaw, 0, −sin yaw)`.
5. The server sends 281 to all players and moves the creature `DodgeSpeed` m/s along that
   direction for `DodgeDistance` / `DodgeSpeed` s (a biped rogue: 4 m in 0.57 s), with
   `characterstateid` 7 and `inputmovement*` set to the direction and speed. A step higher than
   `JumpHeight` or a gap ends it early.
6. While a rogue attacks it cannot dodge, so with probability 100 it is hit only during its own
   attacks and in the 0.33 s after a dodge.

## Relationships between creatures

### Data

`EnemyAIComponentData.RelationshipTable` names a table in `AIEntityRelationshipTables`. A table
is an ordered list of rows plus an optional `BaseTable`; the rows of the base table follow the
table's own rows. Each row has:

| Field | Meaning |
|---|---|
| `EntityTypes` | list of entity types such as `EntityType_Beast-Wolf` (type `EntityType_Beast`, subtype `Wolf`) or `EntityType_Bandit` |
| `BlueprintName` | one entity blueprint (`Player` for players) |
| `Condition` | optional; used only by player rows (items worn) |
| `RelationshipDescription` | `OnSight`, `OnCloseRange`, `OnHit`: Ignore, Friendly, Aggressive or Scared |

A creature's own type is `EnemyAIComponentData.EntityTypes` (one per creature in 36731).

Example, `Relationship_Bandit_Fighter` (flattened):

| Row | OnSight | OnCloseRange | OnHit |
|---|---|---|---|
| `EntityType_Bandit-Defender` | Friendly | Friendly | Ignore |
| `EntityType_Bandit` | Ignore | Ignore | Ignore |
| `EntityType_Rare` | Ignore | Ignore | Aggressive |
| `EntityType_Beast-Bear` | Scared | Scared | Aggressive |
| `EntityType_Beast-Skeleton`, `-Wolf`, `-BigCat` | Aggressive | Aggressive | Aggressive |
| `EntityType_Beast` | Ignore | Ignore | Aggressive |

`Relationship_Wolf` has `EntityType_Prey` and `EntityType_Bandit` Aggressive, its own wolves
Friendly, `EntityType_Beast-Yeti` Scared on hit.

`GlobalConstantsCombat.CreatureVersusCreatureDamage` is the damage curve for creature hits on
creatures: -20 → 65, -10 → 80, 0 → 125, 10 → 290, 20 → 1050 (weapon level minus armour level).

### Matching

The first row that matches the other creature wins:

1. A row with entity types matches when the other creature's type equals one of them, or starts
   with it followed by `-` (`EntityType_Beast` matches `EntityType_Beast-Wolf`). The order of the
   rows makes the subtype rows win over the general type rows that follow them.
2. A row with a blueprint name matches that blueprint.
3. A row with neither matches everything.

Player rows and rows with a `Condition` are not used for creatures. When no row matches, the
emulator ignores the other creature (its interpretation; no table in 36731 lacks a catch-all row
for the types it lists).

### In the emulator

- Noticing: after checking players, a creature without a target checks the living creatures
  within its sight distance with the same distance and angle rules (`AggroCloseRange*`,
  `AggroSeen*`) and the matched row's `OnCloseRange` and `OnSight`.
- Hits: a creature hit by a creature takes the matched row's `OnHit` (a player's hit takes the
  player row's `OnHit`).
- Melee damage on a creature: the victim may dodge or block as against a player, then damage is
  `CreatureVersusCreatureDamage` at attacker WeaponLevel + action `WeaponLevelModifier` − victim
  armour; HitOccurred and CombatResult go to all players. At 0 health the server sends
  KillOccurred (attacker, victim); the corpse is removed and respawned like any corpse, and the
  winner plays its `EmoteVictory`.
- Projectiles: a projectile also hits the creature that was its launcher's target, with the
  same 1 × 2 × 1 box as a player (an emulator assumption; creature body sizes are not in GeoData
  or the blueprints and probably come from the client's model files).
- Avoidance ignores the creature's own target, so a creature can come within reach of the
  creature it fights.
- The block decision reads a creature target's current ability tags in place of the player's
  action ([What the player is using](#what-the-player-is-using)).
- Not done: creatures do not hear other creatures' footsteps.

Tested in game: a bandit fighter and a forest wolf notice each other and fight; the wolf killed
the bandit (125 per hit each way; the wolf has 1000 health, the bandit 800). A skitterling hunts
and kills chickens.

Data: rows `relation <Table> <type:EntityType|bp:Blueprint|*> <OnSight> <OnCloseRange> <OnHit>`,
`damagecreature <curve>` and the creature field `relations=<Table>` in `Data/CreatureAi.txt`.

## Projectiles

Ranged abilities (`ActionProjectile`) run an AlwaysAction of category `LaunchProjectileAction`
(for example `Launch_Rock`: `Projectile_NPC_Generic_Rock`, `MaxProjectileSpeed` 20,
`GravityFactor` 1.15, inaccuracy 1 to 10 degrees). The projectile is its own entity with
`clientprojectilecomponent` and `movingtransformcomponent`. The selection table decides when a
creature throws: `Biped_Fighter` uses `HasMeleeAttacks` while `Condition_AiCanPathToTarget`
holds and `HasRangedAttack` (projectiles) only when it does not.

`clientprojectilecomponent` (reader `FUN_00CF1340`, SyncData vtable `0x0135621C`, name lookup
`FUN_00B012E0`, registration `FUN_00AF4BC0`):

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | gravity | ranged max 0x10000 (17 bits), `v * 32 + 0x8000` |
| 1 | owningentityid | full-width u32 (`FUN_00BCCF00`) |
| 2 | launcherentityid | full-width u32 |
| 3 | projectilecomponentdata | index into `ProjectileComponentData`, `16 - lzcnt16(count - 1)` bits (`FUN_00CF1150`) |
| 4 | homingprojectilemaxangle | ranged max 0x6400 (15 bits), `v * 32 + 0x3200` (`FUN_007D6510`) |

Encoding note: the ProjectileComponentData ref is written as table index + 1 in a range of
count + 1 (0 is the null ref; `FUN_00CF0650` force-crashes with "Null GeoRef" on 0).

`movingtransformcomponent` (constructor `FUN_00DDF8C0`, SyncData vtable `0x01374B8C`, reader
`FUN_00DDFC40`, binding lookup `FUN_00C99E90`):

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | position | the transform reader (`FUN_00BF88F0`): X 17, Y 15, Z 17 bits |
| 4 | velocity | `FUN_00C4A1D0`: 3 × ranged 0xFFC0, `v * 32 + 0x7FE0` (as resource pickup velocities) |

Indices 1 to 3 (YawDegrees, PitchDegrees, Scale) belong to the transform base
(`FUN_00C9A270`); the projectile blueprints bind only position and velocity.

### In the emulator

When a creature uses an `ActionProjectile` ability (only when it cannot reach its target, see
above), the server creates the projectile entity at the ability's hit time (charge time plus
`BeginFactor` × active time): position = the creature plus the transform offsets
(`OffsetX` sideways, `OffsetY`, `OffsetZ`), direction = towards the target turned by
`OffsetYaw`/`OffsetPitch` and scattered by `MinInaccuracyAngle` to `MaxInaccuracyAngle`, speed
`MaxProjectileSpeed`. The item name and materials (`Data/Materials.txt`) go into
`inventoryitemcomponent` and `materialcompositioncomponent`; without materials the rock is drawn
purple.

`gravity` is the projectile's vertical acceleration in m/s²: the client copies it straight into
the moving transform's acceleration (`FUN_00CEFAA0` calls `FUN_00DDFBB0` with `(0, gravity, 0)`,
stored at `+0x90`). The server sends −20 × `GravityFactor` (20 m/s² is the player's measured fall
acceleration; that projectiles use the same base is an assumption) and flies its own copy with the
same acceleration in 0.02 s steps. Sending the bare `GravityFactor` (as the emulator did first)
makes the client draw rocks and bombs flying straight or upwards while the server's copy falls, so
hits and the client's impact sounds disagree.

Hits: each step tests the segment travelled during the step against a 1 × 2 × 1 box above every
living player and above the creature that was the launcher's target (a point test lets a 40 m/s
spit skip the box between steps). A solid voxel stops it too. Then the server sends
ProjectileImpacted and EntityRemoved. Damage uses `CreatureVersusPlayerDamage` (or
`CreatureVersusCreatureDamage` for a creature) with the impact PhysicalProperties'
`WeaponLevelModifier` and `CreatureLevelModifier`. The impact entity actions that apply perks
(`Immobilise`, `SpitterlingSpit`) are applied to the struck entity (see [Perks](Perks)). Lifetime from `ProjectileComponentData.Lifetime`. The box and the aim
height (target position + 1 m) are the emulator's assumptions.

Range used by the AI to decide that a projectile reaches: `MaxProjectileSpeed`² / (20 ×
`GravityFactor`), the flat-ground range at 45°, or speed × lifetime without gravity. The ability's
`Reach` is not a range for arrows and bombs (1.2 to 1.5). Examples: rocks 17 m, NPC bombs 4.5 m
(12 m/s, factor 1.6: bombardiers throw from close by), yeti rock 22 m, arrows and spits further
than any sight distance.

### Explosions

`ProjectileComponentData.OnImpactActions.AlwaysActions` may hold a `TriggerAreaOfEffect` action
(`Ai_AOE_360` for wolf, plant and soldier bug queen spits, `YetiRock`, `BombExplode_*`) with
`Range` 1 and an Explosion area (`360Explosion*`, 360° arcs). The client gathers everything in an
area in `FUN_00DDA2C0`; its radius is the `Reach` stat (`FUN_00C73AF0` → `FUN_00CC0810`, stat 0x1F).
The projectile is an item (`Resources[]` entry of the projectile blueprint) with its own
PhysicalProperties, and `Reach` is `ActionTimesCharPlusEquipment`, so the emulator takes:

radius = `Range` × impact PhysicalProperties `Reach` × projectile item PhysicalProperties `Reach`

| Projectile | Impact Reach | Item | Item Reach | Radius |
|---|---:|---|---:|---:|
| NPC bomb 0 to 4 | 0.25 to 0.36 | `Weapon_Archetype_Bomb` | 8 | 2 to 2.9 m |
| Wolf spit (wolves, bear leaders) | 1 | `Weapon_Ai_Explosive_Small` | 2 | 2 m |
| Spitting plant spit | 0.45 | `Weapon_Ai_Explosive_Medium` | 3.5 | 1.6 m |
| Soldier bug queen spit | 0.35 | `Weapon_Ai_Explosive_Large` | 5 | 1.75 m |
| Yeti rock | 2.2 | `Weapon_Ai_YetiRock` | 2 | 4.4 m |

On impact (on a body or a voxel) every living player and creature, except the thrower, whose box
is within the radius of the impact point takes the projectile's damage once (the body struck
directly is not hit twice). Each is logged: `splashes 1704 at 0.07 m`. The client draws the
explosion itself. Not done: craters (`DigNoCollect`) of creatures' projectiles.

Tested in game: bandit rocks, bear leader spits and bombardier bombs hit; a bomb wounds the player
and a bandit standing next to them.

**Whom a creature's explosion hurts.** Players, the creature it aimed at, and creatures the owner is Aggressive to on sight or at close range.
Its own kind standing next to the target is spared. This is the emulator's rule: without it packs of bears wounded each other and then fought.
Tested: three bears spat past each other for 15 s and none was hurt.

## Attack motion and hit area

### Data

Every creature attack is an `EquippedActions` entry with:

- `ChargeGroup` → `ChargeGroups` with a `Charges` record for each stage (`Charge`, `Active`,
  `Recover`) and `OnlyApplyDuringActiveWindow`. A `Charges` record has `Charge` (distance in
  metres; negative is backwards, `Backstep` −1), `AllowMovement`, `AllowRotation`,
  `StopWhenInRange`, `Jump`, `JumpHeightFactor`. The client loader is `FUN_00D73700` (record
  `+0x10` Charge, `+0x14` AllowMovement, `+0x15` AllowRotation, `+0x16` IgnoreIfExhausted,
  `+0x17` StopWhenInRange, `+0x18` Jump, `+0x1C` JumpHeightFactor). Reading `Charge` as metres per
  stage is the emulator's interpretation (values 0.33 to 6; scarab and pikeman stampedes 6 and 2.5).
- `AreaOfEffect.ContextCollectionParams`: `AreaOfEffect` (→ `AreaOfEffects`: `Type` Swipe, Jab,
  Explosion or Crush — names at `0x01406D68`, `ArcDegreesHorizontal`, `ArcDegreesVertical`) and a
  `Transform` (`BasePosition`, `BaseDirection`, offsets).

| Attack | Charge stage | Active stage | Area | Arc | `OffsetZ` |
|---|---|---|---|---:|---:|
| `Ai_Bear_Swipe` | 1.5 m, may turn | 1 m, no turn | `Ai_Wolf_Swipe` | 90° | −1.5 |
| `Ai_Bear_Claw` | none | none | | 160° | −1 |
| `Ai_Wolf_Bite` | none | 1.4 m in the active window | `Ai_Wolf_Bite` | 40° | −0.5 |
| `Sword_Basic_1_Fighter` | 1 m, no turn | may move | `Sword_Basic_1` | 70° | 0 |
| `Kick` | none | 2 m | | 40° | 0 |

### In the client

- `FUN_00C73E60` collects targets for an equipped action: radius from `FUN_00C73AF0`, which is
  the `Reach` stat (index 0x1F) of the action's PhysicalProperties for the performer; then
  `FUN_00DDA2C0` walks entities and voxels in that radius and tests each with the area shape
  (`FUN_00DDC830`).
- The area's centre (`FUN_00D264B0`): the base point (`BasePosition` `LookAtPosition`: the
  look-at component's position at `+0x64`; `EntityPositionBase`: the transform position), plus,
  with `UsePositionOffset`, `−X axis × OffsetX + Y axis × OffsetY + Z axis × OffsetZ` of the
  entity's rotation (`FUN_0062ECE0`, `FUN_0062ED50`, `FUN_0062EC60`). The Z axis is the facing.
- `StopWhenInRange` (`FUN_00C74310`, flag `+0x17` of the current stage's charge): the charge stops
  as soon as the target collection of the action finds something, that is, when the target is in
  the area.

What the original server put in a creature's `LookAtPosition` is not known, so where exactly its
area sat is not known either.

### In the emulator

- Hit reach = action `Reach` × creature `Reach` (the `Reach` stat) − `OffsetZ` (bear swipe
  4.8 + 1.5 = 6.3 m, wolf bite + 0.5 m, swords unchanged). Taking a negative `OffsetZ` as a
  forward shift from the creature is an emulator choice made from play testing (with the area 1.5 m
  behind the creature, bears and wolves missed players their swing visibly reached).
- Distances to a target are measured to the nearest point of its body, a 1 × 2 × 1 box above
  its position (the client tests the area against the entity's shape, `FUN_00DDC830`; the box
  size is the emulator's).
- Attack range = hit reach + the forward charge distances of the charge and active stages that
  allow movement. A melee attack starts when the target is within the attack range.
- During the attack: in a stage that allows rotation the creature turns to the target. A stage
  that allows movement spreads its charge evenly over the stage (over the active window only,
  when `OnlyApplyDuringActiveWindow`); every AI update moves the creature by the part of the
  planned distance that elapsed since the last update, so a 0.03 s window (`Ai_Spider_Bite`,
  1.4 m) is not skipped by the 0.1 s update. With `StopWhenInRange` the move stops at the hit
  reach, and reaching it counts as the area collecting the target (`FUN_00C74310`): the hit
  lands even if rounding leaves the distance a hair over the reach. Ground and step height are
  checked as for walking.
- From the start of the active window (hit time) to its end (`EndFactor`) the target is tested on
  every update: within the hit reach, or reached by the move, and within half the area's
  horizontal arc of the creature's facing. The first success is the hit; at the end of the window
  the attack misses (`misses 1704 with Ai_Spider_Bite: distance … angle …`).
- Kicks (`ActionKick`) and shield breakers (`ActionShieldBreaker`: blademaster, brute and guardian
  super attacks, bear claws, yeti slams, scarab and colossaur stampedes, explosions of bombers) are
  melee hits like `ActionMelee`. Before this they played without damage.

Tested in game with `Forest_Bear_Leader_0`, bandits and `Forest_Skitterling_Fighter_0` (its bite
missed every time while the hit was tested once, before the lunge).

Data: rows `attackmotion <EquippedAction> offz=<OffsetZ> arc=<degrees> activeonly=<0|1>
charge=<metres>:<move>:<rotate>:<stop> active=… recover=…` in `Data/CreatureAi.txt`.

### Homing

`LaunchProjectileAction.HomingMaxAngle` (degrees): 10 for `Launch_ImmobiliseAttack`
(Rawbone summoners), 2 for `Ai_SoldierBug_Queen_Spit` (scarab queen bosses), 1 for
`Launch_Arrow_Peregrine`, 0 for the rest. The server sends it in `clientprojectilecomponent`
binding 4; the client steers the projectile itself in the component update `FUN_00CEFE80`
(component main vtable `0x0135623C`, slot 7):

1. The owner is the entity handle at component `+0x48`. Its `EnemyAIComponent` (`+0x58`, read by
   `FUN_00BD7A10`) gives the target entity id, the `targetentityid` the server syncs.
2. Only X and Z count. `t` = unit vector from the projectile to the target, `v` = unit
   horizontal velocity (velocity at transform `+0x78`), `c = dot(t, v)`.
3. Only when `|c| < 0.95` (`DAT_01348BFC`): `angle = min(acos(c), HomingMaxAngle × π/180)`,
   negated when `dot(t, right) < 0`, where `right` is the X axis of the projectile's rotation
   quaternion (`FUN_0062ECE0`).
4. The velocity turns about the vertical: `x' = x cos a + z sin a`, `z' = z cos a − x sin a`
   (`FUN_00DDFB30`), Y unchanged.

The turn is applied once per client update, not scaled by time. The emulator applies the same
rule to its own flight on every 0.02 s step, with `right` taken from the velocity (the
projectile's rotation is not synced), so hits follow the curve the client draws. The client's
update rate is not known, so the two paths may differ a little. Tested in game: the scarab queen's
spit follows a player who runs sideways.

RPC 286 ProjectileImpacted (handler `FUN_007D25B0`): entity and a position in 1/64 units;
the client calls the projectile's impact (virtual `+0x48`) there.

### Player projectiles

The player items that launch projectiles are the bombs `Weapon_Explorer_Generic_Bomb_0` to `_4`
(EquippedActions `Launch_Bomb_0` to `_4`) and the [bows](#bows). This section describes the bombs. Division of work: the client
chooses the aim and reports the hits, the server creates the projectile and applies the results.

**Throw.** The client sends [77 EntityPerformedAbility](Client-RPCs#77-entityperformedability), 79
SetEntityActionState and [29 RunActionList](Client-RPCs#29-runactionlist) with the
OnActiveWindowEntered list of `Launch_Bomb_N` (1599, 1608, 1617, 1626, 1635). It does not create the
projectile. The server:

1. Checks that the used item may run the launch action, that its `Resource` is in the inventory, and that `origin` is near the
   player (5 m, the emulator's limit).
2. Creates the projectile entity at `origin`, with the item's name and materials. Velocity = `aim`
   turned up by `OffsetPitch` (5°), scattered by an angle between `MinInaccuracyAngle` 1.5° and
   `MaxInaccuracyAngle` 7°, times `MaxProjectileSpeed` 25. Gravity = −20 × `GravityFactor` 2.
   `owningentityid` and `launcherentityid` are the player.
3. Sends EntityAdd to everyone and takes one item from the stack.

The scatter is drawn evenly between the two angles. What makes the original choose an angle is not
known; holding the button longer does not change any field the client sends.

**Hit.** The server does not test this flight for hits; it only removes the projectile after `Lifetime`
(10 s). The thrower's client sends [286 ProjectileImpacted](Client-RPCs#286-projectileimpacted). The
server passes it to the other players, removes the projectile, and remembers the impact for 5 s
(projectile id, thrower, item, position).

**Results.** The client then sends RunActionList with the projectile as the entity:

| List | Sent | Meaning |
|---|---|---|
| impact list, for example 11335 | once | the entity or voxel struck. For bombs it holds only the explosion trigger, so the server does nothing |
| explosion list, for example 1155 | once for each entity in range | entity action `HeavyAttack_BombExplode` |
| the same explosion list | once for each voxel in range | voxel action `DigNoCollect`; `power` falls with the distance (`ApplyFalloff` `OnlyToVoxels`) |

The client collects the targets, so the server does not measure the radius for them. A list is accepted
only for a remembered impact of the same player, and each entity and each voxel counts once per impact.
A voxel must also lie within the explosion radius + 3 m (the emulator's limit).

| Bomb | WeaponLevelModifier | DigLevel | Knockback distance | Radius |
|---|---:|---:|---:|---:|
| 0 | 3.3 | 5 | 1 × 5 = 5 m | 2 m |
| 1 | 3.4 | 15 | 1.2 × 5 = 6 m | 2.24 m |
| 2 | 3.55 | 20 | 1.4 × 5 = 7 m | 2.56 m |
| 3 | 3.8 | 25 | 1.75 × 8 = 14 m | 2.72 m |
| 4 | 4.2 | 30 | 2 × 9 = 18 m | 2.88 m |

- **Damage**: as for a [player attack](Health-and-Death), with the bomb as the weapon (`WeaponLevel`
  5.3) and the impact PhysicalProperties' `WeaponLevelModifier`. The thrower's armour bonuses count too
  (emulator's choice, as creatures' own levels count for their projectiles). Bomb 4 against
  `Forest_Bear_Leader_0`: weapon 9.5, armour 5.1, damage 207. No dodge and no block: the action has
  `HitDodgingEntities` and the projectile the tag `ActionShieldBreaker`. The hit does not fill the
  charge bar and wears nothing.
- **Knockback**: away from the impact point, pitch 15°. Distance and strength = the bomb item's stat
  including its tier changes × the impact's stat; the thrower's own values are left out, as the
  projectile runs the action (the client takes `Reach` the same way). Every bomb is over the strength
  limit of 100 against a resistance of 75 or less, so the full distance applies.
- **Crater**: dig strength = impact `DigLevel` × `power` / 32, `MiningPowerTier` 6. The rest is normal
  digging damage, so weak edges only crack. `DigNoCollect` has `CollectResources` false: removed voxels,
  ore veins and tree blocks drop nothing. A player who may not build in the world makes no crater.
- **Players** are not hurt; PvP is not implemented.

Tested in game: throws of bombs 0, 1 and 4 with stacks going down, the list ids, damage to a creature
and to crystals, knockback of 18 m for bomb 4, damaged and removed voxels, no crater for a visitor. With
two clients the second player sees the throw, the flying bomb and the explosion. Not tested in game:
bombs 2 and 3, ore veins and trees in the blast.

Emulator: `Packets/RunActionListReceived.cs`, `Managers/Entities/Projectiles.cs`,
`Managers/Entities/Combat.cs` (`PlayerProjectileHit`). Data: `Data/ActionListLaunches.txt`
(`make_action_list_launches.py`), the explosion and impact rows of `Data/ActionListAttacks.txt` and
`Data/ActionListVoxelActions.txt`, and `projectile` rows of `Data/CreatureAi.txt` (`diglevel`,
`digtier`, `kbdistance`, `kbstrength`).

#### Bows

20 bows, `Weapon_<biome>_<faction>_Bow_0` to `_4`, share `BowAbilitiesSets` → `BowAbilities` → EquippedAction `Launch_Arrow`
(`HoldChargeWithCancel`: letting go early cancels the shot, holding longer changes nothing in the packet, `power` is always 32).
The flow is the one of the bombs. The differences:

| | Bomb | Bow |
|---|---|---|
| Launch list | 1599 and others | 1584 |
| Item in the hand | the bomb, by its `EquippedAction` | the bow, by its `AbilitiesSets` |
| `Resource`, the item used up | the bomb | `Arrow`, taken from the inventory |
| Projectile | the bomb | `Arrow`, 80 m/s, `GravityFactor` 0.5, inaccuracy 0 to 3° |
| Impact list | 11335 and others, explosion only | 11351 `Projectile_Strong`: `ProjectileAttack` and `Dig` (DigLevel 1, tier 1) |

- The client also sends the launch without any arrow in the inventory. The server has to refuse it.
- **Who may launch**: the fifth column of `Data/ActionListLaunches.txt` lists the items whose `EquippedAction` or abilities hold the action.
- **Damage** (emulator's choice): the bow is the weapon (`WeaponLevelModifier` 2.3 and its tier changes), because the arrow item has no weapon
  level. The bow wears as in a melee hit. `Weapon_Forest_Royalist_Bow_0` against `Forest_Bear_Leader_0`: weapon 2.3, armour 5.1, damage 116.
- **Knockback**: the arrow's stats, 1 × 1 m with strength 1 × 1, as for the bomb item.
- `ProjectileAttack` has `HitDodgingEntities` false, so creatures may dodge or block an arrow (emulator: projectiles without a radius).

Tested in game: hits on a creature, a wall and an indestructible logic target, the stack going down to the last arrow, no shot without arrows,
shooting again after new arrows, wear of the bow. Not tested: a kill, dodging and blocking of arrows, the other bows.

## Summoning

### Data

A summon is an ordinary creature ability whose EquippedAction (`Ai_Spawn_*`) runs, on
`OnActiveWindowEntered`, an AlwaysAction with a `SpawnEntityAction`:

| Field | Example (`Ai_Spawn_Rawbone_Summoner_Def`) |
|---|---|
| `CreaturesToSpawn.CreatureOrCreatureList` | `Type` CreatureList, `CreatureList` `Spawner_Rawbone_Summoner_Def` |
| `SpawnParams` | `MinionSpawner_Defensive` |
| `SpawningType` | Offensive or Defensive |

The abilities carry tags `ActionSpawn` plus `ActionSpawn_Attack` or `ActionSpawn_Defence`. 16 such
actions exist in 36731: BigCat, Raptor, Wolf, Skitterling and Rawbone summoner leaders, Biped
beastmasters 0 to 4, Yeti brute.

`CreatureLists` rows:

| Field | Meaning |
|---|---|
| `Category` | `Random`: one entry is picked by weight. `Group`: used by the emulator as "one draw per creature" |
| `CreatureListEntries[].SpawnFrequency` | weight |
| `CreatureListEntries[].Name` or `.SubList` | a creature blueprint or another list |
| `Filter.ValidDifficulties` | `Values[].Difficulty` (Easy, Medium, Hard) and `Invert` |
| `Filter.ValidWorldTypes` | `Values[].WorldType` (EndGame) and `Invert` |

Summoner lists hold squads: for example `Spawner_Rawbone_Summoner_Def` picks one of several sub
lists per difficulty, and each sub list holds Rawbone fighters, archers and similar.

`SpawnParams` used by summons (`SpawnLocationParams.Type` OffsetFromSpawner):

| Name | `NumberToSpawn` | `Radius` | `Angle` | `HomeRange` | `MaxDistanceFromSpawnPosition` |
|---|---|---|---|---|---|
| `MinionSpawner_Attack`, `MinionSpawner_Defensive` | 1–4 | 5–6 | 45–135 | 20 | 4 |
| `MinionSpawner_1_4` | 1–4 | 8–12 | 120–240 | 20 | 4 |

Selection list `HasSummonAbility`:

| Tags | Condition |
|---|---|
| ActionSpawn_Defence, ActionSpawn | `Condition_SourceLowHealth` (health fraction ≤ 0.25) |
| ActionSpawn, ActionSpawn_Attack | not `Condition_AiCanPathToTarget` |
| ActionSpawn, ActionSpawn_Attack, ActionSpawn_Defence | `Condition_AiIsInSpawnBehaviour` |

The table rule that adds this list is `Condition_AiCanSummon` = `Condition_AiHasEnoughSpawnBudget`
and `Condition_AiTimeSinceLastSummonGreaterThan10`. Only 7 selection tables contain it:
`AllAbilitiesSelector`, `Beast_withMixedRangeAndSummon`, `StaticBeast_withMixedRangeAndSummon`,
`Biped_Beastmaster`, `Rawbone_Summoner`, `Rawbone_Mage`, `Rawbone_Brute_Kras`. BigCat and wolf
leaders have summon abilities but use `Beast_withMeleeAndRanged`, so they never summon. Tested in
game with `Desert_BigCat_Leader_0`.

`EnemyAICapability.SpawnMinionCooldownInSeconds`: 25 to 150 (60 for most creatures).

The data has no budget cost per creature, and the map difficulty (`MapSpec` searchable field 3) is
not decoded.

### In the emulator

1. **Budget.** `Ai_HasEnoughSpawnBudget` is true when `SpawnMinionCooldownInSeconds` has passed
   since the creature's last summon and its live minions are fewer than the largest
   `NumberToSpawn` maximum among its summon abilities. This is the emulator's interpretation.
2. **Spawn behaviour** is never set, so only the low health and cannot-path rules can pick a
   summon.
3. **When.** The summon happens at the ability's hit time (start of the active window), like a
   melee hit.
4. **Difficulty.** Taken from the summoner's name suffix (emulator interpretation): `_0` Easy, `_1`
   Medium, `_2` and above Hard, `_3` and above also world type EndGame. No suffix gives Medium.
5. **Choice.** For a `Random` top list, one entry passing the filters is picked by weight. A sub
   list then gives each creature by its own weighted draw (recursively); a blueprint is used for
   every creature. A `Group` list draws once per creature.
6. **Count.** Random in `NumberToSpawn`, limited to the room left under the budget.
7. **Place.** At `Radius` from the summoner, turned from its facing by `Angle` to a random side,
   put on the ground below. Fails silently where there is no ground.
8. **Minion.** Added with [EntityAdd](Client-RPCs) like any creature. Its spawn point is where it
   appears, with the spawn params' `HomeRange` and `MaxDistanceFromSpawnPosition`. It takes the
   summoner's target at once and does not respawn after death.

Tested in game with `Rawbone_Summoner_0`.

Data: rows in `Data/CreatureAi.txt`:

- `creaturelist <Name> <Category> <weight>:<list|bp>:<name>:<[!]difficulties|*>:<[!]worlds|*> ...`
- `minionspawn <Name> count=<min>:<max> radius=<min>:<max> angle=<min>:<max> home=<HomeRange> roam=<MaxDistanceFromSpawnPosition>`
- `summon <EquippedAction> list=<CreatureList> params=<SpawnParams> type=<SpawningType>`
- creature field `summoncooldown=<SpawnMinionCooldownInSeconds>`
- conditions `spawnbudget`, `sincesummon <seconds>`, `healthbelow <fraction>`
