# Terrain Generation

Alpha 10 (client 36731). How the island of an adventure card is built: the generator tables in GeoData, and what the
emulator makes of them.

## Status in the emulator

A card with the root feature `Adventure_Terrain` (38 of the 45 cards) opens a procedural island, made from the card's seed when
the first player enters. Checked in game with two players in Forest, Desert, Mountain and Jungle: arrival, travelling as a group,
digging, ore, creatures, falling, swimming and walking ashore.

The client has the parsers of these tables, but no generator was found in it: the server built the island and sent finished
chunks. The tables are original; **how they are combined is reconstructed**, and an island of the real game with the same seed
looked different.

Not done: features (ruins, camps, caves, dungeons, bridges), `Vegetation`, `Terrain` and `TerrainRock` spawn points,
`Island3DNoise` (overhangs), the `Subterranean` terrain. Not tested in game: `Jungle_Island_NoSea` and the smaller map sizes.

## Tables

`Tools/maps/make_terrain.py` copies them from GeoData to `Data/Terrain.json`.

| Table | Rows | What it gives |
|---|---:|---|
| `TerrainGenerators` | 10 | Names the rows of the other tables: terrain base, strata, top layer, a weighted list of topographies and how many to select |
| `TerrainBases` | 6 | Base height, bedrock height with noise, sea level override. See [Water](Water#heights-in-geodata) |
| `IslandGenerators` | 2 | Noise of the island's outline (`IslandShapeNoise`) and of its elevation (0.5 to 1.5) |
| `Topographies` | 22 | Height map (noise and its range), softness of the border to another topography, spawn points |
| `StrataGenerators` | 1 | `Rock_1` to `Rock_3` as proportions of the column, moved by noise, with underground spawn points |
| `TopLayerGenerators` | 10 | Surface layers with height limits and depths |
| `NoiseModules` | 35 | 22 noises (all `Perlin`, with frequency and octaves) and 13 that remap one of them to a range |

`Biomes.TerrainGenerators` lists the generators of a biome. The first one is for every difficulty and time of day. `Subterranean`
is the second one, only for Hard by day. The card's slot 12 can name a generator itself: only `AQ_Jungle_Mastery_09` does
(`Jungle_Island_NoSea`).

| Generator | Topographies (weight) |
|---|---|
| Forest | Woodland_Hills (10), Plains_Woodland (10), MountainousPeaks (3) |
| Desert | Dunes (1), Dunes (1), Mesas (1) |
| Jungle | Plains_Jungle (1), Plains_Jungle (1), Mesas_Jungle (1) |
| Arctic (biome Mountain) | MountainRanges (1), Plains_Woodland (1) |

| Topography | Height above base | Noise frequency |
|---|---|---:|
| Plains, Plains_Woodland, Plains_Jungle | 5 to 10 | 0.01 |
| Woodland_Hills, Hills | 5 to 30 | 0.01 |
| Dunes | 0 to 15 | 0.02 |
| Mesas, Mesas_Jungle | 30 to 40 | 0.005 |
| MountainousPeaks | 20 to 80 | 0.02 |
| MountainRanges | 20 to 75, Voronoi brush and blur | 0.02 |

## How the emulator builds an island

`Managers/World/TerrainGenerator.cs`. The same card and seed give the same island.

1. **Size**: the card's `MapSizes` slot. All 38 cards have 12 x 4 x 12 chunks.
2. **Topographies**: two drawn by weight, the second from what is left. `TopographySelectionNoise` splits the map between them at
   its median, so both are always there. `BlendFalloffNoise` is the width of the border: wide for hills, almost a wall for mesas.
3. **Height**: base height + the topography's noise in its range. With the Voronoi brush every cell of 14 blocks takes the noise at
   its centre; `ApplyBlur` smooths twice.
4. **Outline**: a rounded square whose edge is moved by `IslandShapeNoise`. From the water inwards: 7 blocks of beach, then a slope
   of 14 blocks times the elevation noise.
5. **Column**: strata by proportion of the height, then the first matching top layers from the surface down, then bedrock.
   Up to 2 blocks above sea level the surface is `CoastFloor` instead of a top layer.
6. **Sea**: [water blocks](Water#in-a-map) up to the sea level over a sea bed that falls from the beach to height 1. The
   `SeaLevel` entity continues it past the map edge. Without a sea the beach ends in the sky.
7. **Blocks**: every layer is a [generic voxel](Test-Maps#generic-voxels) of the card's palette.

Then the spawn points:

| What | Rule | Source |
|---|---|---|
| Airship | The flattest 11 x 11 place, preferring the coast; it is levelled | emulator choice |
| Trees | `TreeSpread` and `TreeClumped` of the topography, with its separation and selection noise. At least 5 apart, at most 220, none within 14 of the airship | data, limits are emulator choice |
| Tree types | Per biome, as before | emulator choice |
| Creatures | 14 packs of 3 on even ground, 40 from the airship and 34 from each other. The names come from the [region map](Test-Maps#region-maps) | emulator choice |
| [Chests](Loot-Chests) | One big chest, major chests beside creature packs and minor chests on even ground, 24 from each other | limits from the data, places are emulator choice |
| [Metal ore](Ore-Veins) | Up to 60 veins of up to 3 blocks: 40 on cliff faces, the rest inside the rock | emulator choice; the data has underground spawn points only |
| Metal of a vein | `Metal_1`, `Metal_2`, `Metal_3` of the palette with frequencies 10 : 5 : 1 | `BiomeRandomMaterialFrequencies` |

Emulator choice in the noise: gradient Perlin noise, each octave with half the amplitude and double the frequency, times 1.6 and cut
to -1..1, because the sum rarely reaches the ends of the range.

A 12 x 4 x 12 island has about 5.5 million blocks and takes 2 to 3 seconds to build with a debug build. The client loads it in
20 to 50 seconds.

## Spawn budgets in the data

`MapGeneratorGlobalConstants` has numbers that are not used yet:

- Creature packs: terrain budget 44, 11 per voxel area squared, times 0.9, 1.0 or 1.1 by difficulty and 1.05 at night. What a
  creature costs from the budget was not traced.
- Rock proportions by difficulty: Easy 0.6 / 0.3 / 0.1, Medium 0.5 / 0.35 / 0.15, Hard 0.4 / 0.35 / 0.25.
