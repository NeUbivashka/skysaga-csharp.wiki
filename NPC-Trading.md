# NPC Trading

`GlobalConstantsInteractableDevices` maps each vendor entity to a window. The client opens the
window itself after `InteractAction`; the server only has to provide the entity, its shop list and
the handlers.

| Window (`UIPageType`) | Entities | What the player does |
|---|---|---|
| `NPCShop` | 17, for example `HUB_NPC_Trader`, `HUB_NPC_FoodShop`, `NPC_Travelling_Vendor` | buys |
| `RecipeTradeIn` | `HUB_NPC_RecipeBuyerShop` ("City Treasurer") | sells any sellable item |
| `NPCRepair` | `HUB_NPC_RepairShop` | [repairs](Durability-and-Repair) |
| `NPCMysteryBox` | `HUB_NPC_MysteryBoxShop` | opens and sells [Mystery Boxes](Mystery-Boxes) |
| `BlueprintShop` | `HUB_NPC_BlueprintShop` | takes a free [Blueprint Draft](Blueprints#in-the-interface) |

## Locked vendors

A vendor whose `NarrativeLists` entry has an unmet `UnlockCondition` speaks its locked line and
opens nothing. The conditions name job challenges that must be complete:

| Vendor (`HUB_NPC_…`) | Challenge |
|---|---|
| Beastmaster, FurnitureRecipeShop, PropSeller, IslandDeedShop | `FTUECOFL_Enter_HomeIsland` |
| CrafterShop | `FTUECraft_SpeakTo_CrafterShop_03` |
| ExplorerShop | `Explorer_Tut_Learn_Combat_Moves_04` |
| FabricShop, Trader, RecipeBuyerShop | `FTUECOFL_SpeakTo_HomeIslandVendor_Intro` |
| FoodShop | `Condition_FTUE_Food_NPC_Unlocked`: the food tutorial quest is active or complete |
| InteractivePropSeller | `FTUECOFL_Camera_04_PhotographKentigern` |
| MysteryBoxShop | `FTUE_GetTreasureAmber_01` |
| GuildShop | the player leads a guild |
| Travelling Vendor (`NPC_…`) | the player has an active quest from this vendor |
| KeystoneShop, RareItemShop | none |

`GladiatorShop` has no such list in the data and opens without a condition. For testing,
`!quest <challenge>` completes one.

## Shop component

`clientshopcomponent.shoplist` is a list of shops. A vendor has one. The player entity has two:
index 0 is the global shop (key B), index 1 holds the [keystone conversion](#keystone-crafting).
With an empty list the client starts the interaction and ends it at once, without a window.

A shop is a list of items and a u64 refresh time. An item (client struct 0x138 bytes, reader
`FUN_00A05710`):

| Offset | Name | Meaning |
|---|---|---|
| +0x00 | SaleReductionPercentage | draws the "25% OFF!" ribbon |
| +0x04 | CostList | the price |
| +0x50 | AlternateCostList | a second price, a second buy button |
| +0x9C | PreSaleCostList | the price before the sale |
| +0xE8 | ItemPlusAmountSpec | item reference and quantity |
| +0x130 | ShopItemCRC | key of the purchase limit, optional |
| +0x134 bit 0 | ExpensiveItem | the client asks for confirmation |
| +0x134 bit 1 | PromotedItem | the large tile |

- A cost list may hold currencies and ordinary items. The window shows two costs of a list
  (`FUN_009BECA0`), the check is `FUN_00CDEAD0`.
- A cost item without a material accepts any material (`FUN_00BA63D0`, `FUN_00BAAAE0`).
- The refresh time is in RakNet clock milliseconds, like `PremiumExpiryTime`. The window always
  shows "Shop content refreshes in"; time 0 is shown as "00seconds", so send the real time for
  every shop.
- `GlobalConstantsUI.Shops.PurchasePromptValueThreshold` is 1000. The emulator sets ExpensiveItem
  when an item costs 1000 Coins or more.

### Purchase limits

`clientshopitemrestrictioncomponent.shopitemrestrictionlist` of the player holds the limits
(writer `FUN_00CDE200`). The count is an escaped list count with an 8 bit escape. Per entry:

| Field | Bits | Encoding |
|---|---:|---|
| shop item CRC | 1 + 32 | optional u32, equals ShopItemCRC |
| deadline | 64 | u64, RakNet clock in milliseconds |
| premium limit | 7 | ranged max 0x7F |
| normal limit | 7 | ranged max 0x7F |
| bought | 7 | ranged max 0x7F |

`FUN_00CDD370`: after the deadline the entry is ignored. No entry means "Unlimited Stock".
Otherwise the item shows limit minus bought as "In stock", and "Out of stock!" at 0.

## Buying

The purchase flow is `FUN_00A04030`. It sends
[ShopPurchaseWithCurrency](Client-RPCs#283-shoppurchasewithcurrency). The server checks the offer,
the limit and the balance, takes the costs, gives the items and saves the bought amount. When the
inventory is full the items go to the [mailbox](Mail) and
the client gets ShopItemsSentToMailbox, which shows "Your inventory is full. We have posted these
items to you."

### Keystone Crafting

The button "Get More +" of the inventory opens the window `ui_currencyConverter_mmo` (screen 0x59,
constructor `FUN_0089F480`, tick `FUN_0089F770`). It uses shop 1 of the local player and needs a
limit entry with a deadline in the future; its text is "5 / 5 daily chances to craft remaining".
The player drags a stack of `Keystone_Fragment` onto the slot, which starts empty at 0/5. "Craft 1
Keystone" and "Craft Max" (`FUN_008A08D0`) send
[ShopPurchaseWithInventoryItem](Client-RPCs#284-shoppurchasewithinventoryitem) with that slot. After the last
chance the window counts down to the deadline.

### Stock

The client data has no stock lists (`InstanceShopComponentData` only names them), so all stock is
an emulator choice. `Tools/maps/make_shops.py` writes `Data/Shops.json`; `ShopTable.cs` reads it.
Prices are `TotalValue`, divided by `KnotsPerFactionCoin` (60) for marks and Gladiator currency and
by `KnotsPerSkySagaHardCurrency` (240) for Keystones, rounded up. "Daily n of m" changes at
midnight UTC and is the same for all players.

| Shop | Stock | Currency |
|---|---|---|
| Trader | 9 common materials | Coins |
| FabricShop | cotton and wool in 13 colours | Coins |
| FoodShop | 10 foods | Coins |
| FurnitureRecipeShop | daily 10 of 317 recipe scrolls | Coins |
| CrafterShop | daily 10 of 84 designs | Crafter marks |
| PropSeller | daily 12 of 404 pieces of furniture | Coins |
| InteractivePropSeller | 44 logic devices, race timers, leaderboard | Coins |
| ExplorerShop | 21 tools and clothes | Crafter marks |
| GladiatorShop | 45 armour pieces and weapons | Gladiator currency |
| Beastmaster | 71 creature cages | Coins, some Keystones |
| KeystoneShop | 12 adventure keystones | Coins |
| RareItemShop | daily 6 of 21, 3 of each a day, 6 with premium | Coins |
| MysteryBoxShop | [Mystery Boxes](Mystery-Boxes#tao-yings-shop) | Crafter marks |
| IslandDeedShop | 35 [title deeds](Home-Islands) of home islands | 5000 to 12500 Coins |
| GuildShop | the four [guild island](Guilds#islands) deeds | 5000 Coins |
| `NPC_Travelling_Vendor` | daily 6 designs; stands [in adventures](Adventure-NPC-Quests), his shop opens after his quest | Crafter marks |
| Global shop | daily 6 of 27 costumes, the first with 25 % off; emote scrolls; pickaxe, torches, camp fire, apples | Keystones, emotes also Coins, basics Coins |
| Player shop 1 | one Keystone for 5 `Keystone_Fragment`, 5 a day, 10 with premium | fragments |

Not sold: titles (`PlayerTitleShop`, `TitleDeedShop`) and
items that need a sigil. The bought amounts are in `characters.shop_purchases`.

## Selling

The player drops an item on the City Treasurer's slot; the client shows the price and sends
[NPCShopSell](Client-RPCs#285-npcshopsell). The server must compute the same price and currency
(`FUN_00C290B0`):

    price = TotalValue × condition × quality × SellMultiplier
    if the item trades in for a faction currency and price / 60 >= 1:
        price = min(price / 60, 100), paid in the faction currency
    paid  = floor(price × quantity)

| Factor | Source |
|---|---|
| TotalValue | `Resources`; for a recipe scroll the recipe's `TotalValue`, for an emote or medal scroll the value of the emote or the `PlayerSigils` entry (`FUN_00BA91F0`) |
| condition | floor(durability / maximum × 100) / 100, 1 without durability (`FUN_00921430`) |
| quality | maximum durability / `Health` of the PhysicalProperties, so 3.5 for tier 4 armour, 1 without durability (`FUN_00BA8FC0`) |
| SellMultiplier | `GlobalConstantsEconomy.SellMultiplier` = 0.25 |
| 60 | `KnotsPerFactionCoin` |
| 100 | `MaximumFactionCoinsForTradeIn` |

The faction of a recipe scroll (`FUN_00C55590`) is the `Faction` of the job in the recipe's
`Requirements` when that job has `IsFaction`, otherwise the `Faction` of the required sigil. The
currency is `CurrencyType` of the job with the faction's name: Crafter and Explorer recipes pay
`CrafterCurrency`, Tutorial recipes pay Coins. For all other items the faction is the resource's
`TradeIn` override or `TradeInFaction` of its type. In this build both are always `None`, that is Coins.

Seen in game: a stone arrow sign design (value 2400) shows 10 marks, another design showed and paid 30 marks; 1 × `CrystalGem` (value 11)
shows and pays 2 coins; 10 × `Feather` (value 20) pays 50 coins.

Items with `IsSellable` false are refused, and so are scrolls that teach something other than a
recipe or an emote. Selling advances job challenges with the actions `SellItem` and
`EarnOrSpendCoins` (source `NPCShop`).

## Tested

In game: the windows of the eleven new vendors, the keystone window and the global shop; purchases for Coins, marks, Gladiator currency, Keystones and the alternate price; the
confirmation of expensive items; delivery by mail; the limit and its state after a new login;
Keystone Crafting with plain and Desert fragments; sales for marks and Coins.

Not tested: the change of stock at midnight with players online, premium limits, buying several at
once, Beastmaster cages for Keystones, refusals by the server (the client blocks these purchases
first). The server does not check the distance to the vendor.
