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

Peregrine Wayfinder (`HUB_NPC_Explorer`) has two windows. "Completed Quests" lists what is ready to be handed in, with Submit
([MarkChallengeComplete](Jobs-and-XP#markchallengecomplete-93)); Skip leads to "Available Quests". The quest log (`Q`) can only discard a quest.

A daily is offered when `UnlockedBy.JobRank` is reached. In this build the faction jobs stay at rank 0 and only `Unified` (the Hero rank) grows, so the
rank to compare is the larger of the two. With the faction rank alone about 300 Explorer quests are never offered.

A place-bound quest (kills, chests, landmarks, photos, harvesting) counts only when all of these hold:

| Field | Condition |
|---|---|
| `BiomeSettings.Biome`, `.Adventure`, `.AdventureType` | the world the player is in |
| `ValidOnDifficulty.Easy`, `.Medium`, `.Hard` | difficulty of the adventure. The texts call them Heroic, Fabled and Epic for Easy, Medium and Hard; only the first and the last were seen in the game. A quest that is not valid on all three does not count outside of adventures |
| `TimeOfDay.OnlyAtNight`, `.OnlyAtDay` | day is from 0.25 to 0.75 of the cycle, the same limits as for the [temperature](Temperature) |
| `<Action>Params.MustAllBeDifferent` | each creature type or landmark counts once per quest ("Defeat 3 different types of enemy") |

The emulator keeps the subjects of `MustAllBeDifferent` in `active_challenges.subjects`. It handles `Kill`, `DiscoverLandmark` and `TakePhoto`; the
field is ignored for `Possess`, `EnterBiome`, `Harvest` and `Attack`.

## Medals

A medal (sigil) is the badge with a title over the player's name. The profile (`C`) has a Medals tab, "3/21" with a grey picture for a medal the player does not have.

46 challenges have `Awards.EnableSigil`. Each completed one adds a rank to its sigil; the Forest chain gives `ForestMaster` ten times, and with rank 10 the
client shows `Sigil_ForestMaster_Rank_Complete`. A new player owns wire index 1 (Alpha Tester) and 16 (no medal).

`availableplayersigillist`: per entry the sigil index and two u32. The second u32 is the rank: the number on the ribbon, and one chevron per rank with a new
colour after five (`FUN_0094A750`). The first is probably the progress to the next rank; the emulator sends 0 and nothing looked wrong.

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
- "3 different types", "Heroic adventure" against "Epic adventure", "at night".

Not tested: the links after `Step03_C`, the Desert and Jungle chains beyond the offer, the end of a chain (`UnlockEndGame_*`) and rank 10 of a medal, `OnlyAtDay`, a Medium adventure.
