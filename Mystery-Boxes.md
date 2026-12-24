# Mystery Boxes (Treasure Amber)

Alpha 10 (client 36731). The game calls Mystery Boxes *Treasure Amber*. A box is not opened from the
inventory: the player takes it to Tao Ying (`HUB_NPC_MysteryBoxShop`), who "purifies" it, and claims
what was inside. She also sells boxes.

## Status in the emulator

| Part | State |
|---|---|
| Packet layouts, order and directions | Read from the client code |
| Rolling, saving, claiming, notifying others, Tao Ying's stock and prices | Implemented |
| Server logic, checked by a test program on the built server code: all 130 boxes opened 40 times each, repeated and wrong 165/167, full backpack, wallet prizes, mail, saving and restoring the prizes, the shop list | Passed |
| Tao Ying's window, the possible contents, *Purify*, the prize, *CLAIM*; closing the opening with Esc instead of *CLAIM* gives the prize too | Seen in the client |
| Shop: stock, prices, a purchase, a purchase with a full backpack (mailed, with the notice of 104) | Seen in the client |
| Second player: the opening above the opener's head, its end after the claim, and the chat line | Seen in the client |
| *Hide Treasure Amber chat messages*: no line while it is on, the line is back when it is off | Seen in the client |
| Server stop and lost connection during an opening: the prize is given once on the next load, the box is gone | Passed with real clients |
| Prize that does not fit: 50 single items, 2 into the backpack, 48 into one letter | Passed with real clients |
| `MysteryBox_<Biome>_4_Master` with its second prize, travel during an opening | Test program only |

## Opening, step by step

| # | Who | What |
|---|---|---|
| 1 | Client | The player interacts with Tao Ying; the client opens the window `NPCMysteryBox` by itself (page 0x41). |
| 2 | Client | The player puts a box in the slot and presses *Purify this Treasure Amber!*. The client sends 165 with the entity id of the box and waits. |
| 3 | Server | Checks the box, rolls the prizes once, saves, and sends 166 to everyone in the world, the opener included. |
| 4 | Client | Loads the model of the prize, plays the opening, waits the delay of 166, then shows the prize and the *CLAIM* button. |
| 5 | Client | On *CLAIM* it sends 167 with the same entity id. |
| 6 | Server | Removes the box, gives the prizes, and sends 168 to the other players. |

The opener's client also reports its pose with
[SetFullBodyAnimationData](#305-setfullbodyanimationdata-client--server): animation 6 when the window
opens, 4 with the box as target during the opening, 6 again after the claim, and 10 (stop) when the
window closes. The server passes it on to the other players.

Until step 6 the box entity must exist on every client: the opening runs in the
`ClientMysteryBoxComponent` **of the item entity**, not of the player, and both 166 and 168 look the
entity up. Send 168 before the `EntityRemoved` of the box.

## Packets

Ids are entity ids, 32 bits, full width. *Ranged n* is a ranged integer with maximum n.

### 165 StartOpeningMysteryBox (client → server)

Sender `FUN_0095ACB0`.

| Field | Encoding |
|---|---|
| box entity id | u32 |

### 166 MysteryBoxPrizesDetermined (server → client)

Handler `FUN_007D3DF0`, reader `FUN_007F7B40`.

| Field | Encoding |
|---|---|
| box entity id | u32 |
| prize count | ranged 8 (4 bits); the value 8 is an escape: 1 bit set, then the count as u32 |
| prizes | see below |
| delay | ranged 0x3C00 (14 bits), in 1/256 s, so at most 60 s (`FUN_007D6830`, constant `DAT_0125A69C` = 0.00390625) |
| opener entity id | u32, the player entity |

Never send an empty prize list: the component goes straight to its last state without the event the
window waits for (`FUN_0095A290`), and the window stays in "opening".

If the opener is not the local player, the handler starts the opening itself (`FUN_0095A1C0`), so
sending 166 to everyone is all that other players need.

### 167 CompleteCollectionMysteryBox (client → server)

Sender `FUN_0095A900`.

| Field | Encoding |
|---|---|
| box entity id | u32 |

### 168 MysteryBoxOpenedNotification (server → client)

Handler `FUN_007D3EA0`, reader `FUN_007F7630`. Text `MYSTERYBOX_CELEBRATION`: "{charactername}
claimed {resourcename} by purifying Treasure Amber!"

| Field | Encoding |
|---|---|
| box entity id | u32 |
| opener entity id | u32 |
| opener name | optional string |
| prize | one prize |

The client drops it when any of these is true, so the server may send it to everyone:

- its own setting *Hide Treasure Amber chat messages* (`DisableMysteryBoxNotifications`) is on;
- the opener is the local player;
- the box entity or the opener entity does not exist on this client;
- the opener's character id is in the list at +0x24 of the receiver's `ClientFriendsListComponent`
  (`FUN_00C63B70`; which list this is, is not known).

### 305 SetFullBodyAnimationData (client → server)

Sender `FUN_007C3EE0` (raw 0x131), called from `FUN_007C3CF0` whenever the animation of the local
player changes. It is not only for Mystery Boxes: every full-body animation of a window goes through
it.

| Field | Bits | Encoding |
|---|---:|---|
| animation | 4 | ranged 10; 10 = none |
| target entity | 32 | full-width u32, 0 for none |
| mode | 3 | ranged 4 |
| flag | 1 | meaning not known, always 0 so far |

Values seen:

| Animation | Target | Mode | When |
|---:|---|---:|---|
| 6 | 0 | 0 | Tao Ying's window opens |
| 4 | the box | 2 | the opening starts |
| 6 | 0 | 1 | after the claim |
| 9 | 0 | 0 | on arrival at the home island |
| 10 | 0 | 4 | stop |

`FUN_0094F4A0` applies the mode: 0 replaces the current animation, 1 queues the new one after it, 2
interrupts and remembers the old one, 3 returns to the remembered one.

The server answers nothing. It writes the same four fields, in the same order, into the synced
parameter `setanimationdata` of the player's `clientfullbodyanimationcomponent` (sync index 147,
reader `FUN_00C686D0`) and sends it to **everyone except the owner**, whose client already plays the
animation.

Example: `FF B8 40 00 00 09 F4` is animation 4, target 159, mode 2.

### Prize

Reader `FUN_007E92D0`.

| Field | Encoding |
|---|---|
| item | item reference, as in [Items](Items); materials and `teachitemcrc` must be the ones given, or the window shows another item |
| quantity | u32 |
| percent | 8 bits, default 100 (use not known) |
| CRC list | count ranged 8 with the same escape, then per entry 1 presence bit and u32 (use not known; the emulator sends none) |

The window draws only the first prize (`FUN_0091CE80`): name, icon, rarity, and the quantity from 2
up.

## In the client

### Box component

`ClientMysteryBoxComponent` (constructor `FUN_00959F30`, tick `FUN_0095A150`).

| Offset | Meaning |
|---|---|
| +0x68 | opener entity id |
| +0x6C | state: 0 idle, 1 waiting for prizes and the prize model, 2 delay running, 3 done |
| +0x70 | prizes |
| +0x11C, +0x120 | delay and elapsed time, seconds |

The state never returns to 0: one entity can be opened once. A 165 that the server refuses therefore
leaves that box waiting on the client until the entity is created again.

Entity events on the opener: 0x8C opening starts, 0x8D prize shown, 0x8E claimed (sends 167).

### Synced parameters

Bindings `FUN_00BD6AB0`.

| Parameter | Encoding | Default |
|---|---|---|
| prizecount | ranged 8 | 1 |
| timetillusabledata | 1 presence bit, then start and end time, 64 bits each (`FUN_00C71680`) | absent = usable now |

`isalternateversion` is not synced. Client data has no waiting times, so the emulator sends neither.

### Window

`NPCMysteryBox` (`FUN_0091C2B0`) has an *Open* tab (`FUN_00A02890`) and a shop tab, which is the same
purchase popup as other shops (`FUN_00A031A0`). The slot accepts an item that has the box component
and is usable (`FUN_00A029C0`, `FUN_00BD67C0`); other items are grey. The button from the empty *Open*
tab to the shop needs feature 34 `MysteryBoxShop` ([Feature Unlocks](Feature-Unlocks-and-HUD)).

Tao Ying is a [locked vendor](NPC-Trading#locked-vendors): her narrative list needs
`Condition_FTUE_Possess_TreasureAmber`, that is the job challenge `FTUE_GetTreasureAmber_01`.
For testing: `!quest FTUE_GetTreasureAmber_01`.

## Data

`MysteryBoxSpecs`, 130 entries:

| Field | Meaning |
|---|---|
| Name | goes into `teachitemcrc` of the item ([validity](Items#mystery-boxes-and-item-validity)) |
| MysteryBoxResource | the item |
| LootTable | what is inside; no table filters by biome |
| Rarity | Unknown, Common, Uncommon, Rare, Epic, Legendary |
| TotalValue | 300 to 24900, always a multiple of 300 |

There is no key, material cost, or opening time in the data. 125 tables give exactly one item; the
four `MysteryBox_<Biome>_4_Master` give one and, with 50 % chance, a second one, and `MysteryBox_Lumostone` gives all eight entries of its
list (`AddAllValidItems`), ten of each. The window shows the first. Boxes stack to 1,
so one entity is one box.

Prizes are recipes, clothing, tools, blocks, devices, currency, emotes, other boxes and a few unique
items. Recipe prizes ending in `_RANDOM` must be resolved to one recipe **before** 166, so that the
prize shown is the prize given.

The job challenge action `OpenMysteryBox` (`FTUE_GetTreasureAmber_Open`) counts boxes whose rarity is
at least `OpenMysteryBoxParams.MinimumRarity`.

## In the emulator

Code: `Managers/Player/MysteryBoxes.cs`, `MysteryBoxTable.cs`, `NpcShops.cs`, the four packet classes,
`SetFullBodyAnimationData.cs`, `ClientFullBodyAnimationComponent.cs`,
`Data/MysteryBoxes.txt` (`Tools/maps/make_mystery_boxes.py`).

**A box is used exactly once.** From 165 on, the save of the character no longer has the box and has
the prizes instead (`characters.mystery_box_prizes`, JSON list of inventory entries), written in one
transaction. The box entity stays in the live inventory until the claim, but cannot be dropped,
destroyed, sold or moved to another inventory.

| Event | Result |
|---|---|
| 167 for the open box | claim: box removed, prizes given, 168 sent, saved |
| 167 again, or for another box | ignored |
| 165 again for the open box | ignored, no new roll |
| 165 for another box | the first one is claimed, then the new one opens |
| Window closed (`MenuClosed` `NPCMysteryBox`) without 167 | claim |
| Travel to another world | claim before the character is saved |
| Disconnect or server stop | the saved prizes are put into the inventory when the character next loads |
| Backpack full | the box frees its own slot; what still does not fit goes into one mail. The letter window draws only the first six attachments, *Take all* asks for every one of them |
| Currency prize | goes to the wallet |

Emulator choices, not from client data: the delay in 166 (3 s), one 168 per prize, sending 168 only to
the opener's world, and the mail text (`SHOP_SENTTOMAILPOPUP_*`). The server does not check that the
player stands at Tao Ying.

Test command: `!amber <item>` opens a box of the player's inventory without the window, `!amber claim`
claims it. `!give MysteryBox_Wood` gives a box.

### Example

A player with entity 500 opens a `MysteryBox_Wood`, entity 812:

    165  box 812
    166  box 812, 1 prize, delay 768 (3 s), opener 500      to everyone in the world
    167  box 812                                            after CLAIM
    168  box 812, opener 500, name, the prize               to everyone else
    155  inventoryentitylist without 812, with the prize
    156  812 removed

## Tao Ying's shop

`InstanceShopComponentData` only names her, so the stock is an emulator choice, guided by the data:

- **Stock:** boxes that no loot list, reward or daily track gives out, so that she is their only
  source: seven material boxes (Wood, Stone, Metal, Fabric, Leather, Ichor, Resources),
  AnimalSpawner, Settler_Gear_2 and 3, and the Uncommon_Gear, Rare_Gear and 4_Master box of each of the
  four regions. Settler_Gear_1, which has other sources, completes its set. Left out: `Midwinter`
  (seasonal), `Lumostone` (80 logic devices for 10 marks) and the nine `Premium` boxes, whose value is the same 300 for every tier.
- **Currency:** Crafter marks, the `currency` of her `factioncomponent`.
- **Price:** `TotalValue` / 60 (`GlobalConstantsEconomy.KnotsPerFactionCoin`): 5 marks for the Wood
  box, 95 for the Forest master box.

A shop entry must carry the box's `teachitemcrc`, like the item itself. Buying uses
[ShopPurchaseWithCurrency](NPC-Trading#buying). Its flag chooses the price: 0 for the first cost list
of the entry, 1 for the second (`FUN_00A04030`). Boxes that do not fit are mailed.

The shop window shows "Shop content refreshes in: 30seconds" all the time, because the emulator
does not send a refresh time; the stock does not change.

She stands in the hub at (55, 32, 68), next to the other vendors; the position is an emulator choice.
