# Jobs and XP

Alpha 10 (client 36731). The HUD XP bar, job ranks, job challenges (quests) and the XP
notification.

## The HUD XP bar shows the Unified job

The XP bar (`ui_xpBar_v3`, update `FUN_008CD090`, text `FUN_008CDDC0`: rank and
`{currentXP}/{targetXP}`) shows one job. Its name comes from a static string, `Unified`
(`0x01345F1C`, resolved into the global at `0x014883F0`). `FUN_00BB4B10` looks the job up in the
player's `clientjobrankcomponent.joblist` by name CRC and returns:

| Offset | Value |
|---|---|
| `+0x4` | current XP = `ExperienceTowardsNextRank` |
| `+0x8` | target XP = `RankExperienceValues[JobRank]`, counted from 0 (`FUN_00BB4980` passes `JobRank + 1` to `FUN_00CEF6E0`, which returns entry `n - 1`) |
| `+0xC` | `JobRank` |
| `+0xD` | `JobRank + 1`, capped at the number of `RankExperienceValues` |

The widget keeps a copy of this record at `+0x18C`. The text (`FUN_008CDDC0`) takes `{rank}` from
`+0x198` (`+0xC`, the plain `JobRank`), `{currentXP}` from `+0x190` and `{targetXP}` from `+0x194`.
So the rank shown starts at 0: a new player is rank 0 with a bar of 0/5000, and rank N needs
`RankExperienceValues[N]` XP to reach rank N + 1. Videos of the original Alpha 10 show the same
pairs (rank 5 with a 8052 bar, rank 13 with 17255).

GeoData `Jobs` (5): Crafter, Explorer, Gladiator, Tutorial (hidden), Unified. The visible jobs need
5000, 5500, 6050, ... XP per rank.

An empty `joblist` leaves the bar at zero.

## joblist

`clientjobrankcomponent` binding 0. SyncData vtable `0x0133A930`, reader `FUN_00BBBF10`, list
reader `FUN_00BBDFE0`:

| Field | Bits | Encoding |
|---|---:|---|
| count | 7 | ranged max 64; at 64 a bit and a full-width u32 count |

Each entry (`FUN_00BBED30`, 0x30 bytes in memory):

| Field | Bits | Encoding |
|---|---:|---|
| JobNameCRC | 33 | presence bit, full-width u32 CRC of the job name |
| JobRank | 8 | ranged max 200 (`FUN_00BB98D0`), 0-based |
| ExperienceTowardsNextRank | 32 | full-width u32 |
| NormalAvailableJobChallengeList | 4+ | ranged max 10 count (`FUN_007D71D0`), at 10 a bit and a u32; then per entry a presence bit and a u32 CRC |
| MasterAvailableJobChallengeList | 4+ | same; the [expert quests](Quest-Chains#expert-quests) |
| PrestigeRank | 32 | full-width u32 |

## clientjobrankcomponent bindings

| Binding | Sync | Parameter | Reader case |
|---:|---:|---|---|
| 0 | 90 | joblist | `FUN_00BBDFE0` |
| 1 | 4 | activejobchallengelist | `FUN_00BBCDF0` |
| 2 | 26 | completedjobchallengelist | `FUN_00BBC880` |
| 4 | | normaljobchallengerefreshdata | `FUN_00BBEC70` |
| 5 | | masterjobchallengerefreshdata | `FUN_00BBEC70` |
| 13 | 138 | questsforentitylist | `FUN_00BBD590` |
| 14 | 104 | locationspecificquestsready | 1 bit |

### activejobchallengelist

Count ranged max 0x400 (at 0x400 a bit and a u32). Each entry (`FUN_00BBE2E0`):

| Field | Bits | Encoding |
|---|---:|---|
| JobChallengeCRC | 1+32 | presence bit, full-width u32 |
| Progress | 32 | full-width u32 |
| CRCCollection | 1+ | optional; clear bit = absent |
| ExpiryDeadlineTime | 64 | time (`FUN_00C71680`) |
| ResetProgressDeadlineTime | 64 | time, see [Starting over](Quest-Chains#starting-over) |
| AutoReactivateTime | 64 | u64 |
| FromEntity | 1+32 | presence bit, full-width u32 CRC |
| RewardClaimed | 1 | bit |

### normaljobchallengerefreshdata and masterjobchallengerefreshdata

Both use the same reader (`FUN_00BBEC70`):

| Field | Bits | Encoding |
|---|---:|---|
| ActiveTime | 64 | time (`FUN_00C71680`) |
| LastRefreshIndex | 32 | full-width u32 |
| ActiveRefreshIndex | 32 | full-width u32 |

The vendor's "Time until quests refresh" (`FUN_00A00F40`) shows `(ActiveTime - now) * 0.001`
seconds. `FUN_00BB7940` returns ActiveTime (component `+0x80` normal, `+0x90` master). With
ActiveTime 0 the timer reads 00s.

### completedjobchallengelist

Count ranged max 0x4000, then a presence bit and a u32 CRC per entry, sorted by CRC.

### questsforentitylist

What the quest vendor's "Available Quests" window lists. Count ranged max 8. Each entry is the
vendor entity id (u32) and a list of offers, count ranged max 10. Each offer: StaticJobChallengeCRC
(presence bit, u32), an optional UUID (bit, then four u32), one bit.

Quest vendors are NPCs with the parameter `questvendorcomponentdata` = `dailyfactionquests` and a
`faction` (explorer, crafter, gladiator), and the [NPCs in adventures](Adventure-NPC-Quests).

## ActivateJobChallenge (171)

Client to server, sent by the Accept button of the quest page (`FUN_0092F950`, stub
`FUN_0092FC60`). Payload: two CRC values (presence bit and u32 each), the challenge and the entity
it came from. The client waits for no reply: the vendor window and the quest log update from the
synced lists.

Which quests are offered and which worlds they count in: [daily quests](Quest-Chains#daily-quests).

## Quest page buttons

The quest page handler (`FUN_0092D0E0`) checks four button events:

| Event | Action |
|---|---|
| AcceptQuest | `FUN_0092F950`: ActivateJobChallenge (171) |
| SubmitQuest | `FUN_0092FA00`: MarkChallengeComplete (93) with bits 0, 1 |
| DiscardQuest | confirmation dialog, then the todo component's vtable `+0x48` with the task ID and 1: TodoListTaskRemove (263) |

A second screen (`FUN_00B20530`, event GetReward) sends MarkChallengeComplete with bits 1, 0.

## MarkChallengeComplete (93)

Client to server (stub `FUN_00930010`). Payload: the challenge as a CRC value (presence bit and
u32), then two bits. SubmitQuest sends 0, 1; GetReward sends 1, 0. The field names of the bits are
not known.

## Challenge awards

`JobChallenges[].Awards` holds Experience, LootTable, LearnRecipeVariant, MailReward, EnableSigil,
LearnEmote and EventScore. In 36731, 1152 challenges have a LootTable, and every one of them has
`PutAwardsInInventory` set. 31 have LearnRecipeVariant, 16 MailReward, 46 EnableSigil, none
LearnEmote. MailReward names a [reward letter](Mail#reward-letters). LearnRecipeVariant is a
`RecipeVariants` name; the server puts it straight into the recipe book. Currency from the
LootTable goes [to the wallet](Items#currency); an item that does not fit goes to the
[mail](Mail). Item removals have a reason
enum that includes QuestHandIn.

`CompleteWhenProgressReached` is false for 468 of the 476 daily challenges.

## The quest log is the todo list

The quest log (`ui_questLog_v3`, builder `FUN_0092A040`) does not read `activejobchallengelist`. It
lists `clienttodolistcomponent.todotasklist` (component handle at window `+0x2F40`, set by
`FUN_00929A20`). With that list empty the quest log is empty, however many challenges are active.

`todotasklist` (sync 159) is a list with count ranged max 64. Each task (`FUN_00CE6FB0`):

| Field | Bits | Encoding |
|---|---:|---|
| ID | 8 | ranged max 255 |
| Complete | 1 | bit |
| CollectionTaskData | 1+ | optional; clear bit = absent |
| JobChallengeTaskData | 1+33 | optional; then JobChallengeCRC as presence bit and u32 |
| Timestamp | 64 | time (`FUN_00C71680`) |
| IsSubTask | 1 | bit |

A task with a non-zero timestamp is marked as tracked.

### TodoListSetTaskTimestamp (264)

Client to server, sent by the quest log tick box (stub `FUN_009D3080`): task ID (8 bits), then an
optional timestamp (bit, 64 bits). Present when the task is ticked, absent when unticked. The other
todo RPCs, also client to server, are TodoListTaskErase (261), TodoListTaskAdd (262) and
TodoListTaskRemove (263).

### TodoListTaskRemove (263)

Client to server (stub `FUN_009D3BA0`): task ID (8 bits), then a reason ranged max 11 (4 bits).
DiscardQuest sends reason 1.

## XPGained (91)

Wire id `E1`. Reader object vtable `0x012C08FC` (registered by `FUN_007DE0B0`), reader
`FUN_008021B0`, payload reader `FUN_007EA210`:

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| XPGained | 32 | full-width u32 |
| JobChallenge | 11 | ranged index into `JobChallenges` (`FUN_007D7E90`); 0 = none, otherwise GeoData index + 1 |
| Job | 3 | ranged index into `Jobs` (`FUN_007D7E10`), GeoData index + 1 |
| TargetCRC | 1+32 | presence bit, full-width u32 |
| ItemSpec | 1+ | optional [item reference](Items#item-reference) |
| PlayerName | 1+ | optional string |
| LandmarkEntityID | 1+32 | optional full-width u32 |
| XPGainedAsBonus | 32 | full-width u32 |

The client shows the gain on the XP bar. The server updates `joblist` itself; the client does not
add the XP to it.

The handler (`FUN_007D31A0`) needs Job to be non-zero and posts a UI event. Its only listener
(`FUN_008CD060`, registered by `FUN_008CCCD0`) queues the gain only when JobChallenge is not 0.
XP without a job challenge (crafting) only moves the bar.

### XP popup

The XP bar widget (`FUN_008CD090`) takes queued gains one at a time. A gain whose Job is not
`Unified` (the handle at `0x014883F0`, set from the name by the initialiser at `0x0042B800`) stays
at the head of the queue and is not shown. The text is the string `0x630D71A5`,
"{xpmessage} +{xpgained} XP". `FUN_00C39CA0` classifies the challenge by its Job CRC (`+0x158`):

| Challenge | xpmessage |
|---|---|
| Job empty (the `Grinder_*` challenges) | the challenge's `MeandrosInfo.Name` string, with `targetname` |
| any other | string `0x35026DA7`, "Quest Completed!" |

For a grinder the kind of the challenge's parameters (`+0x554`, virtual `+0x30`) picks the
target name:

| Kind | targetname |
|---|---|
| 0 (Kill and similar) | PlayerName; otherwise the LandmarkEntityID entity's name; otherwise the entity blueprint whose name CRC is TargetCRC (`FUN_00BE36B0`, name through `FUN_00788E10`) |
| 1 (Harvest and similar) | the ItemSpec item's name with its materials ("Brown Iron Chunks"); without ItemSpec, the item whose name CRC is TargetCRC |
| other | none |

Grinder strings in 36731: Harvest "Gathered {targetname}", Kill and KillAssist "Killed
{targetname}", DiscoverLandmark "Discovered {targetname}", FindChest "Found Chest", LearnRecipe
"Learned {targetname} Recipe", Repair "Repaired {targetname}", CompleteAdventure "Completed
Adventure!". The string table also has "Crafted {targetname}" for
`CHALLENGE_NAME_GRINDER_CRAFT`, but 36731 has no `Grinder_Craft` challenge, so crafting XP cannot
show a text.

For a kill the emulator sends the CRC of the creature's entity name (`Forest_Chicken`) as
TargetCRC; the client shows "Killed Chicken". Tested in game.

In the extracted string tables (`Extracted/ResBank_0000/StringTables`) each text is listed
next to the key of the following entry: the text for hash `H` is the entry before the one
labelled `H`.

## Where XP comes from

Most XP comes from job challenges (`JobChallenges[].Awards.Experience`, 1989 entries). The 21
`Grinder_*` challenges give XP on every occurrence. Their `GrinderAwards.Experience` is 15 for
`Grinder_FindChest`, set for the PvP grinders, and 0 for kills, harvesting, repairing, learning a
recipe, discovering a landmark and completing an adventure. For harvesting the amount comes from
other data; for kills no amount was found in the client.

### Harvesting

XP = quantity of the pickup x `Resources[].XPForHarvesting` x rank multiplier x difficulty multiplier,
rounded down.

| Factor | Data |
|---|---|
| `XPForHarvesting` | 1 for `Metal_Ore` and `Keystone_Fragment`, 0 for every other item. Other items give no XP and no message |
| rank multiplier | `Jobs[].GrinderXPMultipliers[rank - 1]`: 5, 4, 3, 2, 1. From rank 5 on it stays 1 |
| difficulty multiplier | `Adventures[].XPDifficultyMultipliers` of the current adventure for Easy / Medium / Hard: 1/2/3, 0.5/2/4, 1/1/1 or 0/1/2. 1 outside of adventures |

Evidence: "Gathered Brown Iron Chunks +4XP" at rank 2
([issue #3](https://github.com/NeUbivashka/skysaga-csharp/issues/3)); "Gathered Grey Iron Chunks +16XP" at rank 26 in
`AQ_Forest_Mastery_10` on build 36382, where a kill gave 60. Both are four times their base of 4 chunks and 15 XP, which is the Hard multiplier.

### Kills

XP = 15 x rank multiplier x difficulty multiplier, divided by the number of players who hit the creature within the last 15 seconds, rounded
down, at least 1. Every one of these players gets it. The kind and the health of the creature do not matter: a boss gives as much as an archer.
A creature without the tag `aggressiveai` (chicken, pig, sheep) counts 5 instead of 15.

The numbers are read from recordings, they are not in the client data:

| Recording | Rank | Message |
|---|---:|---|
| [build 36382](https://www.youtube.com/watch?v=eySvhlrhl1E), `AQ_Forest_Mastery_09` and `_10` | 26 | Brigand Fighter, Brigand Archer, the boss Kras Ascended: +60 each |
| [build 36156](https://www.youtube.com/watch?v=fOX7zZI7uWM), `AQ_Forest_Mastery_07` | 21 | Rawbone Deadeye, Skulker, Brute: +60 each |
| [build 35639](https://www.youtube.com/watch?v=LTgUMEXfm8E) | 11 | Skitterling, Brigand Archer, Bear Whelp: +16 each |
| [build 35639](https://www.youtube.com/watch?v=TdIvzz5E_m4) | 8 and 9 | Rawbone +19 or +9, Outlaw +16 or +8, Chicken +6 |
| [build 35223](https://www.youtube.com/watch?v=TYtlUoSRm7M) | 2 | Outlaw Archer +80 |

The older builds used 16 as the base, had no difficulty in it, and had other rank multipliers (5 at rank 2, about 1.2 at rank 8). The value for peaceful animals comes from the chicken alone.

### Other sources

| Source | Emulator | Recorded in the original |
|---|---|---|
| [Loot chest](Loot-Chests) | 15 (`Grinder_FindChest`) x rank multiplier | +15 at ranks 21 and 22 on build 36156, in the adventure where a kill gave 60, so without the difficulty. The last chest of the same recording seems to show +10; not explained |
| Discovering a [landmark](Adventure-Quests) with a name | 15 x rank multiplier | +15 at ranks 11, 21 and 22; +75 at rank 1 |
| Completing an adventure | `Biomes[].XPForCompletingAdventure` (75) x rank multiplier x difficulty multiplier | not seen in a recording |
| Learning a recipe from a scroll | not implemented | +100, +200 and +400 on build 35639 (Heroic Forest Warhammer, Heroic Forest Shield, Window Shutter (Large)). The rule was not found: the amounts do not follow the recipe's `TotalValue` |
| Crafting | [by the value of the materials](Crafting) | "Crafted Heroic Forest Warhammer +12XP" on build 35639 |

### 302 DisplayPlayerJobRankUp

Tells a player that somebody else reached a rank. Sender side of the client `FUN_007DA1B0`, handler `FUN_007D5510`. It writes one line to the chat, for
example "TestPilot has achieved Hero Rank 12!".

| Field | Type | |
|---|---|---|
| player UUID | optional UUID | the player who ranked up |
| player name | string | shown as `{playerName}` |
| is prestige | bit | 0: `REMOTE_PLAYER_RANK_UP`, 1: `REMOTE_PLAYER_PRESTIGE_RANK_UP` |
| job | optional u32 | CRC of the job name, for example `Unified` ("Hero") |
| new rank | u8 | shown as `{jobRank}` |

The emulator sends it to the other players on the same island. Who received it in the original is not known. The player who ranked up does not get it.
Not tested: the prestige line, the text while a dialogue covers the screen.

`Tools/maps/make_grinder_xp.py` writes the multipliers to `Data/GrinderXp.txt`.

Tested on the server with a player of rank 7 in a Hard adventure: landmark +15, kill +60 alone and +30 when two players hit the creature, adventure +150.
The message of [302](#302-displayplayerjobrankup) was seen in the chat of a second client. Not tested: Easy and Normal adventures, ore from veins.

