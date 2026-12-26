# Fireworks

A firework is the item `Firecracker`. It is made on the `Fireworks_Device`, and the two free ingredients of its recipe decide how it looks.
It can be thrown by hand or put into a firework launcher.
The device stands in the [Fireworks Factory](Quest-Chains#mischief-powder) of some adventures.

## The recipe

`Build_Firecracker` (its only variant is `Build_Firecracker_Ultimate`, wire 2774) takes `Wooden_Log`, `Cotton`, `Gunpowder` and two items with the tag
`Firework_Mystery_Crafting_Ingredient`. In the crafting window the two are called "Try different inputs". 177 resources have the tag.
`Tools/maps/make_recipes.py` writes a tagged input as `#Tag*1` in `Data/Recipes.txt`.

The inputs of the craft request ([Crafting](Crafting)) come in this order: log, cotton, powder, first free input, second free input.
The rules below call the free inputs A and B.

## Statistics

The GeoData table `MysteryCraftingComponentData` (entry `MysteryCrafting_Firecracker`) maps 11 statistics to entries of
`MysteryCraftingProperty`. The client computes them in `FUN_00D42E70` → `FUN_00DA12D0`.

| Id | Statistic | Rule |
|---:|---|---|
| 0 | ProjectileSpinFactor | lower rarity of A and B: 0.01, 0.3, 0.5, 1, 1 |
| 1 | NumOnDeathEffects, the number of bursts | value of B × 0.2, from 1 to 7 |
| 2 | OnDeathEffectColour | colour of A |
| 3 | OnDeathEffectScale | higher rarity of A and B: 0.4, 0.6, 0.8, 1, 1 |
| 4 | TrailEffectColour | colour of B |
| 5 | OnDeathEffectPattern | rarity of A: 0, 1, 2, 3, 3 |
| 6 | TrailEffectScale | rarity of A: 0.7, 0.8, 0.9, 1, 1 |
| 7 | OnDeathEffectSoundIndex | lower colour number of A and B |
| 8 | TrailEffectSoundIndex | higher colour number of A and B |
| 9 | PrimaryResourceColour | colour of A |
| 10 | SecondaryResourceColour | colour of B |

- The five rarity values are for Common, Uncommon, Rare, Epic and Legendary.
- The value of an item is the `TotalValue` of its resource (`FUN_00BA91F0`).
- The colour of an item is the primary colour of its first material (`FUN_00DA2360`). An item without a material counts as `None`, which
  the burst rule turns into White.
- Colour numbers: None 0, Black 1, Blue 2, Brown 3, Cyan 4, Green 5, Grey 6, Lime 7, Orange 8, Pink 9, Purple 10, Red 11, White 12,
  Yellow 13, PVP_Red 14, PVP_Blue 15.
- A number is `value × multiplier + addend`, clamped, times 256, without its fraction (`FUN_00DA1690`).

`Tools/maps/make_mystery_crafting.py` writes the rules, the ingredients and the material colours to `Data/MysteryCrafting.json`.

## mysterycraftingpropertiescomponent

Both `Firecracker` and `Projectile_Firework` have it. Reader `FUN_00D43C50`.

| Property | Type |
|---|---|
| mysterycraftingcomponentdata | GeoData index (`FUN_00D43600`); the template value is right, the emulator does not send it |
| mysterycraftingstatlist | count ranged 11, at 11 a flag and a u32; then the statistics (`FUN_00D43DC0`) |

One statistic (`FUN_00D43FD0`):

| Field | Type |
|---|---|
| id | ranged 11 |
| number + 0x40000 | ranged 0x80000 |
| colour | ranged 16 |

A colour statistic has the number −0x40000, a number statistic the colour 0.

When the client refers to a firework in a request it adds the detail string of the item ([Items](Items)). For this component the string is
all statistics in the order of their ids, each followed by `:` (`FUN_00D43240`, read back by `FUN_00D43060`). A colour
is written as its number.

## Launching

| | By hand | Launcher |
|---|---|---|
| action list | `Launch_Firecracker` | `Launch_Firework` |
| entity | `Firecracker` | `Projectile_Firework` |
| speed | 25 | 25 |
| direction | where the player aims | straight up, up to 20 degrees off |
| gravity | twice the normal | twice the normal |

The projectile data is `Projectile_Firecracker`: lifetime 1 s, and both the impact and the end of the lifetime kill the projectile. The client
draws trail, bursts and sounds when the entity dies, from the statistics of the projectile. So the server only has to copy the
statistics to the projectile and remove it after 1 s.

A firework without statistics (a list that was never sent) bursts white and leaves black smoke.

## The firework launcher

`Lumo_Out_FireworkLauncher_Xu`, item `FireworkLauncherInventoryItem`. Item text: it repeatedly launches a copy of any firework placed
within; alone it launches periodically; with a wire it launches only while it receives a signal.

- It is an output node with one input pin ([Logic network](Devices-and-Interaction#logic-network)).
- The window is `ui_firework_launcher_v3` (screen 0x73, `FUN_008A8360`), only for the owner. It is an ordinary inventory window: its one cell is
  slot 9 of `inventoryentitylist`, as in [other inventories](Devices-and-Interaction#inventory-size). `maxinventoryslots` is 1
  and does not count the first nine, so the list has 10 entries.
- The pause between two launches is `UseTimeActive` of `Action_FireworkLauncher_LaunchFirework`, 5 s. The firework is not used up.

In the emulator the launcher takes only a `Firecracker` and only one; the rest of the stack stays in the inventory. It launches only while a
player is in the world. The statistics are packed into the 16-byte reference of the item, so they are saved wherever an item is saved.

## Seen in the client

- Crafting with cotton of several colours and `BiomeDrop_Forest_D`. Fireworks with different ingredients do not stack.
- A red firework from the launcher: red trail and red burst, also for a second player. A plain one: white.
- Throwing by hand; the item is used up.
- Launches every 5.0 s; none for 12 s with the switch off, the next one at once when it goes on.
- Loading one of three, taking it out, storing it in a chest.
- A visitor is not offered the launcher.

Not tested: every pattern, scale and sound; a firework in a mail; the refusal by the server
when a visitor sends the request anyway.
