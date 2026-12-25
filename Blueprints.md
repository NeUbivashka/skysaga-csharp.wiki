# Blueprints

A player builds something in a private **Blueprint Draft** (the studio, a map of its own with unlimited
resources), submits it, and it goes on sale in the blueprint shop. A buyer gets a **Blueprint
Projector**, places it at home, feeds it with materials and the building appears. The author collects
a commission for every sale.

**Status in the emulator:** implemented, from the scroll to the commission. The formats were read in the
36731 client and GeoData and checked with two real clients, see [Tests](#tests). What is a conclusion and
not something read directly is marked *(inferred)*. What the server decides on its own is listed in
[Emulator decisions](#emulator-decisions).

| Code | What it does |
|---|---|
| `BlueprintRules`, `Data/BlueprintRules.json` | constants, prices, keep list and tags, made by `Tools/maps/make_blueprint_rules.py` |
| `Data/BlueprintStudio.json.gz` | the studio map, made by `Tools/maps/make_blueprint_studio.py` |
| `BlueprintStudios` | drafts, 112-118, validation |
| `BlueprintCapture`, `BlueprintGeometry` | reads the building out of the studio, packs and turns positions |
| `BlueprintShop` | 123-131 |
| `BlueprintProject`, `BlueprintConstruction` | the projector and 119-122 |
| `BlueprintStore`, `BlueprintsApi` | database and HTTP |

Tables: `blueprint_drafts` (one per studio world), `blueprints` (a submitted building with its source
data), `blueprint_projectors` (one per projector item, with the delivered materials), `blueprint_likes`.

## Data

### GlobalConstantsBlueprints

| Path | Value |
|---|---|
| `Construction.BlockingVoxelDisplayType` | `Stone_Red` |
| `Construction.ConstructorAreaBlueprint` | `BlueprintConstructorArea` |
| `Construction.PurchaseMarkupMultiplier` | 5.0 |
| `Shop.BlueprintConstructorItemSpec` | `BlueprintConstructor` |
| `Shop.BlueprintSoftToHardCurrencyConversion` | 0.004167 |
| `Shop.BlueprintStudioItemSpec` | `BlueprintStudioCreator` teaching `MapSpec_BlueprintStudio` |
| `Studio.MaximumStudios` | 10 |
| `Studio.Commission.RetailMultiplier` | 0.05 |
| `Studio.RetailCost` | `BaseValue` 1000, `PropMultiplier` 0.2, `SizeMultiplier` 0.1, `VoxelMultiplier` 0.5 |
| `Studio.Validation.MaximumPropCount` | 1500 |
| `Studio.Validation.MaximumRetailCost` | 80000 |
| `Studio.Validation.MinVoxelsOrProps` | 3 props or 10 voxels |

`BlueprintCommissionCollectionAmount` is 25.

### Prices

| Price | Currency | Formula |
|---|---|---|
| Retail | Coins (Knots) | 1000 + 0.5 x value of the blocks + 0.2 x value of the props + 0.1 x volume *(inferred)* |
| Retail in hard currency | hard currency | round(retail x 0.004167) (`FUN_00d8f720`) |
| Commission per sale | Coins | 0.05 x retail |
| Submission | `CrafterCurrency` (Marks) (`FUN_007aeb40`, `FUN_00c29660`) | 1 % of the retail price, an emulator decision |
| One row at the projector | Coins | round(`TotalValue` x 5) x missing amount (`FUN_00bca730`) |
| Complete at once | hard currency | see below |

The server sends retail, commission and submission price finished (`blueprintcost*` below), so the client
does not show how the four `RetailCost` numbers are combined. The value of an item is its `TotalValue`,
the volume is that of the bounding box.

**Complete at once** (`FUN_00bca980`), the client computes it itself and the server must get the same
number:

    knots = floor(sum of (missing x item TotalValue) + 0.5) x 5
          + sum of the recipe TotalValue of every prop recipe the player does not know
    price = round(knots x 0.004167)

* All props of the blueprint count for the recipes, also the ones already delivered. Every recipe counts
  once. Blocks do not count.
* The recipe of a prop is the last recipe whose output is this item (`FUN_00ba5b60`). "Knows" is
  `FUN_00c4bdc0`. The recipe's `TotalValue` is at +0x20.
* Checked in game: the button showed 31 and 32, and exactly this was charged.

### Items and entities

| Name | Resource index | What it is |
|---|---|---|
| `BlueprintConstructor` | 419 | the projector, item entity `BlueprintConstructorInventoryItem`, placed by `Create_Device`, allowed anywhere except adventures and blueprints |
| `BlueprintConstructor_ftue` | 421 | the projector of the tutorial |
| `BlueprintCreator` | 422 | the device inside the studio, not an item |
| `BlueprintStudioCreator` | 423 | the consumable scroll "Blank Blueprint", action `CreateBlueprintStudio` (76) |

`BlueprintConstructorComponentData`: `BlueprintConstructor` allows partial completion and buying
ingredients, `BlueprintConstructor_ftue` allows neither. `BlueprintDataStoreComponentData` has one row,
`BlueprintConstructor_ftue` with `GuaranteedWorldIdentifier` `ProgressionTreeBlueprints`.

`BlueprintDeviceList` holds three devices: `LogicNetwork_Input_Manual_Switch`,
`LogicNetwork_Output_3DLetters_A`, `LogicNetwork_Input_WallSwitch_Tudor`.

There are 21 `BlueprintTags` with the texts `BLUEPRINT_SEARCHTAG_*`. They are sent as the CRC of the
name.

### The studio map

`MapSpec_BlueprintStudio`: biome Forest, adventure `BlueprintStudio_Adventure` (51), size
`BlueprintStudio_10x5x10`, time `BlueprintDay`. The map is 320 x 160 x 320 (map size id 4), the buildable volume is
(136, 80, 143) to (183, 160, 186), the maximum not included. `GameMode_BlueprintStudio`:

- The inventory is backed up and taken away on entering. Clothing and a keep list stay.
- `Tool_Explorer_Generic_Pickaxe_2` is added.
- Players can create devices but not damage them. Respawn takes 10 s.

The server therefore does not save the inventory of a player in a studio. It keeps the one from before
and gives it back on leaving. The hotbar is treated the same way. New items from the shop go to the mail while the player is
in a studio.

The materials come from the stock chests ("temporary stock of materials"). They have an owner and are not loot
fountains: `islootfountain` must be 0, otherwise the client does not open them as a chest.

Blocks and devices outside the buildable volume are refused, also when they are only partly outside. The
client draws the bounding box of the building by itself.

`BlueprintCreator` is owner only, needs `canEditMap` and allows one user at a time. It has two link
voxels, (0, 0, 0) and (0, 1, 0), of type 39. A friend with build permission sees the device but cannot
open it.

### Unlocking

`Condition_FTUE_BlueprintComplete` (challenge `FTUEBLUEPRINT_AnswerCall`) unlocks the HUD entries
BlueprintStudio and UGC_Blueprints, see [Feature Unlocks and HUD](Feature-Unlocks-and-HUD). Selling
needs the permission `game.default.blueprint.publish`. Challenges 1043 `Grinder_BlueprintCompleted` and
1044 `Grinder_BlueprintSold` count the results. The challenge with the `CurrencySinkType`
`BlueprintSubmission` counts the Marks spent on submissions.

The window of the vendor (`HUB_NPC_BlueprintShop`, window 0x4B `BlueprintShop`) is locked until
`Condition_FTUE_BlueprintShopUnlock`: `FTUEBLUEPRINT_AnswerCall` completed or
`FTUEBLUEPRINT_SpeakTo_BlueprintTrader` active. The same condition unlocks the Blueprint Browser in the
Atlas.

## In the interface

* **Vendor:** only one offer, "Take for free: Blueprint Draft", which sends 123.
* **Atlas, Blueprint Browser:** the tabs Community, My Blueprints and Blueprint Studios. Sorting is
  `hotness`, `likes` or `price`. The own blueprint is shown as "Free".
* **My Blueprints:** "Sales until next reward: n / 25", Claim (130) and "Remove & Edit" (126). After the
  last one the client opens Blueprint Studios.
* **Blueprint Studios:** one card per draft. "Edit private" is the travel button. The checkbox "Friends can
  edit" sets the build permission of the draft world, see
  [Friends can edit](Island-Publishing#friends-can-edit). Inside a studio its own card says "Currently
  unavailable".
* **Projector:** one row per material. With `AllowGenericProps` the prop rows show "?" for the colour and
  accept any.

## Synchronised parameters

### BlueprintCreator (device in the studio)

| Parameter | Index | Parameter | Index |
|---|---|---|---|
| allowgenericprops | 0 | blueprintnumpropvoxels | 13 |
| blueprintboundingboxmax | 3 | blueprintnumvoxels | 14 |
| blueprintboundingboxmin | 4 | blueprintnumvoxeltypes | 15 |
| blueprintboundingboxvalid | 5 | blueprintorigin | 16 |
| blueprintcostcommission | 6 | blueprintphotouuidlist | 17 |
| blueprintcostretail | 7 | blueprintsubmissionfailurecount | 18 |
| blueprintcostsubmission | 8 | blueprinttaglist | 19 |
| blueprintdestructionfailurecount | 9 | blueprintuuid | 20 |
| blueprintname | 10 | buildableboundsmax | 21, default 183, 160, 186 |
| blueprintnumprops | 11 | buildableboundsmin | 22, default 136, 80, 143 |
| blueprintnumproptypes | 12 | failuretype | 28 |

The counters, the bounding box and the prices are server values. The server scans the buildable volume
again after a change, at most twice a second.

| Parameter | Encoding |
|---|---|
| blueprintname | string |
| blueprintphotouuidlist, blueprinttaglist | as fields 13 and 14 of the [metadata](#metadata-fun_007e8430) |
| allowgenericprops, blueprintboundingboxvalid | 1 bit |
| blueprintnum* | ranged, max 0x8000 (16 bits) |
| blueprintboundingboxmin, -max, blueprintorigin | x 12 bits + 0x400, y 9 bits + 0xE0, z 12 bits + 0x400 |
| blueprintcost* | u32 |
| blueprintuuid | optional UUID, set once the draft is submitted |
| *failurecount | u32 |
| buildableboundsmin, -max | x 11 bits, y 8 bits, z 11 bits (max 0x400, 0xE0, 0x400) |
| failuretype | ranged, max 3 (2 bits) |

The size is max - min, so the maximum is one past the last voxel. The origin is
((maxX - minX) / 2 + minX, minY, minZ - 1) (`FUN_00ccf7f0`), the voxel where the projector will stand.

A failed submit or discard is reported by raising `blueprintsubmissionfailurecount` or
`blueprintdestructionfailurecount`. The window (`FUN_0088d2a0`) then shows:

| Event | Text |
|---|---|
| submission failed, `failuretype` 2 | `BLUEPRINT_CONTAINS_PROFANITY` |
| submission failed, any other value | `BLUEPRINT_CREATION_SUBMIT_FAILED` |
| destruction failed | `BLUEPRINT_CREATION_DESTROY_FAILED` |

### Projector and its item

| Parameter | BlueprintConstructor | BlueprintConstructorInventoryItem |
|---|---|---|
| blueprintareaentity | 2 | - |
| blueprintassigneddata | 3 | 2 |
| blueprintconstructorcomponentdata | 4 | - |
| blueprintdatastorecomponentdata | 5 | 3 |
| blueprintmetadata | 6 | 4 |
| blueprintsourcedata | 7 | 5 |
| blueprintuuid | 8 | 6 |
| placementdatastate | not read here | 13 |

`BlueprintConstructorArea` has `areaempty` 0, `position` 1, `yawdegrees` 2. The player has
`blueprintstudiocount` 13.

| Parameter | Encoding |
|---|---|
| blueprintareaentity | u32, entity id of the `BlueprintConstructorArea` |
| blueprintassigneddata | escaped count, max 0x200 (10 bits). Each: item spec, required and delivered amount, each ranged max 0x8000 (16 bits) |
| blueprintconstructorcomponentdata | table row, `blueprintconstructor` |
| blueprintmetadata, blueprintsourcedata | see [Common formats](#common-formats) |
| blueprintuuid | optional UUID |
| placementdatastate | ranged, max 7 (3 bits), reader `FUN_00a93990` |
| areaempty | 1 bit |

The material list has the blocks first, in the order of the source data, then the props. In memory an
entry is 0x4C bytes: required amount, delivered amount, item spec. The projector is full when both amounts
are equal in every entry (`FUN_00bca5e0`).

`placementdatastate` (`FUN_00cc6510`): 6 is ready. 0, 3 and 4 show `BLUEPRINT_CONSTRUCTION_ITEM_NOT_READY`,
1 shows `BLUEPRINT_CONSTRUCTION_FAILED_DOWNLOAD`, 2 and 5 show `BLUEPRINT_CONTSRUCTION_UNABLE_TO_PLACE`
(spelled so in the client). The server always sends 6.

`areaempty` 0 makes the box red and disables Complete. The server counts blocks, devices and players in
the area.

**The projector in the hand.** The item spec of the equipped item and of the hotbar must carry the
blueprint UUID as its *detail*, see [Item reference](Items#item-reference). Without it the client empties
the hand after every synchronisation: no preview, no placing.

The projector can be placed anywhere except on adventures and in studios (`FUN_00e15930`).

## Common formats

"Escaped count, max N" is a ranged number with maximum N. When it equals N, one bit follows, and when
that bit is 1, the real count follows as u32.

### Metadata (`FUN_007e8430`)

| # | Field | Encoding |
|---|---|---|
| 1 | CreationName | string |
| 2 | UIDisplayName | string |
| 3 | AuthorName | string |
| 4 | BlueprintUUID | optional UUID |
| 5 | AuthorUUID | optional UUID |
| 6 | VoxelTypeCount | ranged, max 0x200 (10 bits) |
| 7 | PropTypeCount | ranged, max 0x200 (10 bits) |
| 8 | VoxelCount | ranged, max 0x8000 (16 bits) |
| 9 | PropCount | ranged, max 0x8000 (16 bits) |
| 10 | BoundSize | x 11 bits, y 8 bits, z 11 bits (max 0x400, 0xE0, 0x400) |
| 11 | Origin | x 12 bits - 0x400, y 9 bits - 0xE0, z 12 bits - 0x400 |
| 12 | AllowGenericProps | 1 bit |
| 13 | PhotoUUIDs | escaped count, max 5 (3 bits); each an optional UUID |
| 14 | Tags | escaped count, max 3 (2 bits); each 1 bit present + u32 CRC |
| 15 | Likes | u32 |
| 16 | RetailCost | u32 |
| 17 | SubmissionCost | u32 |
| 18 | CommissionAmount | u32 |
| 19 | TotalSales | u32 |
| 20 | UnclaimedSales | u32 |
| 21 | CreationTime | u32 |
| 22 | FakeData | 1 bit |

The names are the ones the client writes into its own log (`FUN_00804820`).

A string is 1 bit present, 1 bit long form, then the length (8 bits, or 16 bits + 0xFF in the long
form) and the bytes (`FUN_007ea530`).

### Source data (`FUN_007e8380`)

| Part | Encoding |
|---|---|
| Voxels | escaped count, max 0x200 (10 bits). Each: voxel type 8 bits, then a list of positions: escaped count, max 0x8000 (16 bits), each a u32 |
| Props | escaped count, max 0x200 (10 bits). Each: item spec, then a list of placements: escaped count, max 0x8000 (16 bits), each a u32, a number with maximum 4 (3 bits) and a number with maximum 7 (3 bits) |
| HasMapEntities | 1 bit |

**Position:** `((dimZ * y + z) * dimX + x) & 0x3FFFFFF | mapSize << 26`, relative to the minimum of the
bounding box. The map size of a studio is 4, so dimX and dimZ are 320.

| Map size id | Dimensions |
|---|---|
| 0 | 192, 128, 192 |
| 1 | 192, 96, 192 |
| 2 | 64, 64, 64 |
| 3 | 384, 256, 384 |
| 4 | 320, 160, 320 |

**Prop placement:** the position, the direction (0 = -X, 1 = +Z, 2 = +X, 3 = -Z, 4 = none) and the face of
the wall it hangs on (6 = none).

**What gets into the data** (`FUN_00ccf7f0`): blocks except the reserved types 0xFD to 0xFF, and props
whose whole voxel box is inside the buildable volume.

**Turning** (`FUN_00d2e540`, `FUN_00cc5260`): world = projector + R(p) - R(origin). The projector looks at
the player, the building stands behind it. With d as the direction from the projector to the building:

| d | x' | z' |
|---|---|---|
| +Z | x | z |
| +X | z | -x |
| -Z | -x | -z |
| -X | -z | x |

All four were built in game and matched the preview.

**Item spec** (`FUN_007e9440`): the [item reference](Items#item-reference).

## RPCs

### In the studio, client -> server

The first field is always the entity id of the BlueprintCreator, u32.

| Ordinal | Id | Name | Fields after the entity id | Sender |
|---|---|---|---|---|
| 112 | `F6` | CreationSetName | string | `FUN_007af760` |
| 113 | `F7` | CreationSetPhotoUUIDs | photo list as in the metadata | `FUN_007afb40` |
| 114 | `F8` | CreationSetTags | tag list as in the metadata | `FUN_007aff20` |
| 115 | `F9` | CreationSetAllowGenericProps | 1 bit | `FUN_007af360` |
| 116 | `FA` | CreationDestroy | u32 entity id, the player *(inferred)* | `FUN_007aef40` |
| 117 | `FB` | CreationSubmit | u32 entity id, the player *(inferred)* | `FUN_007b0300` |

Before 116 and 117 the client sets a flag (`+0xE5`, `+0xE4`) and does not send the same request again
while it is set. If the server refuses, it must raise the failure counter, otherwise the window waits.

**After 117** the server takes the Marks, stores the blueprint, sets `blueprintuuid`, sends the mail with a
copy and 118, and sends everybody in the studio home after 4 seconds. The draft is locked and its studio
does not count towards the limit of 10 any more.

**After 116** everybody goes home at once, and the world is deleted when it is unloaded.

### 118 SubmissionNotification

Server -> client, `FC`: string, the blueprint name. Shows `BLUEPRINT_SUBMISSION_NOTIFICATION`.

### At the projector, client -> server

| Ordinal | Id | Name | Fields | Sender |
|---|---|---|---|---|
| 119 | `FD` | ConstructionConsumeDroppedItems | u32 projector, u32 inventory entity, slot ranged max 0xF9 (8 bits), amount, material row ranged max 0x200 (10 bits) | `FUN_0088b410` |
| 120 | `FE` | ConstructionPurchaseRemainingItems | u32 projector, u32 player *(inferred)*, material row (10 bits) | `FUN_0088b900` |
| 121 | `FF 00` | ConstructionCompleteWithHardCurrency | u32 projector, u32 player *(inferred)* | `FUN_0088aff0` |
| 122 | `FF 01` | ConstructionComplete | u32 projector | `FUN_0088ac50` |

`amount` in 119 is 1 bit: 0 is followed by 7 bits (up to 0x40), 1 by the 32 bits of the number in
**little-endian** byte order (`FUN_00857520`), see [Item amounts](Client-RPCs#item-amounts).

What the client checks before 119 (`FUN_00bca680`), and the server must check too: the row exists, less
is delivered than required, the item matches the spec of the row. The accepted amount is
`min(dropped, required - delivered)`.

Before 120 the client asks for confirmation with the amount and the price in Knots
(`BLUEPRINT_CONSTRUCTION_CONFIRM_PURCHASE`). 122 on a projector that is not full is a partial
completion, only for data rows that allow it. It asks "Your Blueprint is only partially built, completing
now will place the Blueprint down as is."

The client's check of a row before 120 (`FUN_00bca730`): 0 invalid, 1 too many, 2 not purchasable, 3 ok.

On completion the projector and its area entity disappear, then the blocks and props appear. A partial
build places as many blocks and props of each row as were delivered, in the order of the source data. A
prop keeps the colour that was delivered.

An unfinished projector can be picked up. The delivered materials stay with the item, because they belong
to its row in `blueprint_projectors`.

### In the shop

| Ordinal | Id | Name | Direction | Fields |
|---|---|---|---|---|
| 123 | `FF 02` | ShopPurchaseStudioScroll | C -> S | none |
| 124 | `FF 03` | ShopPurchaseBlueprint | C -> S | optional UUID, 1 bit, pay with hard currency *(inferred)* |
| 125 | `FF 04` | ShopPurchaseFailed | S -> C | optional UUID, metadata, 1 bit not enough funds |
| 126 | `FF 05` | ShopRevoke | C -> S | optional UUID |
| 127 | `FF 06` | RevokeResult | S -> C | optional UUID, optional UUID, metadata |
| 128 | `FF 07` | RequestSourceData | C -> S | optional UUID |
| 129 | `FF 08` | SourceDataRequested | S -> C | optional UUID, 1 bit success, source data |
| 130 | `FF 09` | ClaimBlueprintSalesCommission | C -> S | optional UUID, u32 number of sales claimed, always 25 |
| 131 | `FF 0A` | SaleClaimResult | S -> C | optional UUID, 1 bit success, metadata, u32, u32 |

- **125:** bit 1 shows `BLUEPRINT_SHOP_PURCHASEFAIL_INSUFFICIENT_FUNDS`. Bit 0 shows
  `..._GENERALFAILURE`, or `..._INVALIDBLUEPRINT` when the check `FUN_007ba080` on the data succeeds.
- **127:** on success the client opens window 0x7A with the second UUID, the draft that the blueprint
  went back to. Otherwise it shows `BLUEPRINT_SHOP_REVOKEFAIL_UNNAMED`.
- **128, 129:** the shop card needs the source data to list the required materials.
- **131:** bit 0 shows `BLUEPRINT_SALES_REWARD_TRACK_FAILED_TO_CLAIM_COMMISSION`.

- **130, 131:** the reward for 25 sales is 25 x commission. The client replaces its metadata with the one
  from 131 (`FUN_00a1ff00`) and does not use the two u32.

There is no RPC for a successful purchase: the projector arrives in the inventory, or by mail when the
inventory is full. The own blueprint is free and is not a sale. When the player has too little money the
client itself shows "You do not have the required funds" and sends nothing.

After 126 the blueprint is no longer for sale and its draft is open again. Projectors that were already
sold keep working. A new submission of the draft gets a new blueprint UUID.

### 294 ExtraBlueprintStudioCreated

Server -> client, `FF AD`: optional UUID of the new studio. Opens window 0x7A with it. It answers the
use of the scroll `BlueprintStudioCreator` (action list 1491). With 10 drafts the client itself refuses with
`TOO_MANY_BLUEPRINT_STUDIOS_OWNED`, the server must check the limit as well.

## Validation before submitting

The client keeps a bit mask (`FUN_007aeb40`, shown by `FUN_009a8200`). The submit button works only
when it is 0. The texts are `BLUEPRINT_CREATION_VALIDATION_REQUIREMENTSFAILED_*`:

| Bit | Text | Condition |
|---|---|---|
| 0 | NONAME | no name |
| 1 | INVALIDNAME | characters that are not allowed |
| 2 | BADPHOTOS | no valid photo |
| 3 | BADTAGS | no tag |
| 4 | BOUNDSTOOSMALL | too small |
| 5 | BOUNDSTOOBIG | too big |
| 6 | BADPROPS | more than `MaximumPropCount` |
| 7 | BADPRICE | more than `MaximumRetailCost` |
| 8 | NOTENOUGHFUNDS | the player cannot pay `blueprintcostsubmission` |
| 9 | NOTENOUGHVOXELSORPROPS | below `MinVoxelsOrProps` |

Bits 6, 7 and 9 were matched to their texts by the values shown in them. After a submission the player
gets a mail with a copy of the blueprint (`BLUEPRINT_CREATION_SUBMIT_MAILED_TITLE`, `_BODY`).

## HTTP

All paths start with `/api/persistent-record`, the parameters are in `params`.

| Path | Parameters |
|---|---|
| `curatedcontent/ugcbrowserblueprintcontent/_search` | `characterId`, `first`, `pageSize`, `tagCrcs`, and for a text search `nameSearch`, `ownerNameSearch` |
| `blueprints/_like`, `blueprints/_unlike` | `blueprintId`, `characterId` |
| `blueprints/bulk/_doesLike` | `blueprintIds`, `characterId` |
| `blueprints/_submittedBy` | `fromIndex`, `pageSize`, `characterId` |

**`_search` response** (`FUN_00a190a0`): `totalHotBlueprintCount`, `hotUgcBlueprints` and `thumbnails`.
Fields of a blueprint (`FUN_00ccd660`): `ownerId`, `ownerName`, `id`, `name`, `likes`, `price`, `width`,
`height`, `depth`, `photoId`, `tagCrcs`, `creationDate`.

**`_submittedBy` response** (`FUN_00a1fbe0`): `total`, `fromIndex`, `blueprints`. Fields of a blueprint
(`FUN_00cccf30`): `creatorId`, `creatorName`, `id`, `name`, `voxelTypeCount`, `voxelCount`,
`propTypeCount`, `propCount`, `allowGenericProps`, `likes`, `listingCost`, `retailCost`, `commission`,
`sales`, `unclaimedSales`, `width`, `height`, `depth`, `photoIds`, `tagCrcs`, `originX`, `originY`,
`originZ`, `created`.

**`_doesLike` response:** `result`, an object whose keys are the liked blueprint UUIDs.

**Drafts** are in the world list `listforowner`: owner type `C`, with `blueprint` true, `submitted` and
`studioName`. The client asks for them with `submitted` false (`FUN_00968e00`). Travelling to a draft uses
travel reason 11.

## Emulator decisions

These are not in the client data:

* the way the retail price is put together, and the submission price of 1 % of it;
* everybody leaves the studio after a submission or a discard;
* a submitted draft is locked until its blueprint is revoked;
* sales that were not claimed when a blueprint is revoked are not paid;
* hotness = sales + 3 x likes of the last 7 days;
* names have at most 64 characters, there is no profanity list: `failuretype` 2 is never sent.

## Tests

Two real clients with mouse and keyboard, 2026-12-25, on a copy of the database.

| Checked | Result |
|---|---|
| Scroll, new studio, travel, stock chest, building, digging inside | ok |
| Block outside the bounds, digging the floor | refused |
| Name, tags, photo, any colour, counters and prices in the draft window | ok |
| Draft, hotbar and a projector at 62 % after a restart of the server and after travelling | kept |
| Submit, mail with the copy, submit again after a revoke | ok, new UUID |
| Discard with a friend inside | both went home, the world was deleted |
| The 11th studio | refused, the scroll is kept |
| Stranger's private studio | no entry |
| "Friends can edit": the friend builds and uses the stock | ok, the drafting device stays closed |
| Browser: search, tag filter, sort by price, preview, like, unlike | ok |
| Purchase for Coins and for hard currency, own copy for free | ok, delivered by mail with a full inventory |
| Purchase with too little money | refused by the client |
| 25 sales, claim | ok |
| Projector: preview, all four directions, pick up | ok |
| Block, device or player in the area | red, Complete disabled |
| Deliver by drag, wrong item, any colour, buy a row | ok, wrong item refused |
| Complete at 100 %, partly, for hard currency | ok, price as shown |
| Second player builds a projector that was mailed to them | ok |
| Second player sees the finished buildings | ok |

**Not tested:** the sort orders hotness and likes with several blueprints; the challenges; the timed return
home after a submission with a friend inside; putting stock back into the chest in amounts above 64;
wall-mounted props in a turned building; the tutorial projector.
