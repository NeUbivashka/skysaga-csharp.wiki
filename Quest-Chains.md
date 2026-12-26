# Quest Chains and Medals

Alpha 10 (client 36731). The long quest chains of the City of Last Light (`QC_ForestMastery_*`, `QC_ArcticMastery_*`, `QC_DesertMastery_*`,
`QC_JungleMastery_*`), the daily quests that start them, and the medals (sigils) they give. The chain inside one adventure is a different thing:
see [Adventure Quests](Adventure-Quests). Job challenges in general are on [Jobs and XP](Jobs-and-XP).

## The four chains

188 challenges. Every link names the next one in `Chain.NextChallengeInChain`; the last link is `UnlockEndGame_<biome>`.

| Chain | First link | Links | Offered |
|---|---|---:|---|
| Forest | `QC_ForestMastery_Step01_A_Enter` | 46 | not a daily: started by the action `Trigger_FTUECOFL_StartForestMastery` at the end of the introduction (narrative list `FTUECOFL_ExplorerLeader_MeetTeam_List`) |
| Arctic | `QC_ArcticMastery_Step00_Return` | 36 | daily of the Explorers from rank 2, weight 1000 |
| Desert | `QC_DesertMastery_Step00_Return` | 36 | from rank 5 |
| Jungle | `QC_JungleMastery_Step00_Return` | 36 | from rank 10 |

`Step00_Return` is "Speak to Hafaar the Wanderer to start the Ice Mastery quest chain" (`HUB_NPC_KeystoneShop`).

### One step

| Link | Action | Text in the game |
|---|---|---|
| `_StepNN_Enter` | `EnterBiome` with the adventure in `BiomeSettings.Adventure` | Complete the adventure: "Adventure Calls" |
| `_StepNN` | `CompleteAdventure` | |
| `_FarHailer` (some) | `EnterBiome`, the hub | Return to the City of Last Light |
| `_Return` | `CompleteNarrative` with an NPC, or `CompleteQuest` with several `Possess` quests | Speak to Peregrine Wayfinder; Deliver Simple Wooden Bottle to Peregrine Wayfinder |
| `_Speak` | `CompleteNarrative` | the talk that gives the rewards |

Other links: `CompleteQuest` without a named quest (`Step01_B`, "Complete at least 1 Daily Quest") and four `Equip` quests at once ("Equip a full set of
Heroic Forest armour").

`ResetProgressWhen.PlayerLeavesBiome` with `Chain.ChallengeToResetTo`: a player who leaves the adventure before its end goes back to `_Enter`.

### CompleteQuest without a named quest

`CompleteQuestParams.NonSpecificQuestSettings`, checked when any other challenge is completed. `Yes`, `No` and `NA` (does not matter).

| Field | Compared with |
|---|---|
| `Faction` | `Job` of the finished challenge |
| `IsDaily` | `ListAsDailies` |
| `IsCQ`, `IsMasterQuest`, `IsHomeIslandQuest` | the flags of the same name |
| `IsEndOfChain` | it has no next challenge |
| `AdventureQuestTypesAllowed` | `AdventureQuestType` |

## Daily quests

Each faction has its own quest giver in the city, an entity with `questvendorcomponentdata` = `dailyfactionquests`: `HUB_NPC_Explorer` (Peregrine Wayfinder),
`HUB_NPC_Crafter` and `HUB_NPC_Gladiator`. A quest can be accepted and handed in only there, so a hub map without one of them locks a whole faction.
`HUB_NPC_ExpertQuests` (`harddailyfactionquests`) gives the [expert quests](#expert-quests). `HUB_NPC_CommunityQuests` (`communityquests`) is not in the hub map of the emulator.

The quest giver has two windows. "Completed Quests" lists what is ready to be handed in, with Submit
([MarkChallengeComplete](Jobs-and-XP#markchallengecomplete-93)); Skip leads to "Available Quests". The quest log (`Q`) can only discard a quest.

A daily is offered when the rank is inside `UnlockedBy.JobRank`. In this build the faction jobs stay at rank 0 and only `Unified` (the Hero rank) grows. The emulator
offers a quest when **either** rank is in the range: with the faction rank alone about 300 Explorer quests are never offered, and with the Hero rank alone the
beginner quests `*_Tut_*` (range 0 to 1) are never offered. This rule is a guess.

The emulator offers only what a player can finish. It checks the quest, its child quests and every following link of its chain: all of the 349 dailies pass except those below.
Not offered:

| Quests | Missing on the server |
|---|---|
| `Settler_Grinder_Get_*_Vote`, `QC_Tourist_00` | `GetPhotoLike`: likes for photos |
| `Gladiator_Kill_Enemies_With_Armour` and other `PvPKill` with `MinimumArmourValue` | the unit of the value is unknown |

### What counts

| Action | Counted when | Details |
|---|---|---|
| `Craft` | the item is collected from the device | item and materials of `ItemSpecFilter` |
| `Place` | a prop or a block volume is placed | outside of Build Off only for quests that do not name its arena |
| `BuyItem` | a purchase in any shop | a [Blueprint Draft](Blueprints) is taken with its own RPC (`FF 02` + ordinal 0x7B) and counts too |
| `ConsumeItem` | food is eaten, a scroll or a draft is used | |
| `LogicNetworkCreateConnection` | a wire is connected | `FromObject`, `ToObject` |
| `InteractWithEntity` | `E` on the device | |
| `KnowRecipe` | always | progress is the number of known recipes. A new player already knows about 26, so "Learn 25 Recipes" is ready at once |
| `CompleteAllQuests` | all side quests of one NPC in an adventure are done | [Adventure NPC Quests](Adventure-NPC-Quests#counting) |
| `MakeAFriend` | a new friend since the quest was accepted | text: "Follow another player" |
| `TakePhoto`, `MustBePhotoOf` = `None` | any photo | the client writes "Quest subject is in frame" by itself |

### Conditions on the player's own island and on friends

| Field | Meaning | Quests |
|---|---|---:|
| `BiomeSettings.OnlyAllowedOnOwnHomeIsland` | "1 Picture Taken of an Island You Own": the photo is taken on the own island | |
| `BiomeSettings` with the type HomeIsland and `IsAllowedOnOwnHomeIsland` = false | "Visit 10 Home Islands": the own island does not count, and each island counts once | 17 |
| `LocalFriendsRequired` | 1 or 2 friends must be in the same world at the moment of the action | 16 |

A place-bound quest (kills, chests, landmarks, photos, harvesting) counts only when all of these hold:

| Field | Condition |
|---|---|
| `BiomeSettings.Biome`, `.Adventure`, `.AdventureType` | the world the player is in |
| `ValidOnDifficulty.Easy`, `.Medium`, `.Hard` | difficulty of the adventure. The texts call them Heroic, Fabled and Epic for Easy, Medium and Hard; only the first and the last were seen in the game. A quest that is not valid on all three does not count outside of adventures |
| `TimeOfDay.OnlyAtNight`, `.OnlyAtDay` | day is from 0.25 to 0.75 of the cycle, the same limits as for the [temperature](Temperature) |
| `<Action>Params.MustAllBeDifferent` | each creature type or landmark counts once per quest ("Defeat 3 different types of enemy") |

The emulator keeps the subjects of `MustAllBeDifferent` in `active_challenges.subjects`. It handles `Kill`, `DiscoverLandmark`, `TakePhoto` and `EnterBiome`; the
field is ignored for `Possess`, `Harvest` and `Attack`.

## Medals

A medal (sigil) is the badge with a title over the player's name. The profile (`C`) has a Medals tab, "3/21" with a grey picture for a medal the player does not have.

46 challenges have `Awards.EnableSigil`. Each completed one adds a rank to its sigil; the Forest chain gives `ForestMaster` ten times, and with rank 10 the
client shows `Sigil_ForestMaster_Rank_Complete`. A new player owns wire index 1 (Alpha Tester) and 16 (no medal).

`availableplayersigillist`: per entry the sigil index and two u32, the **progress** and the **rank**. The rank is what the ribbon shows
(`FUN_0094A750`): one of 12 ribbon colours by `rank / 5`, chevrons basic below 5, bronze below 15, silver below 35, gold from 35.

### Which medals have ranks

The tooltip (`FUN_008845A0`) writes the level, and for some medals "{progress} of {target}", only when the `PlayerSigils` entry has
`ProgressEachTimeAwarded` or a `ProgressionJobChallenge` (`FUN_00CCCE00`). In 36731 `ProgressionJobChallenge` is empty everywhere, so only the
four realm medals and the Halloween one have ranks. All other medals are drawn with the look of rank 35 and no number.

The target comes from `FUN_00CCCAA0`: level 1 at progress 0, then each level costs

- `LinearProgressionRange` if `ForceLinearProgressionRange` (1.0 for the realm medals, so one step is one rank and no bar is shown), or
- `GlobalConstants.SigilLevels[level].ProgressRangeForLevel` (4, 6, 8, 10 ...) x `ProgressionRangeMultiplier`, rounded.

Consequence: `RankRewards` (hats at ranks 5, 10, 25 and 50 of `ExplorerQuest1`, `PhotoOthersIsland` and `SettlerQuests`) cannot be reached with
this data. The mail text for them (`PLAYER_SIGIL_RANK_MESSAGE_*`) and descriptions of weapons "Unlocked by reaching rank 5 in the Bearbane Medal"
are leftovers of older builds. The emulator does not implement them and sends progress 0.

### Where the medals come from

| Medal | Name | Given for |
|---|---|---|
| `ForestMaster`, `DesertMaster`, `JungleMaster`, `ArcticMaster` | Forest, Desert, Jungle, Ice Master | each step of the realm chain, `Awards.EnableSigil`, one rank each |
| `ExplorerQuest1`, `SettlerQuests` | Wayfinder, Foundations | the first daily quest of the Explorers or Settlers (`*_Unlock` challenges, always active) |
| `PhotoOthersIsland` | Travel Photographer | a photo on the island of another player, `Grinder_Sigil_PhotoOthersIsland` |
| `SettlerPVPComplete` | Build Off Veteran | finishing a Build Off, `Grinder_Sigil_SettlerPVPComplete` |
| `UltimateCreator` | Crowd Pleaser | "Reach an Island Engagement Milestone": claiming a stage of the [reward track](Island-Publishing). No challenge gives it, only the text |
| `ConnoisseurTourist` | Tourist | "Receive an Island Engagement Reward", on the island of somebody else. Only the text, too |
| `KrasKiller` | Deathslayer | a medal scroll in Chilly Death Amber (`Quest_Item_Unique_Treasure_Amber_2`) |
| `CommunityQuest_Contribute`, `CommunityQuest_Win`, `Halloween_2016_Pumpkin_Head_Medal` | | medal scrolls of community and Halloween quests, which the emulator does not run |
| `BronzeStarter` ... `GoldFounder` | | medal scrolls of the cash shop packs |
| `Alpha`, `None` | Alpha Tester, New Arrival | everybody |
| `VIP`, `RadiantWorlds`, `SkySagaTeam`, `NPC_Eva_Icestrider` | | staff and NPCs |

`Grinder_*` challenges are never in the active list of a player; their `GrinderAwards` belong to an event that always counts.

Checked in the client: the scroll with the medal animation, a second scroll, the scroll from the amber, the sale to Harana, the photo medal, medals after a change
of world and a restart, the Medals tab. Not tested: the medals for the Build Off, the milestone and the engagement reward, and those of the cash shop.

Medals that do not come from a completed challenge are saved by name in `characters.learned_sigils`. Owning a medal twice changes nothing.

The client compares the old list with the new one itself and shows "New Medal Unlocked!" or "Rank Up!" with the name of the medal. No RPC is needed.

## Conversations: narrativescompleted

`clientplayernarrativecomponent.narrativescompleted` (sync 118, SyncData vtable `0x01356C18`, reader `FUN_00CFBBD0`) is the list of conversations the player has finished:
count 16 bits (`0xFFFF` escapes to a u32), then for each the index into `Narrative` + 1, ranged max 533 (10 bits).

The client reports each finished line with [NarrativeCompleted (105)](Client-RPCs#105-narrativecompleted), keeps it in a list of its own at `+0x34` and removes it from there when the synced list
contains it (`FUN_00954600`). A server that never sends the list makes every NPC repeat its greeting after each change of world: Harana welcomed the
player to the city every time.

| GeoData | Meaning |
|---|---|
| `NarrativeLists[].Narratives[].CompleteOnceSeen` | the line belongs into the list once it was shown. False only for the small talk of a few NPCs |
| `Narrative[].ResetsOnWorldLoad` | forget it with the next world; 73 lines of the travelling vendor |

Emulator: saved in `characters.completed_narratives`. The lines of an adventure (`Narrative_AQ_*`) are forgotten when a new adventure starts, and the lines a
`CompleteNarrative` quest waits for are forgotten when that quest starts, otherwise a repeated quest could never be finished. Both are emulator rules.

## What only the owner may see

`clientjobrankcomponent` belongs to the player entity, and a client takes the quest lists of **any** player entity for its own notifications: with two players in the
city, one saw "Complete the adventure: Adventure Calls" when the other one got the quest. Other players must get `joblist` only (the rank over the head).
`Data/OwnerOnly.txt` names whole components or `component.parameter`.

The number next to each name in the group window is the rank of the player who looks at it: `FUN_008EC6F0` reads the level from the window's own player for every
line. That is the client's behaviour and cannot be changed by the server.

## How it looked in the original

[Build 36156](https://www.youtube.com/watch?v=fOX7zZI7uWM), end of `AQ_Forest_Mastery_07`, rank 21:

| Time | On the screen |
|---|---|
| 11:01 | last chest opened, "Found Chest" |
| 11:17 | small banner "Quest Chain Step Complete - Search for Agnes Black and the final Death Amber", then "Press L to answer your Farhailer" |
| 11:32 | green banner "QUEST COMPLETE!", new quest "Speak to Peregrine Wayfinder 0/1", still there in the city |
| 12:25 | Rewards window with Collect after the talk |
| 12:31 | "Rank Up! Press [C] to view your medals in your character profile", then "Forest Master" |
| 12:41 | "Quest Chain Step Complete - Speak to Peregrine Wayfinder" and +15000 XP, the value of `QC_ForestMastery_Step07_Speak` |

The emulator shows the same order.

## Emulator

`JobChallenges.cs` (offers, start of the Forest chain, restart), `JobChallengeProgress.cs` (world, time and difficulty of a quest, `EnterBiome`, `CompleteAdventure`, `CompleteQuest`),
`Narratives.cs`, `SkySaga.Data/PlayerSigils.cs`. `Tools/maps/make_job_challenges.py` writes `Data/JobChallenges.json` and `Data/SigilAwards.txt`,
`Tools/maps/make_ftue_script.py` writes `Data/FtueScript.json`.

The Forest chain starts when a player without any `QC_ForestMastery_` quest enters the hub, because most players of the emulator skip the introduction.

### Tested

26 December 2026, two clients on a test server:

- Forest: start in the hub, leaving `AQ_Forest_Mastery_01` early goes back to `_Enter`, completing it, the talk with Peregrine, +2500 XP, two recipes, the medal at rank 1; "Complete at least 1 Daily
  Quest" with a daily handed in to Peregrine; `AQ_Forest_Mastery_02`, three deliveries, the medal at rank 2; the full set of armour of `Step03_C` (started by a command).
- The adventures themselves were completed by a command, not on foot.
- Arctic: accepted in the window, the talk with Hafaar, next link `Step01_Enter`.
- Offers at rank 3 and rank 12, a restart of the server in the middle of the chain, the greeting of Harana not repeated.
- All three quest givers: offers, accepting a Gladiator quest, handing in at the Crafter (250 XP and 100 Knots).
- `QC_Unlock_Lumo_*` from placing five 3D letters to the reward of Kamcha: placing, editing, a pressure pad, five wires (made by a command). Kamcha's last line shows
  `{LocalPlayerName!}` because of a typo in the original text table.
- `Settler_Tut_Sell_Blueprints_02` and `_03` (taking and using a draft), crafting 5 Roof Thatch, selling a recipe, repairing, a photo of the own island, 25 recipes, a new friend.
- "Visit 10 Home Islands": the own island is not counted, another one is, the same one again after a restart of the server is not. "With a friend": no progress alone, progress with a friend in the world.
- "3 different types", "Heroic adventure" against "Epic adventure", "at night".

Not tested: the links after `Step03_C`, the Desert and Jungle chains beyond the offer, the end of a chain (`UnlockEndGame_*`) and rank 10 of a medal, `OnlyAtDay`, a Medium adventure;
of the dailies: the Gladiator quests for falling, revenge and first blood in a real match, quests that need two friends, the rest of the Race, Build Off and Blueprint chains.

## Expert quests

Kentigern the Pale, `HUB_NPC_ExpertQuests` (`questvendorcomponentdata` = `harddailyfactionquests`, faction Explorer), offers the challenges with `IsMasterChallenge`
(`EndGameDaily_*`, 78 in the data, 60 of them `AvailableForDailies`). They go in the second list of the job, `MasterAvailableJobChallengeList`
([Jobs and XP](Jobs-and-XP)), and are rolled at the same time as the normal dailies.

Unlocking:

1. His narrative list has `UnlockCondition` = `Condition_AtLeastOneBiomeMasterySigil`, true when any of the four realm medals is at rank 10
   (condition test `SigilLevel` with `Sigil` and `SigilLevel`). The rank of a medal is the number of completed challenges with that medal in
   `Awards.EnableSigil`. For the Forest medal the tenth is `QC_ForestMastery_Step10_A_Speak` (Tao Ying).
2. Before that he says one of `Narrative_EndGame_Denied_01` to `_04` and opens no window. The server also refuses to activate an expert quest.
3. `QC_ForestMastery_Step10_B` (Peregrine) starts `UnlockEndGame_Forest`: talk to Kentigern. He says `Narrative_EndGame_Forest`, then `Narrative_MasterDaily_Forest`,
   and from then on opens "Completed Quests" and "Available Quests" like the other quest givers.

Build 36731 shows as many rows as `Jobs[].NumberOfActiveChallenges` of the job (4) and hides the rest of the list, so the emulator rolls 4. A gameplay video of the
older build 36382 shows 5. The reward is a Dungeon Chest Key (`Key_EndGame`) and 500 or 1000 XP.

His place in the hub map (73, 44) is a choice of the emulator. In the video he stands on a square with glowing runes behind Peregrine's balcony.
A quest for a boss that no adventure of the emulator places (`*_BOSS_*`) is not offered.

## Attack quests

Action `Attack`, one point for each hit on a creature that lands (not dodged or blocked):

| `AttackParams` | Meaning |
|---|---|
| `EnemyWithTag` | tag of the creature. Without it any swing counts, also a miss: the tutorials of the old city |
| `AttackType` with `WithSpecificAttackType` = `Yes` | the [EquippedAction](Client-RPCs#29-runactionlist) has the tag `Attack_Basic`, `Attack_Quick` or `Attack_Power` |
| `WithSpecificAttack` | name of the EquippedAction, for example `Kick` (Tab key, no damage) |
| `AttackerInAir`, `VictimInAir` | `Yes`, `No` or `NA`. The emulator looks for solid ground up to 0.25 below the feet |
| `MustAllBeDifferent` | every point needs another kind of creature; with `AllowSameTypeButDifferentInstance` another creature is enough |
| `PVPOnly` | not supported |

## Starting over

`ResetProgressWhen` sets the progress of an unfinished quest back to 0:

| Flag | When |
|---|---|
| `PlayerDies` | any death, not only in a match |
| `PlayerTakesDamage` | health lost to an attack, a fall or drowning |
| `PlayerHealsDamage` | food or a perk that restored health. Eating at full health and the natural regeneration do not count (the second is a guess) |
| `PlayerKillsAnything` | a creature killed by the player; assists do not count |
| `PlayerReturnsHome` | arrival on the own island |
| `PlayerLeavesBiome` | the adventure is left before its end, see the mastery chains above and [Adventure Quests](Adventure-Quests) |

`ResetProgressTimeLimitFromFirstProgressInSeconds` starts with the first point. The server sends the end as `ResetProgressDeadlineTime` in the active quest (RakNet time in
ms); the client counts down next to the name in the tracker ("02m:40s"). At the end the progress goes back to 0. The end is not stored in the database: after a restart of
the server such a quest starts over.

`KillCheckParams.AssistsCountAsKills`: every player who hit the creature within the assist window gets the point, with the weapon of their own last hit.
`KillAssist` counts only the helpers.

### Tested

In the client: Kentigern before and after the medal, the talk of `UnlockEndGame_Forest`, four and more quests in the list, accepting, handing in with reward; basic hits,
hits in the air and kicks by hand; quick and power attacks through a server command; reset by damage, death and the time limit; the countdown; assist of a second player.

Not tested: reset by healing while wounded, by a kill and by the return home; `VictimInAir`; the quests of the other three realms.

## Chains that start by themselves

`AutoActivate` puts a challenge in the active list without an NPC. `UnlockedBy.RecipeKnowledgeRequired` = `JustForResource` means that it starts
when the player knows the recipe of the resource it is about.

| Chain | Starts with | Told by |
|---|---|---|
| Special gear, `SettlerGearIntro_*` and the Earthshaper Gauntlet | the recipe of the item is known | nobody |
| Gramophone, `QC_Gramophone_Tut_*` | the first Vox Gem in the inventory | Blacksmith, Builder, Gatherer, Hunter, Miner or Scout in an adventure |
| Mischief Powder, `QC_Mischief_Powder_Tut_*` | the first `Gunpowder` in the inventory | Nik Nak in an adventure, then Kamcha in the city |
| `Auto_Daily_Tourist_EngageWithHomeIslands` | every day | nobody; engage with 5 different islands, 500 XP and `Daily_Tourist_Reward_Mail` |
| `Explorer_Sigil_ExplorerQuest1_Unlock`, `Settler_Sigil_SettlerQuest1_Unlock` | always active | [medals](#where-the-medals-come-from) |

`Pick_Of_Arc` and `Pick_Of_Range` have introduction quests but no recipe in 36731.

### Special gear

Each item has two links, Possess and then Equip, and a last one that asks for its use. All of them were finished in the client (+500 XP each).

| Item | Last quest | Statistic |
|---|---|---|
| Boots | let the boots place 40 blocks | `AutoPlaceVoxels` ([Perks](Perks#perks-of-an-item)) |
| Harness | fly | `FreeFlySpeed` |
| Goggles | switch on the building grid | `EnableBuildingGrid` |
| Gloves | build 10 blocks | |
| Earthshaper Gauntlet | drag a plane, then activate it | [Volume tool](Volume-Build-Tool) |

### Gramophone

1. `01`: possess a Vox Gem. Hidden links `01a` to `01e` (Wooden_Log 1, Metal_Ore 10, LogicNetwork_Ingredient_Titan 1, Wax 1) start at the same time and watch the inventory.
2. `02`: "Talk to someone in the realms about Vox Crystals".
3. The NPC says `02a` when all the materials are there already. It finishes `01f` and leads straight to the recipe. Otherwise the NPC says `02b`, and `03` with
   one quest per material starts.
4. The recipe `Build_Gramophone_1x2x1_Ultimate` is learned, `04`: craft it.

### Mischief Powder

1. `01`: possess Gunpowder. `02`: ask Nik Nak. As above, `02a` when Cotton and Wooden_Log are in the inventory, otherwise the quests `03a` and `03b`.
2. The recipe `Build_Firecracker_Ultimate` is learned. `04`: `DiscoverLandmark` with `BelongsToLandmark` = `Firework_Factory_Feature`, "Discover a Fireworks Factory".
3. `05`: craft 5 [fireworks](Fireworks) at the `Fireworks_Device`. `06`: launch one in the City of Last Light.
4. `07`: Kamcha gives the recipe of the firework launcher as a scroll. `08`: craft `Lumo_Out_FireworkLauncher_Xu`.

**Fireworks Factory.** The texts say that lost devices stand "throughout the Realms, inside buildings known as Fireworks Factories" and that one "might have to look in a
few different Realms". The original building is not in the client, so the emulator builds its own: an open hall with a roof and a chimney, a surface landmark
`Firework_Factory_Feature` with the nested `Firework_Factory_Landmark` (the one with the name for the banner) around a `Fireworks_Device`. One adventure out
of three has one, decided by the world seed. The shape and the odds are choices of the emulator (`TerrainLandmarks.PlaceFireworksFactory`).

### Murad

The seller of island deeds, Murad the Well-Travelled (IslandDeedShop), tells `QC_UGCBasics`. He was missing from the hub map; his place (64, 43) and the start of the chain by
itself are choices of the emulator.

### SecondHome, RaceIsland, Decorator, Tourist, Build Off

The talks are in `str_Quest_Chain_Conversation_Strings.xlsx` and in the client.

| Chain | NPC | Needs | Links |
|---|---|---|---|
| `QC_SecondHome_00` | Murad | `QC_UGCBasics_Step03`, Crafter rank 3 | use a [Title Deed](Home-Islands), visit 3 islands of others, get 3 likes |
| `QC_RaceIsland_00` | Murad | `QC_SecondHome_03b` | use a deed, place race devices, share the island, complete races |
| `QC_Decorator_00` | Supplier Pellam | nothing | 32 white planks, 2 white bookshelves, 3 blue barrels, 1 purple Four-Poster Bed, 4 black Elegant Upholstered Chairs |
| `QC_Tourist_00` | Murad | `QC_SecondHome_03b` | visit an island, photos on 5 islands, visit 5 Jungle islands, photos on 5 Mountain islands with a friend near, 10 [photo likes](Photos#likes-and-quests), 10 visits and 20 likes of the own islands |
| `QC_BuildOff_00` | Crafter guildmaster | `Condition_FTUE_Unlock_Buildoff` | play and place in [Build Off](PvP-and-Game-Queues#build-off) matches |

`QC_Tourist_00` and `QC_BuildOff_00` have `AvailableForDailies` and come as a [daily quest](#daily-quests). The heads of the other three have neither that flag nor `AutoActivate`, so
nothing in the data starts them. The emulator starts them by itself as soon as the needs are met, like `QC_UGCBasics` (its choice).

`QC_SecondHome_02a` names `03b` as the next link; `02b` and `03a` (like an island) are in the data but no link leads to them.

**Colours of the Decorator.** `QC_Decorator_03a`, `04a` and `05a` do not have an `ItemSpec` but a `LootTable` (`QC_Decorator_03_Table` …) with `MaterialsMustMatch`. The item of the table has other
materials than the quest text: a barrel of `Wood_Brown` and `Metal_Grey` for "blue Barrels (use Azurewood and blue Iron)". The emulator follows the text: the same materials in blue, purple
and black (`make_job_challenges.py`). With `RequiresHandIn` and `CompleteWhenProgressReached` together the items stay with the player: the same pair is on `OldCity_PickUp_SharpRock`, whose
rock is needed for the next quest.

### Tested

26 December 2026: the start on login, Murad's talk and the first three links of `QC_UGCBasics`, all the gear quests, both branches of the gramophone up to the active craft quest,
Mischief Powder from the talk with Nik Nak (with the materials) through the factory, five fireworks and the launch to the scroll from Kamcha.

Also on 26 December: the Decorator chain with Pellam's six talks and the last reward (a brown barrel and a barrel with grey iron do not count), Murad's talks of SecondHome, the start of
RaceIsland right after `QC_SecondHome_03b`, `QC_Tourist_05a`. The items came from a test command, not from crafting.

Not tested: the other links of RaceIsland and Tourist, `QC_Decorator_02a`, crafting the gramophone and the launcher, Mischief Powder without the materials, the daily Tourist quest.
