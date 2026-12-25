# Daily rewards and message of the day

Both are parts of one window, `ui_MOTD` (screen 0x3E `MessageOfTheDay`, constructor `FUN_009005F0`), which contains the widget `ui_daily_reward`
(`FUN_009E69C0`).

**The 36731 client never opens this window.** The callers of the two functions that open screens (`FUN_00785820`, `UiScreens_Open`) were
listed: none passes 0x3E, and no value in `GeoData.json` or `Entities.json` names the screen. The callers that take the screen from
a variable (the button bar, device interaction, the game mode lists, the popups) were read, but not every one of their sources was traced;
the client also never sent RPC 150 in any test session. The string
`DAILY_REWARD_NOTIFICATION_COLLECT` ("Collect your Daily Reward from your Island Browser") points to a later place for the rewards, but the
Atlas of this build does not create the widget. So the emulator implements neither part, and the RPCs 102, 150 and 152 never arrive.
The rest of this page is read from the code and was **not tested**.

## Conditions of the window

`FUN_00900850` lets the window open when

- the client was started without `disablemotd`;
- `UISettings.ShowMessageOfTheDay` of the game mode is true: only `GameMode_HomeIsland` and `GameMode_DestinationSelection`;
- feature 27 `MessageOfTheDay` is unlocked. Feature 26 `DailyLoginRewardTrack` adds the reward widget.

## Reward data

`DailyRewardSets` has three sets, all with the same track `DailyRewardTrack_CAT6_C` of 28 days:

| Day | Reward | Day | Reward |
|---:|---|---:|---|
| 1 | 2000 Coins | 15 | 6000 Coins |
| 2 | 25 Keystone_Fragment (Forest) | 16 | 25 Keystone_Fragment (Desert) |
| 3 | 10 Catalyst_Metal_Weapon | 17 | 5 Key_EndGame |
| 4 | 25 LogicNetwork_Ingredient_Titan | 18 | 150 LogicNetwork_Ingredient_Titan |
| 5 | MysteryBox_Settler_S1_1 | 19 | 80 CrafterCurrency |
| 6 | 40 CrafterCurrency | 20 | 3 MysteryBox_Settler_S1_1 |
| **7** | Tool_Settler_Casting_Wand | **21** | MysteryBox_Emotes_Epic |
| 8 | 4000 Coins | 22 | 10000 Coins |
| 9 | 25 Keystone_Fragment (Mountain) | 23 | 25 Keystone_Fragment (Jungle) |
| 10 | 5 Keystone_Component_1 | 24 | 5 Key_EndGame |
| 11 | 50 LogicNetwork_Ingredient_Titan | 25 | 75 LogicNetwork_Ingredient_Titan |
| 12 | MysteryBox_Settler_S1_2 | 26 | 3 MysteryBox_Settler_S1_2 |
| 13 | 60 CrafterCurrency | 27 | 100 CrafterCurrency |
| **14** | Recipe_Teacher (Build_Spike_Trap_Basic) | **28** | Keystone_DailyBonus (Player_Bonus_World_Adventure) |

Bold days are special rewards.

## clientdailyrewardcomponent

Reader `FUN_00D22080`.

`dailyrewardtrackdata` (sync index 40, `FUN_00D22620`):

| Field | Encoding |
|---|---|
| TrackNumber | u8 |
| RepeatCount | u8 |
| RewardTrack: count | ranged 32; at 32 a flag and a u32 |
| each reward | [item reference](Items#item-reference), then the quantity as u32 |
| SpecialDays: count | as above |
| each | u8 |

`dailyrewarddata` (sync index 39, `FUN_00D21F20`):

| Field | Encoding |
|---|---|
| RewardNumber | u8, the next reward, from 0 |
| NextRewardTime | u64, milliseconds; the button is active from this time on (`FUN_00D21E60`) |

## RPCs

| RPC | Direction | Payload | Meaning |
|---|---|---|---|
| 102 CollectDailyReward | to server | nothing (`FUN_00A7FAB0`) | the player collects reward RewardNumber |
| 103 DailyRewardSentToMailbox | to client | [Mail](Mail#103-dailyrewardsenttomailbox) | the reward did not fit the inventory; the letter has the texts `MOTD_MAIL_TITLE` and `MOTD_MAIL_BODY` |
| 150 RequestMOTD | to server | nothing (`FUN_009E50B0`) | the window opens |
| 151 MessageOfTheDay | to client | below | the answer |
| 152 UpdateDailyInfo | to server | one string (`FUN_009E6510`) | the message with this ID was shown |

After 102 the widget waits until `dailyrewarddata` arrives.

### 151 MessageOfTheDay

The reader `FUN_009E5560` is registered only while the window waits for the answer.

| Field | Encoding |
|---|---|
| first string | string |
| list: count | ranged 26; at 26 a flag and a u32 (`FUN_009E53C0`) |
| each | ranged 25, then a string |
| three strings | string |
| last value | u32 |

An empty first string closes the wait. Which string is the ID, the picture and the text was not traced. The texts of the original messages are the
13 `MOTD_*` keys of `str_MOTD_strings`.

`messageofthedaycomponent` of the player has CurrentDailyID and NumberOfUniqueMOTDSeen.
