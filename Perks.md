# Perks

Perks are timed or conditional effects on an entity: immobilise, slow, bleed, the stun of a power
attack, food buffs. The server owns the list of active perks and sends it in the entity's
`clientperkcomponent`; the client applies the stat changes itself.

## Data (GeoData 36731)

| Table | Rows | Fields |
|---|---:|---|
| `Perks` | 180 | `Effects[].Effect`, `Stackable`, `SaveOnInstanceDisconnect`, `Tags` |
| `PerkEffects` | 379 | `EffectType` StatChange (377), PeriodicAction (1), ActionsOnEvent (1); `Condition`; `Category`; `Type` |
| `EntityActions` with `Category` ApplyPerkAction | 4 | `ApplyPerkAction.PerkEntries[].Value`: `Perk`, `Duration.DurationInSeconds`, `Duration.Condition` |

A StatChange effect has `Stat`, `Operation` (Add, Multiply, Override), `Value` and
`ApplyToCharacterFinalStat`. A PeriodicAction effect names an EquippedAction and
`IntervalSeconds`; the EquippedAction's `OnActiveWindowEntered` entity actions are what happens.

The four ApplyPerkActions:

| Entity action | Perks | Duration |
|---|---|---|
| `Immobilise` | `Perk_Action_Immobilise`, `Perk_Action_Immobilise_Bleed` | 0 s, until `Condition_OnEntityHitOrDeath` |
| `SpitterlingSpit` | `Perk_Action_Slow` | 10 s |
| `StampedeImpact` | `Perk_StampedeImpact` | 20 s |
| `SuperAttack_Stun` | `Perk_Vulnerable_Shield` | 1 s |

`Perk_Action_Immobilise` multiplies RunSpeed, SprintSpeed, SwimSpeed, WalkSpeed, RotationSpeed,
JumpHeight, DodgeDistance, DodgeSpeed and the four UseTime stats by 0.
`Perk_Action_Immobilise_Bleed` has one PeriodicAction: every 1 s the EquippedAction
`PerkEffect_Immobilise_Bleed` runs the entity action `Immobilise_Bleed`, an AlterHPAction of
30 HP, Negative.

`Condition_OnEntityHitOrDeath` is a ConditionOrList of `Condition_OnEntityDeath` (test
EventType, `EventTypeEnum` Death, SourceEntity) and `Condition_OnEntityHit` (EventType, Hit,
`NumOfHits` 2, SourceEntity).

Perks reach a target through the `OnImpactActions.EntityActions` of a projectile
(`ProjectileComponentData`). `Projectile_Immobilise` (Rawbone summoner level 4, action
`Launch_ImmobiliseAttack`) runs `ProjectileAttack` then `Immobilise`; the spitterling spit runs
`SpitterlingSpit` before `ProjectileAttack` in one of its two projectiles and after it in the other.

## clientperkcomponent

Binding lookup `FUN_00AEAAC0`, reader `FUN_00C86340` (switch on the binding index, flags at
component `-0xB0`).

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | additionalperklist | `List<PerkData, 10>`, reader `FUN_00C865E0` (below) |
| 1 | inherentperklist | `List<CRCValue, 10>` (`FUN_007E64C0`): count ranged max 10 with escape, per entry a presence bit and a u32 CRC |
| 2 | initialisedvariableperks | 1 bit |
| 3 | numberofnearbyplayers | full-width u32 (`FUN_00BCCF00`) |

740 entity types in `Entities.json` have the component, the player and creatures among them.

### additionalperklist

Count (`FUN_007D71D0`): ranged max 10 (4 bits); when it is 10, one bit, and when that bit is set a
full-width u32 with the real count. Then each `PerkData` (`FUN_00C86750`):

| Field | Encoding |
|---|---|
| PerkCRC | presence bit; u32 CRC of the perk name (`FUN_007EA4B0`) |
| PerkSource | ranged max 5 (3 bits) |
| ExpiryTime | 64 bits, `TimestampSavable` (`FUN_00C71680`): a server RakNet time in milliseconds, converted to the client's clock like realworldstarttime; 0 stays 0 |
| ExpiryCondition | presence bit; u32 CRC of the condition name; then 1 bit Invert (`FUN_00C634B0`) |

The type names come from the RTTI: `List<PerkData,10,0,1>`, `Enum PerkSource`,
`TimestampSavable`, `ConditionReference`. The client only copies PerkSource; the names of its
values are not in the client.

## In the emulator

- `Data/Perks.txt` (written by `Tools/maps/make_perks.py`): rows `perk`, `perkeffect` (statchange,
  periodic with the HP of the AlterHPAction, others by type), `applyperk <EntityAction>
  <perk>:<seconds>:<[!]condition|->...` and `perkcondition` (event or or-list).
- `ClientPerkComponent` writes only additionalperklist. An empty list that was never sent is
  not written, so entities without perks sync as before.
- Applying an ApplyPerkAction adds one entry per perk: PerkCRC, PerkSource 0, ExpiryTime = now +
  duration (0 without a duration), ExpiryCondition = the condition's CRC and Invert. A perk that is
  not `Stackable` replaces its earlier entry. PerkSource 0 is a guess.
- A projectile that strikes an entity runs its impact entity actions in order; every
  ApplyPerkAction among them is applied to the struck entity.
- A perk ends when its duration is over, when the entity dies, or when its condition holds. Hit
  events count the hits the entity takes from creatures and players. The hit of an attack that runs
  before the ApplyPerkAction in the same impact counts as the first one, so `NumOfHits` 2 frees an
  immobilised player at the first hit after the projectile's. That reading of `NumOfHits` is the
  emulator's.
- PeriodicAction effects fire every `IntervalSeconds` from the moment the perk is applied. An
  AlterHPAction changes the health directly (no HitOccurred) and does not count as a hit.
- StatChange effects are not applied by the server. The client applies them to its own player,
  which is enough for movement; perks on creatures do not change their AI movement yet.
- Chat command `!perk <entity action>` applies an ApplyPerkAction to the player, `!perk clear`
  removes all perks.

Tested in game with `!perk Immobilise`: the player cannot move, jump or turn and loses 30 HP a
second until hit or dead.
