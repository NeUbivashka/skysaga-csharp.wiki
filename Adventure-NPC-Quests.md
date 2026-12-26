# Adventure NPC Quests

Seven NPCs stand in the adventures and hand out side quests. They are not part of the [adventure chain](Adventure-Quests) and not the
[daily quests](Quest-Chains#daily-quests) of the city, although some dailies ask for them.

## Data

`QuestVendorComponentData` in GeoData has one entry per NPC, and the entity names it in its parameter `questvendorcomponentdata`.

| Entry | Entity | Quests used | What they ask for |
|---|---|---:|---|
| Blacksmith | `NPC_Blacksmith` | 86 | Craft 72, Possess 14 |
| Builder | `NPC_Builder` | 124 | Craft 109, Possess 15 |
| Gatherer | `NPC_Gatherer` | 121 | Possess 121, some from a chest or a creature |
| Hunter | `NPC_Hunter` | 40 | Possess 21, TakePhoto 19 |
| Miner | `NPC_Miner` | 17 | Possess 14, Craft 3 |
| Scout | `NPC_Scout` | 212 | Kill 120, TakePhoto 92 |
| TravellingVendor | `NPC_Travelling_Vendor` (Nik Nak) | 24 | conversations that start a chain |

| Field | Meaning |
|---|---|
| `Quests[].Quest` | the pool of the NPC. The conditions of a challenge can limit it to a biome |
| `NumQuestForAdventureSize` | how many a player gets by `MapSizeCategory`: Small 2, Medium 3, Large 5, Special 1. The Travelling Vendor has always 1 |

The category of a map size comes from `MapSizes`. The quests pay 250, 500 or 750 XP and `AdventureQuest_Easy/Medium/Hard_Reward_LootTable`;
100, 200 and 300 coins were seen.

`Hunter_Find_BoneFragment` is in the pool of the Hunter, but its `Job` is Crafter, while all others of the Hunter are Explorer. The client shows it under
"Available Quests" and never under "Completed Quests", so it cannot be handed in. The emulator leaves out every quest whose `Job` differs from the
rest of the pool; this is the only one.

## Flow

1. `Narrative_Intro_<Npc>`: the first conversation.
2. `Trigger_Complete<Npc>Quests` starts `Complete_<Npc>`, action `CompleteAllQuests`, which waits for all quests of this NPC.
3. The player accepts quests in "Available Quests" and hands them in under "Completed Quests". Both windows are those of the city vendors:
   [questsforentitylist](Jobs-and-XP#questsforentitylist), [ActivateJobChallenge](Jobs-and-XP#activatejobchallenge-171),
   [MarkChallengeComplete](Jobs-and-XP#markchallengecomplete-93).
4. After the last one `Complete_<Npc>` starts `CollectReward_<Npc>`: the NPC says "please take this recipe!" and the [mail](Mail)
   `NPC_AdventureQuest_Reward_Mail` ("All Quests Completed!") arrives with a recipe and a Keystone boost.

The Travelling Vendor differs: talk, do one thing (wave, dance, taunt, take a photo of him, kill Rawbones), talk again, 100 coins. Then his
[shop](NPC-Trading) `NPC_Travelling_Vendor` opens.

## Counting

| Action | Rule |
|---|---|
| `Possess` | `Materials.Primary.MaterialOrDefault`: `Type` = `Specific` names a material, `Biome1`..`Biome3` means the material of that tier in the palette of the realm. Iron of another colour does not count. The same test applies when the items are handed in |
| `Craft` | the item counts in any colour. Whether `Biome1` should be enforced here is not known |
| `Emote` | `EmoteWithTag` (tags of the emote), `NextToEntity` with `EntityVacinityParams` (filter and distance), `WithinLandmark` |
| `TakePhoto`, `NPC` | the entity is in the list of the packet and within `MaxDistance`, see [Photos](Photos#quest-photos) |
| `CompleteAllQuests` | `NPCs`: one of the list. `AllAdventureNPCs` + `IgnoreNPCs`: any NPC not in the list. One NPC is enough |

`Settler_Help_*`, `Explorer_Help_*` and `EndGameDaily_Help_*` use `CompleteAllQuests` as dailies. They ignore `NPC_Travelling_Vendor`.

The client leaves two texts unresolved: "Wave at a {landmark}" and "Collect {primaryMaterialName} Block".

## Emulator

`Tools/maps/make_quest_vendors.py` writes `Data/QuestVendors.json`: the pools, biomes, quest items, material palettes and emote tags.

**Where they stand is an emulator choice.** The data says neither which NPCs appear in an adventure nor where. The emulator puts all seven into every
adventure with generated terrain, each in its own camp, and picks the camp by its name:

| NPC | Camp (`FeatureGroup_Secondary_...`), the second one if the chain already uses the first |
|---|---|
| Blacksmith | BlacksmithHut |
| Builder | Logging_Site, Built_Camp |
| Gatherer | Orchard, Settled_Camp |
| Hunter | HunterHut, HunterCamp |
| Miner | Small_Mine, Cave_Mouth |
| Scout | LookoutTower, Ranger_tower |
| Travelling Vendor | FloatingTradingPost, DeadCaravan |

Blacksmith, Builder and Miner have a `Crafting_Device` beside them. Nik Nak's camp counts as the trading post, so the quest to wave there is done next to
him, although his text speaks of a floating island.

**Which quests are offered.** Every player gets an own random choice by `Weight` when entering, kept as long as the world runs. Only quests
that can be finished in this world are taken:

- the creature, landmark or chest exists;
- the terrain, trees, ore veins, chests and three rounds of creatures give enough of the item in the right material;
- for `Craft` the player knows the recipe in the basic colour or the colour of the realm, the materials exist and so does the device;
- for `Emote` the player owns a fitting emote.

Kick quests ([Attack](Quest-Chains#attack-quests)) are offered when a creature with the tag is on the map (not played through from the NPC yet). Not offered: selfies, which the
server does not support.

Side quests are dropped when the player goes to another world; coming back to the same world does not offer a finished NPC again.

### Tested

In the client, in three Forest worlds and one Desert world:

- Blacksmith: intro, five quests accepted, ore of the wrong colour not counted, crafting at the camp's device, four handed in by hand, the fifth completed by a
  command, reward conversation and mail.
- Hunter: all five handed in by hand in the Desert (items given by a command), with a photo of a Scarab; in the Forest a photo of a Wolf.
- Nik Nak: intro, wave, 100 coins, shop, one design bought.
- `Settler_Help_NPC_Forest` completed by the Hunter, not by Nik Nak. Two players in one world got different quests.
- Leaving and coming back.

Not tested: quests of the Builder, Gatherer, Miner and Scout played through; Nik Nak's other chains; Jungle and Arctic; small and medium maps; items gathered
only by playing; two players at the same NPC at once.
