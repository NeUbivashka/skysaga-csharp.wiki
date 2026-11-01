# Temperature

The client has a full body temperature model: a core temperature on the Player, heat sources
such as camp fires, cold and heat protection on materials, and two server-to-client RPCs. In
36731 the whole system is switched off by data: every game mode has
`GameplaySettings.UpdateCharacterTemperature` false, and the client then forces the core
temperature to 0 every tick. A server only needs this page to turn the system on.

## Components

### clienttemperaturecomponent

On `Player`, `TestPlayer` and `ArtTestPlayer` (entities 1266, 1586 and 194 in `Entities.json`).

| Parameter | Sync index | Default | Field | Encoding |
|---|---:|---|---|---|
| `temperaturestate` | 158 | none | `+0x2C` | enum `TemperatureState`, 4 values (`FUN_00A93990`) |
| `mintemperature` | 117 | 0 | `+0x2D` | signed byte (`FUN_0098A740`) |
| `maxtemperature` | 115 | 26 | `+0x2E` | signed byte (`FUN_0098A740`) |

The component name hash is `TemperatureComponent` (`FUN_00807250`). The client class
`ClientTemperatureComponent` is registered under that hash as well (`FUN_00B0A190`), so
`GetComponent(TemperatureComponent)` returns it.

| | Base `TemperatureComponent` | `ClientTemperatureComponent` |
|---|---|---|
| Factory | `FUN_00E0D9E0` | `FUN_00B06F10` |
| Constructor | `FUN_00C7B530` | `FUN_00B32D50` |
| Vtable | `0x01349A90` | `0x0133370C` |
| Object size | 0x44 | 0x44 |
| Sync data vtable | `0x01349A70` at `+0x28` | same |

The parameter names map to indices 0 to 2 in `FUN_00B14210`. The sync readers are in
`FUN_00B12D50`.

**Core temperature.** `+0x40`, a float in [−1, 1]. 0 is neutral, positive is hot, negative is
cold. `FUN_00C7B850` reads it.

**State enum.** `TemperatureState` has 4 values. The names are not in the client: the reflection
entry (`FUN_00B072A0`) only stores the count. The update below shows what each value does.

### clienttemperaturesourcecomponent

Bindings `temperatureenabled`, `range`, `ishot`. Every source in the data is hot, with range 4:

- `Camp_Fire` and `Camp_Fire_With_Smoke`
- `Fire_Pit_A` and `Fire_Pit_B`
- `Light_BoneLamp_A`
- `Light_BrazierPost_A` and `Light_BrazierPost_B`
- `Light_Brazier_A`, `Light_Brazier_WallPost_A` and `Light_Brazier_Wall_A`
- `Wood_Stove_A`

How sources feed the core temperature has not been traced.

## Client update

`FUN_00C7B860` runs from vtable slot `+0x1C` (`FUN_00C7B640`). The client override
`FUN_00B32D90` calls it, then passes the result to the screen.

### Gate

`FUN_00C7BBD0` decides whether the model runs. It returns false when either of these holds:

- the entity at `+0x38` has flag `0x20` at `+0x80`;
- the object at `+0x30` has flag 2 at `+0xB1`.

Otherwise it returns the current game mode's `UpdateCharacterTemperature`. The game mode object
(virtual `+0x48` of the service from `FUN_006FC2A0`) holds `GameplaySettings` at `+0x1C`, so the
flag at settings `+0x50` is read at `+0x6C`. The same offset shows in the death screen
(`FUN_008FBB10`), which reads `AutoRespawn` (settings `+0x12`) at `+0x2E`. The settings loader
is `FUN_00D8A1E0`.

When the gate is false, the update sets the core temperature to 0. All 16 game modes in 36731
have `UpdateCharacterTemperature` false.

### Step per state

`dt` is the frame time at `+0xA44` of the world clock object.

| State | Step |
|---:|---|
| 0 | towards 0 at 1/10 per second: `min(abs(core), dt / 10)`, sign opposite to the core |
| 1 | towards 0 at 1/240 per second |
| 2 | follows the environment, see below |
| 3 | `dt × −1/90`: freezes to −1 in 90 seconds |

The new core is `core + step`, clamped to [−1, 1] (`DAT_0124B154` −1, `DAT_0124B0C0` 1).

### State 2: environment

`FUN_00C7BA50` reads the ambient temperature. It looks up a record in the table at
`[0x01487BCC]` by the key from `FUN_00BE0890`, then takes entry `FUN_00BE0950()` (12 bytes
each):

- **Day** is when `FUN_00BE0490()` (time of day) is between 0.25 and 0.75. The value is at entry
  `+0x164`.
- **Night** is any other time. The value is at entry `+0x160`.

Which GeoData table this is has not been confirmed. `Biomes[].TemperatureValues` holds
`MinTemperature` and `MaxTemperature` per difficulty:

| Difficulty | Min | Max |
|---|---:|---:|
| Easy | 10 | 20 |
| Medium | 20 | 35 |
| Hard | 30 | 40 |

`FUN_00C7BC40(ambient)` turns the ambient value into a rate:

- **Comfortable.** When `mintemperature ≤ ambient ≤ maxtemperature`, the rate is 0.
- **Too hot.** When ambient > `maxtemperature`, `p = clamp((ambient − max − 1) / 9, 0, 1)`.
  The step is `dt / (((1 − p) × 240 + p × 90) × heatProtection)`, positive.
- **Too cold.** When ambient < `mintemperature`, `p` is the same with `min − ambient`. The step
  is `dt / (((1 − p) × 240 + p × 90) × coldProtection)`, negative.

The protection values come from the stat system (`FUN_00B492F0`, virtual `+4`): stat `0x20`
for heat and `0x21` for cold. The source data is the GeoData `Temperature` table:
`HeatProtection` and `ColdProtection` per material and default (Material_Default 100 / 100,
Material_Fabric_Rare_Yellow 120 / 160, Material_Metal_SuperRare_Purple 50 / 50, and so on).

**Recovery floor.** When the step points back towards 0 (the opposite sign to the core) but is
smaller than `dt × 0.1`, the update uses `dt × 0.1` with the step's sign instead.

### Events

Vtable `+0x24` (`FUN_00C7B650`) resets the core to 0 on component messages `0x23`, `0x25` and
`0x67`. Their names have not been traced.

### Screen effect

After the update, `FUN_00B32D90` writes `(core + 1) × 0.5` to two floats, `+0xBC` and `+0xC0`,
of the object at `[DAT_01449A88] + 0x5140`. It skips this while that object's `+0xA0` is set.
The result is 0 at full cold, 0.5 neutral and 1 at full heat. What draws these values has not
been traced.

### Food

The eat actions in `AlwaysActions[].EatAction` have `TemperatureBoost` −5 (6 actions). The
`FoodTemperatureBoostMultiplier` stat is 1.0 on all 228 PhysicalProperties. The code that
applies the boost has not been traced.

## TemperaturePing (88)

Server to client, wire id `DE`. Reader `FUN_00800ED0` (vtable `0x012C08C4`, registered by
`FUN_007DDD30`), handler `FUN_007D1DD0`.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32 |
| temperature | 7 | ranged max 0x40, value − 32, clamped to [−32, 32] (`FUN_007D6490`) |

The handler runs only when net `+0x1C` bits 5 and 6 are set. It finds the entity, takes its
TemperatureComponent and sets the core (`FUN_00C7B830`) to `temperature × 1/32`
(`DAT_012C1214`, 0.03125). The result is in [−1, 1].

Example: entity 0x1234, temperature −8 (core −0.25): `DE 00 00 12 34` then the 7 bits of 24.

## CoreTemperatureAdjustment (89)

Server to client, wire id `DF`. Reader `FUN_007EED00` (vtable `0x012C08DC`, registered by
`FUN_007D9C70`), handler `FUN_007D1E50`.

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32 |
| adjustment | 8 | value − 100, clamped to [−100, 100] (`FUN_007D6D00`) |

Same gate and lookup as 88. The handler calls the component's virtual `+0x44`, `FUN_00C7B6F0`,
with the adjustment and the entity id.

`FUN_00C7B6F0` works like this:

1. It finds the `CoreTemperatureFactor` record in the global table at `[0x01487BCC]`.
2. It evaluates that record's object at `+0x28` (virtual 0) with the adjustment, which gives a
   delta.
3. The delta only moves the core towards 0, never past it:
   - a negative delta lowers a positive core, but not below 0;
   - a positive delta raises a negative core, but not above 0;
   - any other combination leaves the core unchanged.
4. If the core changed, it calls virtual `+0x48`. That slot is an empty `ret 4` in both vtables.

## Emulator

- The server has `TemperaturePing` (signed temperature −32 to 32, biased by 32 on the wire) and
  `CoreTemperatureAdjustment` (−100 to 100, biased by 100). It sends neither.
- It does not sync the three `clienttemperaturecomponent` parameters.
- With `UpdateCharacterTemperature` false in every game mode, sending either RPC has no visible
  effect in 36731: the next update resets the core to 0.
