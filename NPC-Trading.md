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
opens nothing. `HUB_NPC_Trader` and `HUB_NPC_RecipeBuyerShop` need
`Condition_FTUE_SettlerFlow_Complete`, that is the job challenge
`FTUECOFL_SpeakTo_HomeIslandVendor_Intro`. For testing: `!quest FTUECOFL_SpeakTo_HomeIslandVendor_Intro`.

## Buying

The stock is `shoplist` of the vendor's `clientshopcomponent`, the same layout as the player's
global shop. With an empty list the client starts the interaction and ends it at once, without a
window. Buying sends [ShopPurchaseWithCurrency](RPC-Ordinals) with the vendor as the shop owner.

The client data has no stock lists (`InstanceShopComponentData` only names them), so the stock is
an emulator choice: `NpcShops.cs` gives `HUB_NPC_Trader` the common generic materials used by
at least ten recipes (wood, iron, cotton, pelt, bamboo, vine, bone, wax, crystal) at their
`TotalValue`, and `HUB_NPC_MysteryBoxShop` [boxes for Crafter marks](Mystery-Boxes#tao-yings-shop).
`HUB_NPC_GuildShop` (Kora) sells the four [guild island](Guilds#islands) deeds at 5000 Coins, the
`TotalValue` of their map specs, to guild leaders. The other vendors have no stock yet.

## Selling

The player drops an item on the City Treasurer's slot; the client shows the price and sends
[NPCShopSell](Client-RPCs#285-npcshopsell). The server must compute the same price
(`FUN_00C290B0`):

    price per item = TotalValue × condition × quality × SellMultiplier
    coins          = round half to even (price per item × quantity)

| Factor | Source |
|---|---|
| TotalValue | GeoData `Resources` |
| condition | floor(durability / maximum × 100) / 100, 1 without durability (`FUN_00921430`) |
| quality | maximum durability / `Health` of the PhysicalProperties, so 3.5 for tier 4 armour, 1 without durability (`FUN_00BA8FC0`) |
| SellMultiplier | `GlobalConstantsEconomy.SellMultiplier` = 0.25 |

The client can also pay in crafter, explorer or gladiator coins, divided by `KnotsPerFactionCoin`
(60). In this build every `TradeInFaction` and every resource override is `None`, so the currency
is always Coins. Recipe scrolls, sigils, emotes and island deeds use their own value fields
(`FUN_00BA91F0`, cases 1 to 9); the emulator refuses them for now.

Seen in game: 10 × `Feather` (TotalValue 20) shown and paid as 50 coins.

Items with `IsSellable` false are refused. Selling advances job challenges with the actions
`SellItem` and `EarnOrSpendCoins` (source `NPCShop`).
