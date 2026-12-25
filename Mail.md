# Mail

Alpha 10 (client 36731). The mailbox, letters with attachments, reward letters with a paid boost,
and the RPCs around them. The server owns the letters; the client shows the list it receives and
asks for every change.

## Status in the emulator

| Step | State |
|---|---|
| Mailbox on the home island, minimap, overhead and HUD icons, "New Message" notice | Seen in the client |
| List, opening a letter, letters kept over a server restart | Seen in the client |
| Boost with Keystones, coins to the wallet, items to the inventory | Seen in the client |
| Mystery Boxes: visible at once, taken by one *Take all*, still in the inventory after a rejoin (see [Mystery Boxes as attachments](#mystery-boxes-as-attachments)) | Seen in the client |
| Delete, dragging one attachment out, choosing the plain rewards, forced boost, AutoOpen, AutoDelete | Seen in the client |
| Shop purchase with a full inventory (104), *Take all* with a full inventory (the item stays in the letter), a letter from a job challenge | Seen in the client |
| Recipe scrolls as attachments with their recipe name, job challenge loot that does not fit, a second player at the same mailbox (sees only their own letters), `OldCity_AcceptReward_Settler` (`LootStorage` with `FromMail`) | Seen in the client |
| Letters with an OverrideMail condition: `HomeIslandEngagement_Reward_Mail` resolves in two steps to the FTUE letter; its forced boost and *Take all* complete `FTUECOFL_Earn_EngagementReward` | Seen in the client |
| Island and owner name in the island letters (see [MailItem](#mailitem)) | Not filled in |
| DailyRewardSentToMailbox (103) | Not sent |

## How it fits together

1. The server appends a letter to `mailitemlist` and sends
   [NewMailRecieved](#143-newmailrecieved).
2. The client answers with [MailCheck](#145-mailcheck) and marks the mailbox as loading.
3. The server syncs `mailitemlist` and sends [RemoteMailSynced](#148-remotemailsynced), which ends
   the loading state.
4. The client compares the number of letters with the number it had. New ones raise the
   "New Message" notice and the HUD icon; a letter with the AutoOpen flag opens by itself.
5. Opening the mailbox device also sends MailCheck. Opening a letter sends
   [MailRead](#144-mailread).

The attachments are not in the letter. They are ordinary item entities in the inventory of a
separate `MailItem` entity, and the letter holds the id of that entity.

## The list rows

`FUN_008B51A0` gives each row two states: `Read` or `Unread` (grey or white text) and `Attachment`
or `noAttachment` (the cart icon). Nothing else in the row depends on the letter. The orange "!" on
the envelope is part of the row art: it stays on a letter that is read and has nothing left to take.

## Opening the mailbox

The mailbox screen opens from the `Mailbox` device, a placeable `InteractableDevice` allowed on
home and guild islands. No recipe, shop or loot table in GeoData gives the item. The device gets a
minimap marker, an overhead marker and a "!" while there are unread letters.

| Screen | Id |
|---|---|
| MailBox (the list) | 0x38 |
| MailMessage (one letter) | 0x6D |
| MailIconHUD | 0x7C |

The `Mail` feature (30, 0x1E) must be unlocked, see
[Feature Unlocks and HUD](Feature-Unlocks-and-HUD).

## mailitemlist

Player `clientmailboxcomponent` (constructor `FUN_00957860`), one synced parameter,
`mailitemlist`, sync index 111. Reader `FUN_00CE9250`, writer `FUN_00CEC150`. The list is sent only
to its owner.

| Field | Bits | Encoding |
|---|---:|---|
| count | 7 | ranged max 0x40; at 0x40 a bit and a full-width u32 count |

Each letter (reader `FUN_00CEA2F0`, writer `FUN_00CEC600`, 0x288 bytes in memory), in order:

| Field | Bits | Encoding |
|---|---:|---|
| Subject | 1+ | string, see below |
| Message | 1+ | string |
| SenderUUID | 1 or 129 | optional UUID |
| MessageTime | 64 | u64 |
| MessageUUID | 1 or 129 | optional UUID; every mail RPC names the letter by it |
| AttachmentEntity | 32 | full-width u32, id of the `MailItem` entity, 0 without attachments |
| Flags | 8 | see below |
| AttachmentIDs | 4+ | count ranged max 0xC (at 0xC a bit and a u32), then an optional UUID per item |
| MessageStringData | 1+ | presence bit, then three optional u32 CRCs: Subject, Message, Sender |
| JobMessageData | 1 | presence bit; content not used by the emulator |
| TimedAdventureMessageData | 1+ | presence bit, MailType 2 bits, NumConsecutiveWins 6 bits |
| PlayerSigilMessageData | 1 | presence bit; content not used by the emulator |
| RewardMailMessageData | 1+ | presence bit, then the [reward data](#reward-letters) |
| EventMessageData | 1 | presence bit; content not used by the emulator |

String: a bit that is 1 for a non-empty string; then a bit for the length form, 0 for an 8-bit
length (below 0xFF) and 1 for a length ranged max 0xFF00; then the bytes.

Flags:

| Bit | Meaning |
|---:|---|
| 0 | read |
| 1 | Subject is the decimal text of a CRC to localise |
| 2 | Message is the decimal text of a CRC to localise |
| 3 | not known |
| 4 | AutoOpen: the letter opens as soon as it arrives |
| 5 | AutoDelete |

Localised letters use MessageStringData: the CRC-32 of the string table key, for example
`SHOP_BUYBYMAIL_TITLE`. Subject and Message stay empty.

New letters go to the **end** of the list. `FUN_00957EA0` treats the entries beyond the old count
as the new ones.

## MailItem

Entity type `MailItem`, component `clientinventorycomponent`:

| Sync | Parameter | Default |
|---:|---|---|
| 0 | currencysourcetype | 2 |
| 1 | inventorycomponentdata | |
| 2 | inventoryentitylist | |
| 3 | islanduuid | |
| 4 | maxinventoryslots | 12 |
| 5 | takeonly | true |

`inventoryentitylist` has 9 + `maxinventoryslots` entries. The first 9 are the equipment slots that
every inventory has, and the mail window skips them (`FUN_00857D60`): attachment `n` is entry
`9 + n`.

**Island names in the text.** The texts of the `PROMOTED_ISLAND_ENGAGEMENT_*` letters contain
`{islandName}` and `{islandOwnerName}`. `FUN_008B4BD0` fills them from the island whose UUID is in
`clienthomeislandreferencecomponent.islanduuid` of the letter's `MailItem`; with an empty UUID the
placeholders are shown as they are (seen in the client). `{playerName}` is filled by the client
itself. The emulator leaves the UUID empty: completing a promoted island is not implemented, and
only the test command sends these letters. That feature has to store the island with the letter.

In a letter with a boost choice the attachments are in two halves of `maxinventoryslots >> 1`
slots: the plain rewards first, the boosted rewards second.

## Reward letters

RewardMailMessageData:

| Field | Bits | Encoding |
|---|---:|---|
| BoostStatus | 3 | ranged max 4 |
| BoostCost | 11 or 33 | bit 0 and 10 bits below 0x400, otherwise bit 1 and a u32 |
| HomeIslandActivity | 3 | ranged max 4; values not known, the emulator sends 0 |
| FromJobChallenge | | `JobChallenges` index + 1, ranged max `JobChallenges` count + 1; 0 for none |
| ForcePlayerToBoost | 1 | bit |
| RewardMailType | 3 | ranged max 6 |
| OriginalNumberOfRewards | 8 | ranged max 0xF0 |

| Value | BoostStatus | RewardMailType |
|---:|---|---|
| 0 | None: a plain letter, every attachment can be taken | IslandPublished |
| 1 | Undecided: the player has to choose | IslandRewardTrackStageCompleted |
| 2 | Unboosted: the first half can be taken | JobChallengeCompleted |
| 3 | Boosted: the second half can be taken | JobChallengeCompletedPremiumBoost |
| 4 | | TutorialFinished |
| 5 | | IslandEngagement |

`FUN_00CE8030` decides whether a slot can be taken. It answers yes for every slot while the status
is None or Undecided, so the server has to refuse a transfer from an undecided letter itself.

An undecided letter shows both rows with *Claim your rewards* and *Boost your rewards with
Keystones!* and the price. The buttons send [SetMailBoostStatus](#149-setmailbooststatus).

**OriginalNumberOfRewards covers both rows.** The slot drawer `FUN_008B80B0` clears an empty slot
only while its index inside the row is below this number; above it, an empty slot is left as it was
drawn. The number therefore has to be the larger of the two rows. With 3 for a letter with 3 plain
and 4 boosted stacks, the icon of the fourth stayed in the window after it was taken.

### Mystery Boxes as attachments

An inventory that arrives with EntityAdd goes through `FUN_00C3B4E0`, which looks at the item of
every cell and clears the cell when `FUN_00C07170` returns 0. For ObjectType MysteryBox that
function requires `inventoryitemcomponent.teachitemcrc` to name an entry of GeoData
`MysteryBoxSpecs`; for a teacher item it requires a known recipe variant. Without the value the
box is missing from the letter and, after a rejoin, from the player inventory, until the next
sync of the list. The values are described in
[Items](Items#items-with-their-own-entity-type).

### RewardMail data

GeoData `RewardMail` has 26 entries: Subject, Message and Sender string keys, LootTable, Type,
AutoOpen, AutoDelete, ForcePlayerToBoost, BoostCost and an optional override (another letter used
when a condition holds).

| Name | Type | Loot table | Boost cost | Flags |
|---|---|---|---:|---|
| Daily_Tourist_Reward_Mail | JobChallengeCompleted | DailyTouristReward_LootTable | 5 |  |
| Early_HomeIslandEngagement_Reward_Mail | IslandEngagement | Early_Engagement_Reward_LootTable | 2 |  |
| EndGame_Daily_Premium_Reward_Mail | JobChallengeCompletedPremiumBoost | Daily_Master_Quest_LootTable | 0 |  |
| FTUECOFL_Enter_HomeIsland_Mail | JobChallengeCompleted | Settler_Tut_ViewPoint_01_TalkToNPC_Table | 0 | AutoDelete |
| FTUE_HomeIslandEngagement_Reward_Mail | IslandEngagement | Early_Engagement_Reward_LootTable | 2 | ForcePlayerToBoost |
| HomeIslandEngagement_Reward_Mail | IslandEngagement | Engagement_Reward_LootTable | 5 |  |
| Island_Visits_Reward_Track_Mail_01 | IslandRewardTrackStageCompleted | Publish_Milestone_1_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_02 | IslandRewardTrackStageCompleted | Publish_Milestone_2_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_03 | IslandRewardTrackStageCompleted | Publish_Milestone_3_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_04 | IslandRewardTrackStageCompleted | Publish_Milestone_4_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_05 | IslandRewardTrackStageCompleted | Publish_Milestone_5_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_06 | IslandRewardTrackStageCompleted | Publish_Milestone_6_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_07 | IslandRewardTrackStageCompleted | Publish_Milestone_7_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_08 | IslandRewardTrackStageCompleted | Publish_Milestone_8_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_09 | IslandRewardTrackStageCompleted | Publish_Milestone_9_Reward | 5 |  |
| Island_Visits_Reward_Track_Mail_10 | IslandRewardTrackStageCompleted | Publish_Milestone_Final_Reward | 5 |  |
| NPC_AdventureQuest_Reward_Mail | JobChallengeCompletedPremiumBoost | NPC_AdventureQuestNPCs_LootTable | 3 | AutoOpen |
| OldCity_Explorer_Reward_Mail | JobChallengeCompletedPremiumBoost | OldCity_Explorer_Reward_LootTable | 1 | AutoOpen, AutoDelete, ForcePlayerToBoost |
| OldCity_Settler_Reward_Mail | JobChallengeCompletedPremiumBoost | OldCity_Settler_Reward_LootTable | 1 | AutoOpen, AutoDelete, ForcePlayerToBoost |
| Published_Island_Reward_Mail | IslandPublished | Published_Home_Island_Reward_LootTable | 5 |  |
| QC_arcticMastery_Step03_Mail | JobChallengeCompleted | ArcticMastery_Step03_Mail_Rewards_Table | 0 |  |
| QC_DesertMastery_Step03_Mail | JobChallengeCompleted | DesertMastery_Step03_Mail_Rewards_Table | 0 |  |
| QC_ForestMastery_Step03_Mail | JobChallengeCompleted | forestMastery_Step03_Mail_Rewards_Table | 0 |  |
| QC_JungleMastery_Step03_Mail | JobChallengeCompleted | JungleMastery_Step03_Mail_Rewards_Table | 0 |  |
| QC_RaceTutorial_CAT10_01_Rewards | JobChallengeCompleted | QC_RaceTutorial_CAT10_01_Table | 0 |  |
| Settler_Tut_Chain_Gather_From_Adventures_002_Mail | JobChallengeCompleted | Settler_Tut_Chain_Gather_From_Adventures_000_LootTable | 0 |  |

16 job challenges send a letter through `Awards.MailReward`:

| Challenge | Letter |
|---|---|
| Auto_Daily_Tourist_EngageWithHomeIslands | Daily_Tourist_Reward_Mail |
| CollectReward_Blacksmith | NPC_AdventureQuest_Reward_Mail |
| CollectReward_Builder | NPC_AdventureQuest_Reward_Mail |
| CollectReward_Gatherer | NPC_AdventureQuest_Reward_Mail |
| CollectReward_Hunter | NPC_AdventureQuest_Reward_Mail |
| CollectReward_Miner | NPC_AdventureQuest_Reward_Mail |
| CollectReward_Scout | NPC_AdventureQuest_Reward_Mail |
| FTUECOFL_Enter_HomeIsland | FTUECOFL_Enter_HomeIsland_Mail |
| HI_EngageWithPromotedIsland | HomeIslandEngagement_Reward_Mail |
| OldCity_SpeakTo_ExplorerLeader_01 | OldCity_Explorer_Reward_Mail |
| OldCity_SpeakTo_SettlerLeader_01 | OldCity_Settler_Reward_Mail |
| QC_ArcticMastery_Step03_A_Return | QC_arcticMastery_Step03_Mail |
| QC_DesertMastery_Step03_A_Return | QC_DesertMastery_Step03_Mail |
| QC_ForestMastery_Step03_B | QC_ForestMastery_Step03_Mail |
| QC_JungleMastery_Step03_A_Return | QC_JungleMastery_Step03_Mail |
| Settler_Tut_Chain_Gather_From_Adventures_002 | Settler_Tut_Chain_Gather_From_Adventures_002_Mail |

The boosted row comes from the same loot roll. GeoData resources have a `DefaultBoost` with
`QuantityMultiplier` 2.0 (1.0 only for `Armour_Gladiator_Survival_Dropsuit_Torso`), and three loot
entries name their own boosted item (`BoostedItemSpec`: the Old City Explorer and Settler rewards
and a KeystoneFragment list).

## RPCs

### 143 NewMailRecieved

Server to client, `FF 16`. Stub `FUN_007F83C0`, handler `FUN_007D2A40`.

| Field | Bits | Encoding |
|---|---:|---|
| mail | 1 or 129 | optional UUID |

The handler sends MailCheck. It does not add the letter: that comes with `mailitemlist`.

### 144 MailRead

Client to server, `FF 17`, when a letter is opened: optional UUID of the letter. The server sets
flag bit 0.

### 145 MailCheck

Client to server, `FF 18`, empty. Sent after NewMailRecieved and when the mailbox is opened. The
server answers with the current `mailitemlist` and RemoteMailSynced.

### 146 DeleteMail

Client to server, `FF 19`: optional UUID of the letter. The client offers *Delete this mail* only
when nothing in the letter can be taken any more (`FUN_00CE80F0`).

### 147 TakeMailAttachment

Client to server, `FF 1A`:

| Field | Bits | Encoding |
|---|---:|---|
| mail | 1 or 129 | optional UUID |
| item | 1 or 129 | optional UUID of the item taken |

This is only the notice. The item itself moves with the
[InventoryItemTransfer](Devices-and-Interaction#inventoryitemtransfer) (63) sent just before it:
source the `MailItem` entity, target the player, slot `9 + n`, the full count, option 9
(`FUN_00CE82E0`). *Take all* (`FUN_00CE82A0`) repeats the pair for every slot whose item the client
can resolve and that fits the inventory.

### 148 RemoteMailSynced

Server to client, `FF 1B`, empty. Stub `FUN_007FC340`, handler `FUN_007D2AA0` →
`FUN_00957990`: ends the loading state of the mailbox.

### 149 SetMailBoostStatus

Client to server, `FF 1C`:

| Field | Bits | Encoding |
|---|---:|---|
| mail | 1 or 129 | optional UUID |
| status | 3 | BoostStatus, 2 or 3 |

The server takes BoostCost Keystones for status 3 and syncs the letter with the new status.

### 103 DailyRewardSentToMailbox

Server to client, `ED`. Payload: full-width u32 entity id (stub `FUN_007EFCB0`, handler
`FUN_007D3680`). Fires entity event 0x7E. When a [daily reward](Daily-Rewards) does not fit the
inventory. The emulator does not send it.

### 104 ShopItemsSentToMailbox

Server to client, `EE`. Payload: full-width u32 entity id, the player (stub `FUN_007FFFF0`,
handler `FUN_007D36C0`). Fires entity event 0x92, the popup `SHOP_SENTTOMAILPOPUP_TITLE`
"Inventory Full".

### 196 DebugForceSendTimedAdventureMail

Client to server, `FF 4B`, a debug call. Not handled.

## What the emulator does

| Step | Server |
|---|---|
| Storage | Table `character_mails`: texts or string keys, time, flags, reward data and the attachments as jsonb. The `MailItem` and item entities are created when the character enters a world. |
| Send | `Mailbox.Send`: item entities, then the `MailItem` entity, EntityAdd for all, the letter at the end of the list, save, NewMailRecieved. |
| Take | A transfer out of a `MailItem` is accepted only from the owner of the letter, only into the player and only from the half that BoostStatus allows. A wallet currency goes to the wallet instead of a slot. |
| Boost | Accepted once, from Undecided. Boosted needs the Keystones in the wallet; Unboosted is refused with ForcePlayerToBoost. |
| Delete | Refused while something can still be taken. The unchosen half is removed with the letter. |
| Job challenge | `LootStorage` challenges with `FromMail` advance when an attachment is taken, checked against `FromRewardMailType`. All three such challenges (`OldCity_AcceptReward_Settler`, `OldCity_AcceptReward_Explorer`, `FTUECOFL_Earn_EngagementReward`) now wait for the player. |
| Test commands | `!mail text <words>`, `!mail item <item> [count]`, `!mail <reward letter>` |

Code: `Managers/Player/Mailbox.cs`, `Components/ClientMailBoxComponent.cs`, `RewardMailTable.cs`,
`Data/RewardMails.json` (from `Tools/maps/make_reward_mails.py`), `SkySaga.Data/InitialMailbox.cs`.

Emulator choices, not known from the original:

- One mailbox is placed on every home island, 7 or more voxels from the arrival point, once per
  island (`worlds.mailbox_placed`).
- Shop purchases and job challenge loot that do not fit the inventory go to the mail. The strings
  `SHOP_BUYBYMAIL_*` and `SHOP_SENTTOMAILPOPUP_*` show this for the shop only.
- MessageTime is sent as Unix time in milliseconds. The client never shows it: the list builder
  `FUN_008B51A0` writes a constant blank into `string_messageDate`.
- Letters with bought items use the Sender key `TIMED_ADVENTURE_MESSAGE_FROM` ("From: The Union of
  Settlers"). The list shows that text by itself when the key is empty, the open letter does not.
- `MailItem` and its items are sent to every player in the world, like the vault. The letters are
  sent only to their owner.

## Not known

- Flag bit 3 and the HomeIslandActivity values.
- The content of JobMessageData, PlayerSigilMessageData and EventMessageData.
