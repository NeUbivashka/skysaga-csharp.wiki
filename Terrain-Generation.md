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

Not done: the real shapes of features (their geometry is not in the data), `Terrain` spawn points, `Island3DNoise` (overhangs),
the `Subterranean` terrain. Not tested in game: the smaller map sizes.

Two mastery finals have another root feature, see [Mastery finals](#mastery-finals).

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
| Plants | `Vegetation` of the topography, with its separation and selection noise, at most 320. See [Plants and rocks](#plants-and-rocks) | placement from the data, limit and species weights are emulator choice |
| Rocks | `TerrainRock`, at most 60. Only the Desert and MountainRanges topographies have it | placement from the data, limit is emulator choice |
| Caves | Up to 4, see [Caves](#caves) | rooms and creatures from the data, shape is emulator choice |
| Creatures | 14 packs of 3 on even ground, 40 from the airship and 34 from each other. The names come from the [region map](Test-Maps#region-maps) | emulator choice |
| [Chests](Loot-Chests) | One big chest, major chests beside creature packs and minor chests on even ground, 24 from each other | limits from the data, places are emulator choice |
| [Metal ore](Ore-Veins) | Up to 60 veins of up to 3 blocks: 40 on cliff faces, the rest inside the rock | emulator choice; the data has underground spawn points only |
| Metal of a vein | `Metal_1`, `Metal_2`, `Metal_3` of the palette with frequencies 10 : 5 : 1 | `BiomeRandomMaterialFrequencies` |

Emulator choice in the noise: gradient Perlin noise, each octave with half the amplitude and double the frequency, times 1.6 and cut
to -1..1, because the sum rarely reaches the ends of the range.

A 12 x 4 x 12 island has about 5.5 million blocks and takes 2 to 3 seconds to build with a debug build. The client loads it in
20 to 50 seconds.

## Plants and rocks

`Managers/World/TerrainPlants.cs`. The placers name only the kind of spawn point; which entity grows there is not in the data. The
species below are the entities of each biome, with weights chosen by us. Every plant and rock has health and can be cut with any
weapon or tool; the drop is its loot table.

| Biome | Plants (weight) | Rocks |
|---|---|---|
| Forest | Grass_Clump_Green_A (30), Shrub_Fern_A (14), Shrub_A, Shrub_B, Shrub_CottonPlant_A (10 each), Bush (6), Mushroom_Field_A, Mushroom_Field_B (5 each), Crop_Wheat_A (4), Crop_Fruit_Apple_A, Crop_Pumpkin_A (3 each) | none in the data |
| Desert | Bush_Desert_B (14), Crop_Cactus_A (12), Crop_Dates_A (6) | Rock_A, Rock_B |
| Jungle | Shrub_Broadleaf_Plant_A, Shrub_Fern_Large_A (16 each), Shrub_Bulbous_Flower_A, Shrub_Large_Flower_A, Shrub_Large_Flower_B (10 each), Shrub_Small_Tree_A (8), Crop_Fruit_Jungle_A (6) | none in the data |
| Mountain | Grass_Clump_Dead_A, Grass_Clump_Dead_B, Grass_Clump_Wild_A, Grass_Clump_Wild_B (10 each) | Rock_Pile_A |

| Entity | Drops |
|---|---|
| Shrub_CottonPlant_A | Cotton |
| Mushroom_Field_A, Mushroom_Field_B | Mushrooms |
| Crop_Wheat_A | Thatch |
| Crop_Cactus_A, Bush_Desert_B | Cactus |
| Shrub_Small_Tree_A | Wood |
| Rock_A, Rock_B, Rock_Pile_A | Stone |
| Grass clumps, other shrubs, Bush | Nothing |

A place needs a surface above the beach, at most one block of unevenness around it, and no landmark, cave mouth, tree, chest or
creature within two blocks. The client needs these entities as devices: `Tools/maps/make_devices.py` writes their cells to
`Data/Devices.txt` and their loot to `Data/DeviceLoot.txt`.

## Caves

`Managers/World/TerrainCaves.cs`. The data has no cave shapes, so the shape is a reconstruction; what is inside follows the data.

1. **Mouth**: even ground above the beach (at most 3 blocks of difference within 3), 30 from the airship, 60 from another cave.
2. **Tunnel**: 5 wide and 5 high, straight in a random direction, going down 0.4 of a block per block, never below height 7. Every
   step is one block, so a player can walk in and out. It is dropped if it would come out of a hillside, cross another cave or a
   landmark.
3. **Rooms**: radius about 8, 7 high, with at least 4 blocks of rock above. Their number is `Dungeons.NumberOfLandmarkRooms`
   (Easy 1, Medium 2, Hard 3), the distance between them at least `PreferredDistanceBetweenRooms` (5). A tunnel is level for 9
   blocks before and after the middle of a room.
4. **Inside a room**: three `Cave_Crystal_Clump_A_Lit` for light, one `Cave_Crystal_Clump_A`, three cave mushrooms, up to two metal
   veins in the wall, three creatures. The last room also has a major chest; the island then has one major chest less outside.
5. **Creatures** of one cave belong to one set, drawn from `Biomes.CreatureSets.ValidCreatureSetsForType.Cave` by the card's
   difficulty (`Data/Terrain.json`, `CaveCreatures`):

| Biome | Cave creature sets |
|---|---|
| Forest | Bears, Skitterlings, Wolves |
| Desert | BigCats, Scarabs |
| Jungle | BigCats, Raptors |
| Mountain | Arctic Bears, BigCats, Wolves; Yeti on Medium and Hard |

An island gets fewer than four caves when the ground is too low. The game log lists the mouths and rooms of every new island.

Checked in game: caves on Forest, Desert, Jungle and Mountain cards, walking out of a one-room cave, the steps of the four
three-room caves of `AQ_Forest_Mastery_09` and the four two-room caves of `AQ_Desert_Mastery_05` (read from the server's blocks),
cutting cotton (Cotton drops) and a rock pile (Stone drops). Not checked: the drops of the other plants, metal veins in cave walls.

## Mastery finals

| Adventure | Root feature | Map |
|---|---|---|
| `AQ_Jungle_Mastery_10` "The Flying Fortress" | `FeatureGroup_Overground_Satsu_Village_Island`, sky, 12 x 4 x 12 | a generated island |
| `AQ_Forest_Mastery_10` "A Date With Death" | `Titan_Dungeon`, enclosed, 9 x 7 x 9 | a built map, `Data/Adventure_AQ_Forest_Mastery_10.json.gz` |

GeoData names the landmarks, creatures, chests and the size of each dungeon piece, but not the buildings. The layouts below are the
emulator's own.

**The Flying Fortress.** The card names no `MapGenerator`, so the emulator takes `Jungle_Island_NoSea`: an island in the sky with
no sea. Card slots 5 to 7 name creature sets (index + 1 in `CreatureSets`, 0 = none). All three are `CreatureSet_Jungle_LizardPeople`,
which the emulator uses for the surface (slot 6) and the caves (slot 7) instead of the biome's own creatures. Which slot is for what is
a guess, because the three are equal here. Two places:

| Landmark | Shape | Bosses |
|---|---|---|
| `FeatureGroup_Overground_Satsu_Village_Island` "Satsu Island Village" | village | `Jungle_Lizard_WardrakeTakara_BOSS_3` |
| `FeatureGroup_Overground_Satsu_Village` "Satsu Village" | fort | `Jungle_Lizard_WardrakeHokkush_BOSS_3`, `Jungle_Lizard_Brute_BOSS_3` |

The quest does not say where the bosses are, so the split is a choice (`FINALS` in `Tools/maps/make_adventure_quests.py`).

**A Date With Death.** `Tools/maps/make_titan_dungeon.py` builds one path of five rooms inside the landmark `Dungeon_Titan_Dungeon`
"Dark Heart of the Forest". Sizes and exits follow `DungeonPieceSpecs` (1 unit = 8 blocks):

| Room | Landmark | Inside, W x L x H | Content |
|---|---|---|---|
| Entrance | `Player_Start_Point_1` | 23 x 16 x 10 | two `Chest_Minor_Food_Titan` |
| The Pillars | `Underworld_Titan_Dungeon_LandMark_Room_1` | 23 x 24 x 18 | pillars, stairs to an exit 8 blocks up on the left |
| The Throne | `..._Room_2` | 39 x 32 x 26 | throne, two side stairs to a balcony, exit 16 blocks up |
| The Trials | `..._Room_3` | 23 x 24 x 16 | three rows of `Spike_Trap_Titan` with one gap each |
| The Chamber of Judgement | `..._Room_Boss` | 23 x 48 x 24 | `Forest_Rawbone_Kras_Ascended`, `Chest_Adventure_End` |

Guards come from `CreatureSet_Rawbones`. Creatures use `GenericFeatureSpawner` (back after 360 s): with `Quest_SpawnParams` (60 s)
Kras returned while the player was at the chest. The map file has no biome or palette, so those of the card stay.
`MapSettings.AdventureTemplate` first looks for `Adventure_<adventure name>`, then for `Adventure_<region>`. There is no airship; the
player leaves through the atlas.

`Chest_Big_Titan` is not placed: it needs `chest_big_titan_key`, and no source of this key was found.

Checked in game: both quests to the end (bosses killed with a test command), room names, the scene with Peregrine, the Death Amber,
the spikes, the end chest, the atlas, and a walk line through all five rooms without a step higher than one block, except over the
spikes. Not tested: a fair fight, two players, actually travelling away through the atlas.

## Spawn budgets in the data

`MapGeneratorGlobalConstants` has numbers that are not used yet:

- Creature packs: terrain budget 44, 11 per voxel area squared, times 0.9, 1.0 or 1.1 by difficulty and 1.05 at night. What a
  creature costs from the budget was not traced.
- Rock proportions by difficulty: Easy 0.6 / 0.3 / 0.1, Medium 0.5 / 0.35 / 0.15, Hard 0.4 / 0.35 / 0.25.
