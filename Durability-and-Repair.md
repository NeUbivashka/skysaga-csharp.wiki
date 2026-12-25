# Durability and Repair

568 items have `RequiresDurability` in GeoData. They are created as `DurableInventoryItem` or
`MaterialDurableInventoryItem` and carry [clientdurabilitycomponent](Items#clientdurabilitycomponent).

## Maximum

The maximum is the `Health` stat of the item's PhysicalProperties after the Health changes of its
`PerkEntries` (`Perk_ArmourTier_0` × 0.8, `_2` × 2, `_3` × 3, `_4` × 3.5). `Data/Durability.txt`,
written by `Tools/maps/make_geo_tables.py`.

| Item | Maximum |
|---|---:|
| Heavy, medium, light armour, tier 1, each piece | 1800, 1600, 1400 |
| Heavy armour, tier 4 | 6300 |
| Two-handed hammer, sword, dagger | 10000, 7500, 6000 |
| Bow, shield | 3000, 1500 |
| Tier 2 pickaxes | 100000 |

## Wear

The client never lowers durability itself; it only shows what the server syncs. GeoData has one
number about wear: `GlobalConstants.Combat.MaxWeaponDurabilityDamage` = 20.

| Event | Loss | Source |
|---|---|---|
| Weapon hits an entity | the damage done, at most 20 | the cap is GeoData, using the damage is an emulator choice |
| Tool hits a voxel | 1 | the [volume build tool](Volume-Build-Tool) compares the durability with the number of hits (`FUN_00A7E310`) |
| Player is hit by a creature | the damage taken, split evenly over the unbroken worn armour pieces, rounded up | emulator choice |

Shields and hits by falling or magma do not wear anything yet.

## Broken items

At 0 the item stays where it is. The client treats a broken item as absent (`FUN_00BFCDF0`
returns no item when `FUN_00CBE8C0` says broken), marks it red in the hand slot, does not attack
with it and shows "Your item is completely broken! Repair it or swap it for something else." for
hands and worn armour (`FUN_00B27BB0`). A second message warns about low durability. The server
gives a broken item no weapon or armour level and does not dig with it.

## Repairing

The window belongs to `HUB_NPC_RepairShop` (Bhavi the Vigorous), interaction page `NPCRepair` in
`GlobalConstantsInteractableDevices`. The client opens it on its own. The item is dragged into the
slot, or right-clicked in the inventory; the client computes and shows the price and sends
[RepairItem](Client-RPCs#279-repairitem) after a confirmation.

### Price

`FUN_00C062C0(cost list)` returns the coins and fills the list of items. The server must compute
the same.

1. `missing` = 1 − durability / maximum (float). Nothing to pay when it is 0.
2. Take the recipe whose output is the item. Its inputs, in the order Primary, Secondary,
   Tertiary, Quaternary, extra inputs, including the `CreationOnly` ones, form a list of
   (item, quantity). An item without a recipe (203 of the 568) cannot be repaired.
3. `total` = sum of the quantities. `n` = ceil(total × missing),
   `r` = ceil(total × `Crafting.RepairItemCountReductionFactor`), the factor is 0.1.
   If r < n, n = n − r. Then n is at least 1 and at most `total`.
4. `seed` = CRC-32 of the recipe name. Repeat n times: `seed = seed * 0x343FD + 0x269EC3`,
   `index = ((seed >> 16) & 0x7FFF) % list length`; take one unit of that entry, and remove the
   entry from the list when its quantity reaches 0 (the later ones move up).
5. A unit whose resource has the tag `BiomeDrop` or `TemperingPowder` is paid in kind. Any other
   unit costs its `TotalValue` × `RepairMultiplier` coins. The multiplier is not in GeoData; the
   client's default is 4 (`GlobalConstantsEconomy` +0x30).

The price is therefore the same every time for the same item and durability.

Example, seen in the client and paid on the server: `Weapon_Forest_Royalist_Sword_1` at 40%:
total 16, n = 10 − 2 = 8, price 232 coins, 2 `BiomeDrop_Forest_A` and 2 `Catalyst_Metal_Weapon`.

### Server

`Packets/RepairItem.cs`, `RepairCost.cs`, `Data/ItemValues.txt`. The price is taken from the wallet
and the inventory, the durability is set to the maximum, job challenges with the action `Repair`
advance and `Grinder_Repair` gives XP. If the player cannot pay, nothing happens.

## Saving

`inventory_items.durability` holds the value of a worn item and is null for an intact one. Dropped
items and items in chests keep their durability too.

## Test commands

`!wear <armour set>` puts on four pieces, `!wearout <percent>` sets the durability of everything the
player carries.
