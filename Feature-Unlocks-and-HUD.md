# Feature Unlocks and HUD

## Unlocked feature set

`unlockedfeaturecrcset` on the Player (sync 162), reader `FUN_00C426B0`.

| Field | Bits | Encoding |
|---|---:|---|
| count | 6 | escaped count, escape 62 |
| per feature | 33 | presence bit, then the full-width CRC32 of the feature name |

**The CRCs must be sorted ascending.** The client binary-searches the set (`FUN_00C42220` →
`FUN_00C42320` → `FUN_00C2BFF0`). An unsorted set arrives complete but most lookups miss, so
features stay locked and the HUD stays hidden.

The CRC is the client's 32-bit UI hash (`FUN_006E4CA0`): MSB-first CRC32, table `0x012A2268`,
initial value 0, over the lower-cased name.

The feature component (vtable `0x01331D74`) keeps the set at `+0x24` and the previously announced
set at `+0x40`. For every newly added feature it posts one `FeatureUnlockData {feature, 1}` UI
message (`FUN_00B297B0`), only for the local player's entity, and skips the very first set it
receives. The UI message bus is synchronous.

### Feature names

Table at `0x01405278` (`FUN_00BE86D0`). The server sends names, so this order matters only when
reading the client: it is the argument of `IsFeatureUnlocked`.

| # | Feature | # | Feature | # | Feature |
|---|---|---|---|---|---|
| 0 | Backpack | 21 | GuildUI | 42 | QuestLog |
| 1 | Vault | 22 | GameQueue | 43 | DestinationSelectionHotkey |
| 2 | Chat | 23 | GameQueue_SettlerPVP | 44 | DestinationSelectionBiomes |
| 3 | HandCrafting | 24 | GameQueue_GladiatorPVP | 45 | BlueprintStudio |
| 4 | ArmourSlots | 25 | GameQueue_EndGame | 46 | GlobalShop |
| 5 | Hotbar | 26 | DailyLoginRewardTrack | 47 | UGC_CommunityIslands_FTUE |
| 6 | Photo | 27 | MessageOfTheDay | 48 | BonusAdventures |
| 7 | DailyAdventures | 28 | WelcomeHint | 49 | ContentRotationAdventures |
| 8 | PickupEntities | 29 | WelcomeIslandTitle | 50 | ChargeBar |
| 9 | RepairItem | 30 | Mail | 51 | HealthBar |
| 10 | DismantleItem | 31 | Map | 52 | Hotkeys |
| 11 | DestroyItem | 32 | Sigils | 53 | FactionMarkIcon |
| 12 | DiscardItem | 33 | GameMessages | 54 | HardCurrencyIcon |
| 13 | SocialUI | 34 | MysteryBoxShop | 55 | KnotsIcon |
| 14 | UGC_CommunityIslands | 35 | HomeIslandStorageChests | 56 | DestinationSelectionFTUEForest |
| 15 | UGC_Blueprints | 36 | DetailedItemTooltips | 57 | Profile |
| 16 | Friends | 37 | AddPersonalQuests | 58 | EquipItem |
| 17 | ProfileUI_Islands | 38 | XPBar | 59 | ToggleCursor |
| 18 | Groups | 39 | DirectionalIndicator | 60 | ReticuleEntityText |
| 19 | CoFL | 40 | ImmobiliseWarning | 61 | JumpToLocation |
| 20 | IslandPublishing | 41 | CurrencyConverter | 62 | Noof (the count, not a feature) |

### Unlock conditions

GeoData `GlobalConstantsLockableFeatures[0].LockableFeatureConfigurations` has one entry per
feature: `UnlockCondition` (`Condition`, `Invert`), `UnlockActions` (always, entity and voxel
action lists run on unlock) and `AllowDebugUnlocking`. There is no unlock order: features open
as their FTUE conditions become true.

| Condition | Features |
|---|---|
| none | ArmourSlots, DirectionalIndicator, ImmobiliseWarning, KnotsIcon, ToggleCursor |
| none, `Invert` true | GameQueue_GladiatorPVP, Vault |
| `Condition_OldCity_PickUpSharpRock_Complete` | Backpack, Hotkeys |
| `Condition_OldCity_OpenInventory_Complete` | EquipItem |
| `Condition_OldCity_ChoosePath` | HealthBar, Hotbar |
| `Condition_OldCity_SpeakToGladiator_Complete` | Friends, SocialUI |
| `Condition_OldCity_SpeakToALeader_Complete` | CurrencyConverter, Mail |
| `Condition_OldCity_Complete` | Chat, CoFL, DestinationSelectionBiomes, DestinationSelectionFTUEForest, DestinationSelectionHotkey, Photo, PickupEntities, Profile, ReticuleEntityText |
| `Condition_FTUE_EnteredNewPlace` | AddPersonalQuests, DailyLoginRewardTrack, DetailedItemTooltips, GameMessages, Map, MessageOfTheDay, QuestLog, WelcomeHint, WelcomeIslandTitle |
| `Condition_FTUE_Possess_Recipe` | HandCrafting |
| `Condition_FTUE_SpeakTo_Guide` | MysteryBoxShop, RepairItem |
| `Condition_FTUE_MeetExplorerTeam` | GuildUI |
| `Condition_FTUE_Boost_Reward_Complete` | GlobalShop |
| `Condition_FTUE_BlueprintComplete` | BlueprintStudio, UGC_Blueprints |
| `Condition_FTUE_SpeakTo_SettlerLeader01` | UGC_CommunityIslands_FTUE |
| `Condition_FTUE_UGCIsland_Complete` | IslandPublishing, Sigils, UGC_CommunityIslands |
| `Condition_FTUE_UGCIsland_And_FTUEAdventure_Complete` | DestroyItem, DiscardItem, DismantleItem, JumpToLocation |
| `Condition_FTUE_Unlock_Buildoff` | GameQueue, GameQueue_SettlerPVP |
| `Condition_FTUE_ConvertHomeIslandLootFountainsToStorage` | HomeIslandStorageChests (unlock action `Convert_Loot_Fountains_To_Storage`) |
| `Condition_FTUECOFL_SpeakTo_HomeIslandVendor_Complete` | ProfileUI_Islands |
| `Condition_FTUEADVENTURE_Complete_Adventure_Invisible` | BonusAdventures, ContentRotationAdventures, Groups |
| `Condition_FTUEADVENTURE_Complete_Return_Conversation` | DailyAdventures |
| `Condition_CombatMoves_Step1_Complete` | ChargeBar |
| `Condition_Earn_XP` | XPBar |
| `Condition_Harvest_HardCurrency` | HardCurrencyIcon |
| `Condition_Harvest_FactionCurrency` | FactionMarkIcon |
| `Condition_AtLeastOneMastery_QC_Complete` | GameQueue_EndGame |

**Emulator.** The FTUE is not implemented, so every player gets all features at once
(`SkySaga.Data.FeatureUnlocks`, used by the game server's `clientfeatureunlockcomponent` and by
the profile's `featureUnlock`). This is an emulator choice.

## HUD visibility

An open HUD screen does not draw anything until two conditions hold.

### 1. "HUD shown" is set

ScreenManager `+0xEE5`. `FUN_00792310` recomputes it as:

```
ScreenManager+0xD98 != 0  &&  !(ScreenManager+0xEBC & 0x80)
```

`+0xEBC` is the OR of every open screen's flag word (`widget+0x114`). Bit 4 is cursor mode; bit 7
is set by full-screen menus such as the pause menu. When the flag drops, `+0xE9C` records the
frame number. Every change calls vtable slot 24 (`+0x60`) on each open screen; for the HUD that
is `FUN_008C54E0`.

### 2. The feature is unlocked

`FUN_008C64D0` runs from slot 24, from OnOpen and from the `FeatureUnlockData` handler
(`FUN_008C6620`).

| HUD element | Offset | Needs |
|---|---|---|
| hotbar | `hud+0x2CA` | HUD shown, frame past `+0xE9C + 1`, feature Hotbar |
| hotkeys strip | `hud+0x1BD` | feature Hotkeys |
| charge bar | `hud+0x2C5` | feature ChargeBar (cached on OnOpen, `FUN_008C4CB0`) |
| health bar | `hud+0x2C6` | feature HealthBar (cached on OnOpen) |

## Screen manager

`[ModeGlobal + 0x103C]`, an object of 0xEEC bytes (constructor `FUN_00781DA0`).

- Screen instances: `mgr + 0x18 + id * 4`, ids 0 to 0x7C.
- Open-screen bitmask: `mgr + 0xECC + (id >> 3)`, bit `id & 7`.
- `FUN_00777A00(id)`: is the screen open.
- `FUN_00785770(id)`: the instance if open, otherwise 0.
- Base widget vtable: slot 3 OnOpen, slot 4 OnClose, slot 5 Tick, slot 17 SetOpenArgs.

Main HUD screen ids: `0x02` ui_hud_v3a, `0x0D` ui_inventory_v3, `0x44` ui_minimap_v3,
`0x55` ui_hud_questTracker_v3a, `0x5A` ui_xpBar_v3, `0x5C` ui_hud_reticule.

### Opening a screen

`FUN_00785820(id, …)` opens a screen. It calls the screen's `Enter` (vtable `+0x44`). When
`Enter` returns false, the screen stays closed and the client sends nothing to the server.

The base screen constructor is `FUN_009A45E0(mgr, nameHash, id, type, priority, …)`. It stores
the id at `+0x11C`, the type at `+0x120` and the priority at `+0x124`. The screen sees the local
player at `+0x80`, and the entity it was opened for at `+0x90`.

### HUD menu buttons

The HUD constructor (`FUN_008C3FE0`) creates one button per menu screen. Each button has a
feature id (the unlock it needs) and a screen id:

| Button | Feature | Screen |
|---|---:|---:|
| rucksack | 0 | 0x0D |
| vault | 1 | 0x69 |
| crafting | 3 | 0x0A |
| photo | 6 | 0x32 |
| social | 0x0D | 0x3D |
| group | 0x12 | 0x60 |
| guilds | 0x15 | 0x4C |
| quests | 0x2A | 0x5F |
| destinationSelection | 0x2B | 0x47 |
| globalshop | 0x2E | 0x64 |
| profile | 0x39 | 0x3C |
| options | 0x3E | 0x3F |

The button callback (`FUN_008C6690`, or `FUN_008C6700` for the global shop) closes the screen if
it is already open. Otherwise it opens it. The global shop button passes the local player as the
entity it was opened for.

### What V, B and C need from the server

| Key | Screen | `Enter` | Needs |
|---|---|---|---|
| V | Vault (0x69) | | Player `vaultinventoryentity` set to the id of a `VaultInventory` entity |
| B | Global Shop (0x64) | `FUN_00930770` | the entity it was opened for has a `ShopComponent` whose `shoplist` has at least one shop |
| C | Profile (0x3C) | `FUN_00922020` | the player's `OwnerComponent` `owner` UUID (see below) |

When any of these is missing, pressing the key does nothing.

### Profile contents come from the web API

The Profile tab (`FUN_00A062D0` on open, `FUN_00A06C00` each frame) draws nothing until the
client's character cache holds a record for the owner UUID (`FUN_009EF770`). The cache is filled
by `POST /api/social-graph/character/profile/batch` (`FUN_009F7F40`), request body
`{"requester": <own uuid>, "recipients": [<uuid>, ...]}`.

The response parser (`FUN_00716DA0`) takes the `result` node. For this call it must be an array
with one record per recipient. Each record is read by `FUN_009EA270`:

- `characterOnlineData`: `characterUuid`, `characterName`, `currentWorld`, `currentWorldBiome`,
  `currentWorldAdventure`, `currentWorldSingleton`, `instanceUuid`, `playerMaterialCRC`,
  `sigilList`, `playerAppearance`, `FACTION`, `featureUnlock`, `guildName`, `guildUuid`,
  `guildRank`, `masteryKey`, `masteryValue`, `groupUuid`, `groupLock`, `worldOwnerUuid`,
  `worldOwnerType`. These are read only when no entity in the world has that owner UUID.
- `counts`: `follows`, `followedBy`, `friends` (integers).
- `accountCreated`: Unix time in seconds, shown as "Hero Since".
- `systemCharacter`.

For another player's profile, `FUN_009EF1F0` also sends
`POST /api/social-graph/character/relationship/info` (`FUN_00972940`), body
`{"character": <own uuid>, "relationships": [<uuid>, ...]}`; it is skipped when the list is empty.
Both requests count down one pending counter of the profile entry (`+0x220`). The profile
handler (`FUN_009F1E60`) and the relationship handler (`FUN_009F20E0`) each need `result` to be
an array whose items parse; otherwise the entry is marked failed and the screen keeps the `%s`
placeholders. The screen is filled only after both answers arrived.

Each relationship item (`FUN_009EB330` → `FUN_009EDFE0`) is either an array
`[uuid, b1, …, b9]` or an object with these keys (`FUN_009ED6F0`), in the same order:

| Key | Type |
|---|---|
| character | UUID string |
| blocked, blockedBy | boolean |
| follows, followedBy | boolean |
| requesterCanBuildOnPlayersWorld, playerCanBuildOnRequesterWorld | boolean |
| Friend | boolean |
| incomingFriendRequest, outgoingFriendRequest | boolean |

The emulator answers both from SkySaga.Auth: the profile from the character and its account
(`accountCreated` is the account's creation time, `counts` from the social tables). Relationship
flags come from the social tables described in [Social Graph](Social-Graph). The two build flags
are true when that player's island allows everyone to build.

The client must also know its own character UUID. It reads it from `result.uuid` of
`GET /api/persistent-record/characters/_active` (`FUN_007CE240`). Without it `requester` is empty
and the profile stays filled with `%s` placeholders.

The owner UUID that the game server sends must equal the web character UUID. The client matches
the two.
