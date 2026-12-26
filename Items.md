# Items

## Item table

The client keeps every item resource in one table at `[0x01487BCC] + 0x1F28`, with the count at
`+0x1F2C`. In build 36731 the count is **1810**: a null entry 0 followed by the 1809 GeoData
`Resources` in their original order. Each entry holds the name CRC at `+0x8` and the index at
`+0xC`.

On the wire an item is always this **index** (GeoData `Resources` index + 1), never its name CRC.
As a ranged index into 1810 entries it takes **11 bits**. Index 0 means "no item". An unknown name
mapped to 0 shows as an empty placeholder in the inventory.

The server reads the resource order from `Data/Resources.txt` (class `ItemTable`).

Sending a 32-bit name CRC where the client expects the index trips the client's FTL index assert
at `0x00BA8306`.

## Item reference

`InventoryItemRef`, client reader `FUN_007E9440`, client writer `FUN_0085A490`. Used in the
hotbar, the equipped items, crafting slots and several RPCs.

| Field | Bits | Encoding |
|---|---:|---|
| kind | 11 | item table index |
| materials: count | 3 | escaped count, escape 4 (`FUN_007E6140`) |
| materials: each | 1 or 33 | optional u32: material name CRC, as in `materialcompositioncomponent` |
| taught item | 1 or 33 | optional u32: `inventoryitemcomponent.teachitemcrc` of the item |
| item uuid | 1 or 129 | [UUID](Packet-Format#uuids) |
| detail kind | 2 | ranged max 2 |
| detail | varies | kind 0: UUID; kind 1: string; kind 2: nothing |

The client builds the detail in `FUN_00C059E0`. The first one that the item has is used:

| Item has | Detail |
|---|---|
| BlueprintDataStoreComponent | the [blueprint](Blueprints#projector-and-its-item) UUID |
| PhotoComponent | the photo UUID (`FUN_00C08E00`) |
| [MysteryCraftingPropertiesComponent](Fireworks) | its reference, UUID or string (`FUN_00B2FB60`) |
| HomeIslandReferenceComponent | the island UUID (`FUN_0093DFD0`) |

After every change of the equipped items the client compares kind, materials, taught item, item UUID and
detail with its inventory entity (`FUN_00BFEFD0`, `FUN_00796FF0`, `FUN_00798F70`). If one of them differs
it empties the hand. The server fills in the detail of a blueprint. A crafted
firework stays in the hand and can be thrown. Photos in the hand were **not tested**.

An empty reference (kind 0, no materials, nothing optional, detail kind 0 with no UUID) is
**19 bits**. A reference to an item by its UUID, with detail kind 0 and no detail UUID, is
**147 bits**.

An item with a UUID is matched to its inventory item by the UUID, which must therefore stay the same across
sessions. The server saves it with the inventory. A stack without a UUID is matched by kind, materials,
taught item and detail: blocks without one stay in the hand and on the hotbar (seen in the client).

The taught item must match too. For a recipe scroll the client writes its `teachitemcrc` here in
UISettingsSetHotbarSlotItemSpec (18). If the equipped or hotbar reference comes back without it,
the scroll in hand is not linked to its inventory entity: its action runs, but
EntityPerformedAbility reports the player as the item. Seen in the client before and after the fix.

The material list must match the item's `materialcompositioncomponent`. With an empty list a
material-based item in hand is not linked to its inventory entity: its actions run without an
item (EntityPerformedAbility reports the player entity as the item), block placement stalls for
about a second, tools fall back to a melee swing or the leg action (`kick`), and a placement
preview can crash with "Force crash: Null GeoRef" at `0x00A3C15E`.

## Inventory item slot

`inventoryitemcomponent.inventoryslotdata`, type `inventorydefinition::ItemSlot`. Field names come
from the reflection registration `FUN_00E02D10`; the binary reader is `FUN_00C08300`.

| Field | Bits | Encoding |
|---|---:|---|
| ResourceNameCRC | 11 | item table index (`FUN_007D8110`). Despite the name, **not a CRC** |
| Amount | 8 or 33 | 1 "large" bit; then 32 bits if set, otherwise ranged max 0x40 (7 bits) (`FUN_00C07960`) |
| IsUnlimited | 1 | |
| LosableAmount | 8 or 33 | as Amount |
| CraftRandomSeed | 17 | ranged max 0x10000 (`FUN_00C078D0`) |
| UUID | 1 or 129 | `FUN_007EA3B0` |

A normal stack of up to 64 items with a UUID is 11 + 8 + 1 + 8 + 17 + 129 = **174 bits**.

The client keeps the slot as a 0x20-byte record (`FUN_00C08300` writes it): +0x00 UUID (16 bytes),
+0x10 CraftRandomSeed, +0x14 Amount, +0x18 LosableAmount, +0x1C item index (u16), +0x1E
IsUnlimited (bit 0). In the item entity the record starts at +0x34, so the amount is at +0x48 and
the item index at +0x50.

## Currency

`Coins`, `SkySagaHardCurrency`, `CrafterCurrency`, `ExplorerCurrency` and `GladiatorCurrency` are
resources of ObjectType Currency, whose `OnCollectedByPlayerActions` is `GainCurrency`. They go to
`clientwalletcomponent.walletcurrency`, never to an inventory slot, also when the inventory is full.
The server does this for every way an item reaches the player: loot of a job challenge (659
challenges can pay currency), pickups, taking from a letter, and moving out of a chest
(`InventoryItems.CollectCurrency`). Challenge loot and letters are seen in the client; pickups and
chests are not tested.

## Matching an item spec

Costs (adventure entry, see [Worlds and Travel](Worlds-and-Travel#entry-cost)) are counted with
`FUN_00C3CE10`, which tests each inventory item with `FUN_00C06030`:

1. The item index must equal the spec's resource.
2. For material slots 0 to 3, the item's material (`materialcompositioncomponent`, via
   `FUN_0083F320`; none when the item has no such component or the list is shorter) and the
   spec's material are turned into material indices (`FUN_0089DBC0`, none is 0) and must be equal.
3. `FUN_00C059E0` then builds a full spec from the item (`FUN_00C07E20` → `FUN_00BA6210`): the
   resource, the 16-byte UUID from the slot record, the four material CRCs, the teach item, and
   the dword at item +0x54. `FUN_00796FF0` or `FUN_00798F70` compares it with the cost's spec
   field by field: resource, material list (`FUN_00BD9930`), the +0x40 dword, the four UUID dwords
   (+0x18 to +0x24), and the teach item (`FUN_00797970`).

A spec built from GeoData has no UUID, so **an item with a UUID never matches a cost**. The ingredients of a
[coloured recipe](Crafting) are compared in the same way: with a UUID on the Stone in the inventory the client shows
"Blue Stone Block" as missing, and the item can never be crafted.

Emulator (`ItemIdentity.HasUuid`): only an item that can be equipped **and** has a stack limit of 1 gets a UUID. Everything
that stacks, and the 444 resources with `IsEquippableItem: false` (`Data/Unequippable.txt`, written by
`Tools/maps/make_unequippable.py`), has none, also when it is loaded from an old save. No recipe in 36731 uses an
equippable ingredient with stack limit 1. The slot of the stack in each hand is saved with the character, because the
reference alone cannot tell two equal stacks apart.

## Player inventory

The Player lists its inventory items in `inventoryentitylist` (sync 81): an escaped count with
escape 0xF9 (8 bits), then one full-width u32 entity id per slot. Each id is an entity carrying
an `inventoryitemcomponent`. `maxinventoryslots` (sync 114) is ranged max 0xF0 (8 bits).

RPCs that point into the inventory (for example
[RequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem)) use the position in this
list as the slot number.

## Inventory item entity types

The entity type of an inventory item decides which components it has. Picking the wrong one
leaves those components at their defaults.

| Entity type | Adds | Use for |
|---|---|---|
| `BasicInventoryItem` | inventory item, perks, tags | everything else |
| `DurableInventoryItem` | + `clientdurabilitycomponent` | items with `RequiresDurability` in GeoData |
| `MaterialBasedInventoryItem` | + `materialcompositioncomponent` | items with `MaterialCategories` |
| `MaterialDurableInventoryItem` | both | both |

### Items with their own entity type

GeoData `Resources[].EntityBlueprint` names the entity type of an item **in an inventory**. It is
not the entity that the item places in the world, see
[Placing a device](Devices-and-Interaction#placing-a-device). The emulator follows it for all 308
inventory items that set it, from `Data/ItemEntities.txt` (`Tools/maps/make_item_entities.py`, one
line per item: name, entity type, MysteryBoxSpecs name or `-`).

| Entity type | Items | Adds to the basic item |
|---|---:|---|
| `MysteryBox`, `MysteryBoxAlternate` | 131 | materials, prize count, time until usable |
| `LogicNetworkInventoryItem` | 123 | materials, logic node data (doors, logic devices) |
| `BasicPortalStone` | 14 | materials, `targetseed` |
| `DurablePortalStone` | 12 | materials, durability, `targetseed` |
| `PhotoMaterialBasedInventoryItem` | 8 | materials, `photouuid` |
| `TeacherInventoryItem` | 5 | nothing |
| `LogicNetworkDelayInventoryItem` | 4 | as logic, `countdowntime` |
| `HomeIslandPromoter` | 2 | `islanduuid` |
| one item each: `BlueprintConstructorInventoryItem`, `BlueprintConstructorInventoryItem_ftue`, `BlueprintStudioCreator`, `HomeIslandCreator`, `GuildIslandCreator`, `Firecracker`, `FireworkLauncherInventoryItem`, `CastingWandInventoryItem`, `LogicNetwork3DLetterInventoryItem` | 9 | see `Entities.json` |

Only the materials, durability and taught item are filled. The logic, photo, blueprint and portal
seed parameters are not.

### Items that teach something

`teachitemcrc` holds the lower-cased CRC32 of a GeoData name. Loot lists give it in
`ItemSpec.TeachItem`, with one key per kind:

| Key | Item | Entries in LootLists |
|---|---|---:|
| `RecipeVariant` | `Recipe_Teacher` | 4874 |
| `MysteryBoxSpec` | Mystery Boxes | 253 |
| `Emote` | `Emote_Teacher` | 12 |
| `PlayerSigil` | `Scroll_PlayerSigil` | 5 |
| `MapSpec` | `BlueprintStudioCreator`, `HomeIslandCreator` | 2 |
| `Adventure` | `Keystone_ChristmasBonus` | 2 |
| `Job` | `JobXPScroll` (loadouts, not loot) | 0 |

A sixth key, `Palette`, sits on 6 ordinary items and is not a taught item. The value belongs to the
stack: it is saved with inventories, chests, drops and letters (`inventory_items.teach_item`), and
only stacks with the same value merge.

568 `Recipe_Teacher` entries name a variant with `SelectRandomTier` (`<Recipe>_RANDOM`). The server
replaces it with a real variant when the item is created. **Emulator choice:** first one of the
recipe's tiers, then one variant of that tier, all with equal weight.

**Learning.** The scroll is used from the hand. The client sends 77 EntityPerformedAbility with the
scroll as the item, then 29 RunActionList with the list of the scroll's EquippedAction:

| Action list | EquippedAction | AlwaysAction category |
|---:|---|---|
| 1662 | `Learn_Emote` | `LearnEmoteAction` |
| 1671 | `Learn_Recipe` | `LearnRecipeAction` |

The server adds the variant to `recipebookcomponent.recipelist`, or the emote to
`clientemotecomponent.availableemotes`, and removes the scroll. A scroll for something already known
is not used up (emulator choice). For an emote scroll the client also sends 34 SetCurrentEmote about
10 ms before the RunActionList, so the emote must be accepted while its scroll is in use.
`numberofemotescrollsused` and `numberofrecipescrollsused` are not counted.

**An emote scroll without a valid emote crashes the client.** The tooltip (`FUN_008801B0`, case 2)
looks the emote up with `FUN_00883910`; a CRC that is 0 or not in `Emotes` writes to the bad address
0x4E0F ("Null GeoRef"). A scroll that is used up stays on the hotbar as an item reference, so its
`teachitemcrc` must be saved with the hotbar (`TeachItem` of the hotbar entry in
`characters.settings`); the inventory item is gone and cannot supply it after a restart. A saved
scroll reference with no value and no item is dropped when the character loads.

Two more scrolls run through the same RunActionList path:

| Item | Action (category) | Effect |
|---|---|---|
| `Scroll_PlayerSigil` ("Medal: Deathslayer") | `Learn_PlayerSigil` (`LearnPlayerSigilAction`) | gives the [medal](Quest-Chains#medals) whose name CRC is in `teachitemcrc` (`TeachItem.PlayerSigil`) |
| `JobXPScroll` ("Skill Scroll") | `GainJobXP` (`GainJobXPAction`, `XP` 50) | +50 XP. Only the loadout list `NPC_Scroll` holds one, so a player cannot get it in this build |

With a medal scroll for a medal the player already has, the client itself shows "You already have this Medal - but you can trade this item to
Harana in the City of Last Light". The scroll is kept, and the City Treasurer pays 500 Coins for it: `PlayerSigils[].TotalValue` (2000) x 0.25,
see [selling](NPC-Trading#selling). The client refuses the sale while the medal is still missing (`NPC_RECIPE_TRADE_IN_USABLE_SIGIL`); the emulator
does not check that again.

Nothing in the data of 36731 leads to the other two, so they are not implemented: `Learn_HomeIslandTitle` is not the action of any item, and
`Job_Challenge_Unlocker` runs `Unlock_JobChallenge` with an empty challenge and is in no loot list, shop or recipe.

Code: `Managers/Player/TeacherItems.cs`, `RecipeVariantTable.cs`, `ActionListLearnTable.cs`,
`Data/RecipeVariants.txt` (`make_recipes.py`), `Data/ActionListLearn.txt`
(`make_action_list_learn.py`). `Managers/Player/Medals.cs`. Test commands: `!give Recipe_Teacher 1 teach:<recipe variant>`,
`!give Scroll_PlayerSigil 1 teach:<sigil>`.

### Mystery Boxes and item validity

Opening a box, its prizes and its shop: [Mystery Boxes](Mystery-Boxes).

A Mystery Box must carry the name CRC of its `MysteryBoxSpecs` entry in
`inventoryitemcomponent.teachitemcrc` (presence bit, then a full-width u32; reader `FUN_007E7D10`
through case 4 of `FUN_00C08060`). The spec is the entry whose `MysteryBoxResource` is the item.
130 of the 131 boxes have one; `Quest_Item_Unique_Treasure_Amber` has none.

`FUN_00C07170` tests whether an item is valid, and `FUN_00C3B4E0` clears every cell of a newly
received inventory whose item is not:

| Item | Valid when |
|---|---|
| Mystery Box | `teachitemcrc` is a `MysteryBoxSpecs` name |
| Teacher item (first kind of `FUN_00BA57C0`) | `teachitemcrc` is a `RecipeVariants` name whose recipe can be taught |
| Any other item | the item index is not 0 |

### clientdurabilitycomponent

Reader `FUN_00CBF020` (bindings vtable `0x0135333C`).

| Parameter | Encoding |
|---|---|
| durability | 1 "large" bit; then 32 bits if set, otherwise ranged max 0x7FFFF (19 bits) (`FUN_00CBEE30`) |
| durabilitymax | as durability |
| indestructible | 1 bit |
| showonui | 1 bit |
| lifetimedata | not decoded (`FUN_00BD6CA0`) |

Without it the durability is 0. The maximum is the `Health` stat of the item's
`PhysicalProperties` (sword 7500, dagger 6000, Explorer helmet 1600). The server generates
`Data/Durability.txt` from GeoData: 568 items.

### materialcompositioncomponent

Reader `FUN_00CDBED0` → `FUN_00CDC230` (bindings vtable `0x0135507C`).

| Field | Bits | Encoding |
|---|---:|---|
| count | 3 | escaped count, escape 4 |
| per material | 1 or 33 | optional u32: the material name's CRC (for example `Metal_Grey`) |

Without materials the item model renders purple. Each `MaterialCategories` slot
(Primary, Secondary, Tertiary, Quaternary) gets its `DefaultMaterial`, or the category's
material with `IsDefaultForCategory` (Metal_Grey, Fabric_White, Stone_Blue, Wood_Brown, ...).

Equipped and hotbar [item references](#item-reference) must carry the same material list.

### Placed devices

A device in the world, such as the Airship, takes its model materials from the
`inventoryitemspec` binding of `clientpickupcomponent` (reader `FUN_00BFB630`, case 0), an
[item reference](#item-reference) with the item's kind and material list. Without it the airship is
drawn with the wrong materials. The other bindings: 1 CanBePickedUp (1 bit), 2
CanPickUpPopulatedInventories (1 bit), 3 PickUpCondition.

#### Linked voxels

A device's collision is a set of voxels in the world, listed in the `voxels` parameter of
`clientvoxellinkcomponent` as `[[x, y, z], type]` offsets from the entity origin. The client
parses each entry into a 16-byte LinkedVoxel: type byte, then x, y, z ints (`FUN_00B13470`). The
component's parameter indices (`FUN_00B14C70`): 0 Voxels, 1 VoxelType, 2
CanReplaceVoxelsOfEntityID, 3 VoxelLinkParams, 4 PopulatedFromMeshData. 791 entity types have
the component.

The Airship lists 45 voxels of type 39, x and z from −1 to 1 and y from 0 to 4. Voxel 39 is
`Entity` (SharedVoxelData `Entity`): IsSolid and IsEntity true; IsRendered, IsDiggable,
IsPlaceable and CanStandOn false. The emulator writes these voxels into its chunks after the map
and saved edits load, so they arrive with the chunk data and are not saved as player edits.

#### Airship use prompt

`FUN_00897520` builds the prompt shown when the player targets the airship. If a list it
gathers is empty, the text is 0x586BB78E, "You cannot return to this Adventure if you leave!
Continue?". Otherwise the text is 0x5380C405, "This {devicename} requires the following to
{deviceinteraction}:", followed by the list. With the emulator's current world, the list shows
unrelated strings (0x59E6B46B "Adjust the music volume.", 0x74BAA021 "a tiger"), so the data it
reads is not set up yet.

## Tags: tagscomponent

Reader `FUN_00BD9A40` → `FUN_00BD9C30` (bindings vtable `0x0133BB48`). Both `taglist` and
`savedtaglist` use the same encoding:

| Field | Bits | Encoding |
|---|---:|---|
| count | 6 | escaped count, escape 0x20 |
| per tag | 1 or 33 | optional u32: the tag name's CRC, [in ascending order](Entity-Sync#taglist) |

Weapons have no `EquippedAction`; their `AbilitiesSets` hand out abilities only to an entity
tagged `Player` (all 11 ability sets in GeoData use that tag). The server gives the Player
entity that tag, and items the tags from their GeoData `TagList` (`Data/ItemTags.txt`, 971
items). Verified in client memory: the player's tag component holds `0xCDE4B742` ("Player").
