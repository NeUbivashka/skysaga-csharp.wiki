# Water

Alpha 10 (client 36731). How water, the sea and drowning work. Water in 36731 is not drawn as Minecraft-like blocks.

## Status in the emulator

| Part | State |
|---|---|
| Water blocks in a map | Work. Checked in game: swimming and drowning in voxel type 50, and the client draws the surface. |
| Sea level from a map entity | Works. Checked in game: the water beyond the map edge is drawn, at level 5. |
| Drowning | Works in a pond. Times from GeoData, counted on the server (emulator choice). |
| Kill message | `KillOccurred` kind 3 is sent, the result in the client is not confirmed. `lastkilledbydamagereason` is not sent. |
| Flow, freezing | Not done. |

## Two separate things

**Voxel type 50, `Water`.** GeoData `Voxels` index 133, `SharedVoxelData` `Water`: `IsFluid`, `AllowsFluidThrough`, `IsPlaceable`, `IsTerrain`, `CanStandOn` and `IsCameraPassable` true; `IsSolid`, `IsDiggable` and `IsRendered` false; opacity 0. These values are the same in builds 20015, 27094, 30968 and 36731.

**The sea.** Entity type `SeaLevel` with `sealevelcomponent`. It is only the look and the sound of water beyond the map edge.

A map needs both. Inside the map water is voxels of type 50: the player swims in them. Beyond the edge the player falls through the drawn sea.

The client reads the sea level in two places only: `FUN_00747890`, which builds the water, and `FUN_0074C660`, the ocean audio. No physics reads it. Outside the map the chunk lookup `FUN_00829250` returns null, so there is no voxel to swim in, and a server cannot send one. Swimming beyond the edge is not possible with an unmodified client.

## SeaLevelComponent

Sync data vtable `0x01345010`, reader `FUN_00C20DF0`, binding names `FUN_00E0C890`. Registered by `FUN_00E07FF0`.

| Binding | Parameter | Sync index | Encoding |
|---:|---|---:|---|
| 0 | sealevel | 2 | 32 bits, big-endian (`FUN_00BCCF00`) |
| 1 | seafloorlevel | 1 | 32 bits, big-endian |
| 2 | showsea | 3 | 1 bit, default true |

`FUN_00747890` reads these values when it builds the water: `sealevel + 0.3` and `seafloorlevel + 1`. Which of them is the surface follows from the name, it was not traced further.

## Heights in GeoData

Sea level comes from the biome, and a terrain base can override it (`OverrideBiomeSeaLevel`).

| Biome | SeaLevel | WaterFreezeProportion |
|---|---:|---:|
| Desert | 0 | 0 |
| Forest, Jungle, Mountain | 5 | 0 |
| NPCfriend | 10 | 1 |

| Terrain base | Type | BaseHeight | BedrockHeight | Sea level override |
|---|---|---:|---:|---:|
| StandardIsland | Surface | 40 | 3 | none |
| Demo_Island | Surface | 40 | 3 | 10 |
| Island_FTUE | Surface | 40 | 3 | 5 |
| Island_NoSea | Surface | 40 | 3 | 0 |
| Island_Subterranean | Subterranean | 40 | 3 | 5 |
| StandardPeak | Peak | 0 | 10 | 0 |

`GlobalConstantsWorlds.RenderingSettings.WaterSettings` picks the look by world filter: `WaterData_Arctic`, `WaterData_Default`, `WaterData_Forest`.

## Drowning

`GlobalConstants.Environment.Drowning`:

| Field | Value |
|---|---:|
| MaxOxygenDepletionTime | 30 s |
| MaxOxygenRecoveryTime | 3 s |
| MaxHealthDepletionTime | 15 s |
| TimeBetweenHPReduction | 1.5 s |

`OxygenSupplyMultiplier` is 0 in all 228 `PhysicalProperties` and no perk changes it, so equipment has no effect in 36731.

### BreatheComponent

Reader `FUN_00CEDCB0`, bindings vtable `0x01355698`, component vtable `0x013556B8`, binding names `FUN_00D0C130`.

| Field | Encoding |
|---|---|
| oxygen level | ranged max 64 storing value + 32 (`FUN_007D6490`), so -32 to 32; 32 is 1.0 (scale 0.03125) |
| has second value | 1 bit |
| second value | same encoding, only with the bit set |

The update `FUN_00CED770` checks a voxel at the character (`FUN_00B4F2B0`) while the character state is 6 and fires entity event 0x3F when the result changes. The client also has its own interpolation of this value (`FUN_00CEE850`); who originally counted oxygen was not established.

### In the emulator

Each health loss also sends [HitOccurred](Health-and-Death#hitoccurred-37) and [CombatResult](Health-and-Death#combatresult-48) with the player as both source and target, so the damage number shows. Checked in game.

Emulator choices: the server counts oxygen, and the head is 1.6 voxels above the body position. The head is under water when its voxel is type 50. Outside the map it is under water below the sea level; inside, a dry tunnel below the sea level is safe.

- Under water oxygen falls over 30 s, otherwise it refills over 3 s.
- At zero oxygen the player loses `MaxHP * 1.5 / 15` every 1.5 s.
- On death the server sends [KillOccurred](Health-and-Death#killoccurred-36) with kind 3 and the player as source and target (emulator choice).

Kind is the damage reason enum (name table at `0x01404D50`): Unspecified 0, Attack 1, Fell 2, Drowned 3, TemperatureCold 4, TemperatureHot 5, Debug 6, Item 7, SelfDestruct 8.

## In a map

Water blocks are voxels with `"block": 50`. The sea is an entity, see [Test Maps](Test-Maps#map-file):

```json
{ "name": "SeaLevel", "x": 0, "y": 0, "z": 0, "seaLevel": 5, "seaFloorLevel": 0 }
```

**When the sea is sent.** Sent with the initial entities, the client did not show the sea at level 5 or 30. Sent as EntityAdd after EnteredGameplay, it does. Why was not traced; the emulator sends it after EnteredGameplay (`WorldManager.SendSea`), which is an emulator choice.

The test zoo (`Data/TestZoo.json`) has grass at y 6, dirt from y 0 to 5 and sea level 5, the Forest value. From z 104 to the map end there is only dirt up to y 2 with water voxels from y 3 to 5, and stone steps at x 28 to 32.
