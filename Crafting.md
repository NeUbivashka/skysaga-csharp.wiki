# Crafting

Alpha 10 (client 36731). Recipes, the crafting queue, collecting crafted items and crafting XP.
Tested in game: hand crafting (Animal_Meat, Tool_Explorer_Generic_Pickaxe_1) and crafting at a
`Crafting_Device` (Wood).

## Recipe data

GeoData `Recipes` (823) and `RecipeVariants` (6747). In a running client the recipe table
(`[0x01487BCC]+0x1F04`, count at `+0x1F08`) has 824 entries and the variant table (`+0x1EF8`,
count at `+0x1EFC`) 6748: both start with a null entry 0, so wire index = GeoData `Index` + 1.
Recipe entry `+0x0C` holds that index.

- `CraftingDevice`: the entity the recipe needs. 774 recipes use `Crafting_Device`, 23
  `Hand_Crafting` (no device, crafted from the inventory or at any device), 24 `Keystone_Oven`,
  one `Keystone_Oven_Damaged`, one `Fireworks_Device`.
- `MaterialInputs` (Primary, Secondary, Tertiary, Quaternary) and `ExtraInputs`: resource and
  quantity per input.
- `Output`: resource and quantity.
- `ExecutionTimeInSeconds` is 0 for every recipe in 36731.
- `MakeAvailableToNewPlayers`: 26 recipes.

The crafting window lists only the recipes in the player's recipe book; with an empty book it
shows "No Recipes Found".

## Player components

The crafting queue belongs to the **player**, not to the device. Devices carry
`devicecraftingcomponent`, which has no synced parameters.

### recipebookcomponent

Reader `FUN_00C4D5D0`, bindings vtable `0x01346564`. Binding order from `FUN_00E0A840`.

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | recipelist | count ranged max 1000 (10 bits), at 1000 a bit and a full-width u32 count (`FUN_00C4D9C0`); per entry the recipe wire index ranged by the recipe table (10 bits, `FUN_00C4C820`), then the known variants: count ranged max 0x1E (5 bits) with the same escape, each a variant wire index ranged by the variant table (13 bits) (`FUN_00C4D760`) |
| 1 | numberofrecipescrollsused | ranged max 1000 (10 bits, `FUN_00BEE6B0`) |

The book holds variants, not only recipes: a recipe scroll or the LearnRecipeVariant award of a job
challenge adds one variant (see [Items that teach something](Items#items-that-teach-something)). A
new character gets every variant of the starting recipes. The server refuses to craft a variant that
is not in the book. It saves a recipe name when all variants are known, otherwise the variant names
(`characters.known_recipes`). Learning `Build_Hanging_Meat_A_Ultimate` from a scroll, the recipe
showing in Hand Crafting and crafting it are seen in the client.

### clientcraftingcomponent

Reader `FUN_00C03BD0`, bindings vtable `0x01341CE4`. Binding order from `FUN_00A9B050`.

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | craftingslots | count ranged max 12 (4 bits), at 12 a bit and a full-width u32 count; then the slots (`FUN_00C03F70`) |
| 1 | maxcraftingslots | ranged max 12 (4 bits, `FUN_00C03230`). `Entities.json` default 1 |

A crafting slot (`FUN_00C04230`, 0x90 bytes in the client):

| Field | Bits | Encoding |
|---|---:|---|
| recipe variant | 13 | variant wire index; 0 = empty slot (`FUN_00C04430`, `FUN_00C033C0`) |
| colour scheme | 32 | full-width u32, index into the variant's `ColourSchemes` |
| start time | 64 | full-width u64, milliseconds since 1970 (the client clock, `FUN_00B400E0`) |
| unknown | 1 or 129 | [UUID](Packet-Format#uuids) |
| unknown | 1 or 129 | UUID |
| unknown | varies | string (presence bit, then a bit: 0 = 8-bit length, 1 = length ranged 0xFF00 + 0xFF) |
| unknown | 2 | two bits |
| inputs | varies | count ranged max 6 (3 bits) with the same escape; per input an [item reference](Items#item-reference) then a full-width u32 quantity (`FUN_00C03D60`, `FUN_00C04130`) |
| quantity | 10 | ranged max 999: items in the slot |
| ready quantity | 10 | ranged max 999 |

The client computes the end time as start time + the recipe's execution time (`FUN_00D0FEF0`).
Component state (`FUN_00C02BA0`): 0 when every slot is empty, 1 while some slot's end time is in
the future, 2 when done. In state 2 the client collects by itself: for each slot with a recipe
and a non-zero ready quantity it sends [CollectCraftedItemInSlot](Client-RPCs#55-collectcraftediteminslot)
with both bits set (`FUN_009521C0`). It may send it more than once before the slot list changes.

After [QueueRecipeOnEntity](Client-RPCs#54-queuerecipeonentity) the client waits (component
`+0xD8`) until `craftingslots` changes or [CraftingFailed](Server-RPCs#56-craftingfailed)
arrives.

## Recipe variant and colour scheme

The recipe in RPC 54 and in a slot is a variant wire index plus a u32. `FUN_00C38FC0` accepts it
when the u32 is below the number of the variant's `ColourSchemes` entries (variant `+0x34`, 8
bytes each), or when the variant's `+0x1C` is 2. Variants without `ColourSchemes` (`_Ultimate`,
`_RANDOM`, `_CURRENTPALETTE`) were sent with 0.

## Output item

`FUN_00BAB6C0` builds the result: the output resource, quantity `Output.Quantity`, and one material
per output `MaterialCategories` slot (Primary..Quaternary) that has a category: the first material
of the input at the same index. Inputs beyond the client's input list add nothing.

Wood from oak logs comes out as oak Wood; the pickaxe recipe (inputs pickaxe, log) gives
`Tool_Explorer_Generic_Pickaxe_1` with both materials.

The repeat count in RPC 54 multiplies the input quantities (`FUN_00C3B840`).

## Crafting XP

`GlobalConstantsCrafting.ResourceValueToXP` (36731: BaseXP 5, ValueStepPowerTenForBaseXP 2,
OutputXPMin 1, OutputXPMax 100). The client's formula (`FUN_00DE9CF0`), with V the output
resource's `TotalValue` (resource `+0xD4`) and Q the recipe's `Output.Quantity`:

```
per item = trunc(BaseXP * 2 ^ max(log10(V / 10 ^ ValueStepPowerTenForBaseXP), 1) / Q)
per item = clamp(per item, OutputXPMin, OutputXPMax)
XP       = per item * number of items
```

Wood (V 4), Animal_Meat (V 70) and the level 1 pickaxe (V 13) give 10 XP each. The emulator
awards it to the HUD job with [XPGained](Jobs-and-XP#xpgained-91) when the item is collected. The
bar moves but no number appears: the client shows the number only for job challenge XP.

## Other crafting RPCs

### 83 CraftingNotification

Server to client. Reader `FUN_007EF830`, handler `FUN_007D2E50`.

| Field | Bits | Encoding |
|---|---:|---|
| notification | 1 or 33 | `CRCValueBase<uint>`: presence bit, full-width u32 (`FUN_007EA4B0`) |
| unknown | 32 | full-width u32 |
| item | varies | item reference then a full-width u32, as a slot input (`FUN_00C04130`) |
| item | varies | [item reference](Items#item-reference) |

The handler posts a UI event (`FUN_007DE490`) that nothing in 36731 listens to. The emulator does
not send it.

### 84 CraftedItem

Server to client. Reader `FUN_007EF0C0`, handler `FUN_007D2F80`: two full-width u32 entities. The
handler fires entity event 0x84 on each (once if they are the same). The emulator does not send
it.
