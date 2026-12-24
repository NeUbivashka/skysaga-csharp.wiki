# Blueprints

A player builds something in a private **Blueprint Draft** (the studio, a map of its own with unlimited
resources), submits it, and it goes on sale in the blueprint shop. A buyer gets a **Blueprint
Projector**, places it at home, feeds it with materials and the building appears. The author collects
a commission for every sale.

**Status in the emulator:** not implemented. This page is the result of reading the 36731 client and
GeoData, nothing here was run in game. What is a conclusion and not something read directly is marked
*(inferred)*.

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

`BlueprintCommissionCollectionAmount` is 25. The client receives the finished prices from the server
(`blueprintcost*` below), so it does not show how the four `RetailCost` numbers are combined. The
formula is **not known**.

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
`BlueprintStudio_10x5x10`, time `BlueprintDay`. `GameMode_BlueprintStudio`:

- The inventory is backed up and taken away on entering. Clothing and a keep list stay.
- `Tool_Explorer_Generic_Pickaxe_2` is added.
- Players can create devices but not damage them. Respawn takes 10 s.

### Unlocking

`Condition_FTUE_BlueprintComplete` (challenge `FTUEBLUEPRINT_AnswerCall`) unlocks the HUD entries
BlueprintStudio and UGC_Blueprints, see [Feature Unlocks and HUD](Feature-Unlocks-and-HUD). Selling
needs the permission `game.default.blueprint.publish`. Challenges 1043 `Grinder_BlueprintCompleted` and
1044 `Grinder_BlueprintSold` count the results.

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

The counters, the bounding box and the prices are server values: the server has to rescan the buildable
bounds when the player builds *(inferred)*.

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

In memory an entry of the material list is 0x4C bytes: required amount, delivered amount, item spec.
The projector is full when both amounts are equal in every entry (`FUN_00bca5e0`). The bit format of
`blueprintassigneddata` and the values of `placementdatastate` were not read yet.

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

The u32 is a packed position *(inferred)*. The two small numbers of a prop look like rotation and
colour or face *(inferred)*, check them before using.

**Item spec** (`FUN_007e9440`): resource index with the width of the resource table, materials (escaped
count, max 4, each 1 bit present + u32), an optional u32 (1 bit + 32), an optional UUID, and a 2-bit
selector: 0 is followed by an optional UUID, 1 by a string.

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

### 118 SubmissionNotification

Server -> client, `FC`: string, the blueprint name. Shows `BLUEPRINT_SUBMISSION_NOTIFICATION`.

### At the projector, client -> server

| Ordinal | Id | Name | Fields | Sender |
|---|---|---|---|---|
| 119 | `FD` | ConstructionConsumeDroppedItems | u32 projector, u32 inventory entity, slot ranged max 0xF9 (8 bits), amount, material row ranged max 0x200 (10 bits) | `FUN_0088b410` |
| 120 | `FE` | ConstructionPurchaseRemainingItems | u32 projector, u32 player *(inferred)*, material row (10 bits) | `FUN_0088b900` |
| 121 | `FF 00` | ConstructionCompleteWithHardCurrency | u32 projector, u32 player *(inferred)* | `FUN_0088aff0` |
| 122 | `FF 01` | ConstructionComplete | u32 projector | `FUN_0088ac50` |

`amount` in 119 is 1 bit: 0 is followed by 7 bits (up to 0x40), 1 by a full u32 (`FUN_00857520`).

What the client checks before 119 (`FUN_00bca680`), and the server must check too: the row exists, less
is delivered than required, the item matches the spec of the row. The accepted amount is
`min(dropped, required - delivered)`.

Before 120 the client asks for confirmation with the amount and the price in Knots
(`BLUEPRINT_CONSTRUCTION_CONFIRM_PURCHASE`). 122 on a projector that is not full is a partial
completion, only for data rows that allow it.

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
| 130 | `FF 09` | ClaimBlueprintSalesCommission | C -> S | optional UUID, u32 of unknown meaning (object `+0x38`) |
| 131 | `FF 0A` | SaleClaimResult | S -> C | optional UUID, 1 bit success, metadata, u32, u32 |

- **125:** bit 1 shows `BLUEPRINT_SHOP_PURCHASEFAIL_INSUFFICIENT_FUNDS`. Bit 0 shows
  `..._GENERALFAILURE`, or `..._INVALIDBLUEPRINT` when the check `FUN_007ba080` on the data succeeds.
- **127:** on success the client opens window 0x7A with the second UUID, the draft that the blueprint
  went back to. Otherwise it shows `BLUEPRINT_SHOP_REVOKEFAIL_UNNAMED`.
- **128, 129:** the shop card needs the source data to list the required materials.
- **131:** bit 0 shows `BLUEPRINT_SALES_REWARD_TRACK_FAILED_TO_CLAIM_COMMISSION`.

There is no RPC for a successful purchase: the projector simply arrives in the inventory *(inferred)*.

### 294 ExtraBlueprintStudioCreated

Server -> client, `FF AD`: optional UUID of the new studio. Opens window 0x7A with it. It answers the
use of the scroll `BlueprintStudioCreator`. With 10 drafts the client itself refuses with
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

The responses of like, unlike and doesLike were not read.

## Order of implementation

1. The studio: the scroll, a world per draft, 294, the counters on the BlueprintCreator.
2. 112-115, then validation and 117 with 118, storage of metadata and source data.
3. The HTTP search and `_submittedBy`, then 123-129.
4. The projector: placement, 119-122.
5. Sales: 130, 131, likes, the reward track of the author.

## Open questions

- The retail price formula and the submission price.
- `blueprintassigneddata`, `placementdatastate`, the other values of `failuretype`.
- The position packing and the two small numbers of a prop placement.
- The u32 of 130 and the two u32 of 131.
