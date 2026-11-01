# Resource Pickups

When a voxel is dug out, the dropped resource is a separate `Pickup` entity. The pickup flies out of the block, falls, then flies to its owner. The item reaches the inventory only after the client reports that the pickup arrived.

## Entity

The `Pickup` template has these components: `clientnodecomponent`, `clientresourcepickupcomponent`, `trackercomponent` (`trackerkey` = `resourcepickup`) and `transformcomponent` (no synced bindings).

The pickup carries its item as a separate inventory item entity (`InventoryItemEntity`). The server must send that item entity before the pickup.

## clientresourcepickupcomponent encoding

The table below lists the component fields:
- **Field** is the field index used by the reader `FUN_00C4A5C0` (bindings vtable `0x013464E8`, slot 2).
- **Offset** is where the client component stores the field.

| Field | Name | Offset | Encoding |
|---|---|---|---|
| 0 | InventoryItemEntity | 0xA4 | u32 entity id |
| 1 | OwningEntity | 0x98 | u32 entity id (`FUN_00BCCF00`) |
| 2 | CreatingEntity | 0x9C | u32 entity id |
| 3 | SourceEntity | 0xA0 | u32 entity id |
| 4 | ThrowType | 0x94 | ranged, max 7 (3 bits) |
| 5 | StartPosition | 0x64 | as the transform position: X and Z ranged 0x10000, Y ranged 0x7F80 with offset 0x3FC0, unit 1/64 |
| 6 | StartVelocity | 0x70 | 3 × ranged 0xFFC0 (16 bits) with offset 0x7FE0, unit 0.03125 |
| 7 | TargetPosition | 0x7C | as StartPosition |
| 8 | TargetVelocity | 0x88 | as StartVelocity |
| 9 | PickupEnabled | | 1 bit (template default true) |
| 10 | EditMapRequiredToPickup | | 1 bit (template default true) |

`FUN_00C4A020` builds the flight curve from StartPosition, StartVelocity, TargetPosition and TargetVelocity.

## Client behaviour

**Creation (`FUN_0098B1C0`)**
- If StartPosition is zero, the pickup is placed at TargetPosition and is on the ground at once.
- Otherwise it is thrown along the curve.
- ThrowType 6 is a special case that attaches the pickup to the SourceEntity.
- The sound is `Play_pickup_created` when there is no owner, and `Play_pickup_fly_to_player` when there is one.
- If CreatingEntity exists, event 0x47 fires on the pickup.

**OwningEntity change (`FUN_0098BAC0`)**
- A non-zero owner sets flag 2. Unless the pickup is still mid-throw, it starts flying to the owner (`FUN_0098BE30`).
- A zero owner drops the pickup back to resting.

**Update (`FUN_0098B540`), driven by the state at `+0xE0`**

| State | What happens |
|---|---|
| 0, on the ground | Without an owner: if the item's auto-collect style allows it, the client finds the nearest player in range (`FUN_00C49540`). If that is the local player, it sends **AssignCollectionResourcePickup (61)** and sets flag 2. With an owner: it flies to the owner, or shows message 0xB71510B7 when it cannot be collected. |
| 1, thrown | At the end of the curve: with an owner, it flies to that owner; without one, it falls and settles (`FUN_0098C2A0`). |
| 2, landing | Plays `Play_pickup_landed`. If flag 2 is set, it sends **FinalizeCollectionResourcePickup (62)**. |
| 3, flying to the owner | On arrival, if flag 2 is set and the owner is the local player, it sends **FinalizeCollectionResourcePickup (62)** and fires event 0x46. |

**Auto-collect style (`FUN_00BA5C40`)**
- The style is the resource's `AutoCollectStyleOverride` when set.
- Otherwise it is a per-object-type default from the table at `0x013382E8`: 1, 0, 0, 0, 0, 3, ...
- The client only claims an unowned pickup when the style is 3, or 2 with a non-zero ThrowType.
- Voxel resources use 0, so for voxel pickups the server must set OwningEntity itself.

## RPCs

| RPC | Direction | Payload |
|---|---|---|
| AssignCollectionResourcePickup (61) | client → server | pickup entity id, u32 |
| FinalizeCollectionResourcePickup (62) | client → server | pickup entity id, u32 |

The client has no handlers for these two RPCs: the server never sends them.

## Emulator flow

1. A voxel breaks. The server creates the item entity and a `Pickup` entity, and sends both:
   - OwningEntity is the digger;
   - StartPosition is the voxel centre;
   - TargetPosition is just above the ground under the voxel.
2. The client throws the pickup out of the block and flies it to the digger. On arrival it sends 62.
3. On 62 from the owner, the server either adds the count to a matching stack and removes the item entity, or puts the item entity into a free slot. If the inventory is full, it clears OwningEntity instead. Then it removes the pickup.
4. On 61, the server sets OwningEntity to the sender if the pickup has no owner.

The original server's throw velocities and ThrowType for dug voxels are unknown. The emulator uses an upward velocity of 4 with a small random sideways scatter, and ThrowType 0.

### No room in the inventory

The client decides on its own whether a pickup flies to its owner: `FUN_00C49630` has to return 2, and
it reads the player's inventory through `FUN_00C3C330`, which looks for a stack with room or an empty
slot. Without room, a thrown pickup with an owner stays at the end of its curve, in the air, and no
62 comes. It starts to fly once the check passes. Seen in game: a backpack with slot 50 just filled, then two
`Mushroom` pickups hanging above the ground while `CrystalGem` still stacked.

**Emulator choice:** `ResourcePickups.Spawn` gives the pickup no owner when the player has neither a free
backpack slot nor a stack with room (`HasRoom`), so it falls and settles. Pressing interact on it sends
`ResourcePickupAction`, the server assigns the owner, and the 62 that follows either collects it or, still
without room, clears the owner again. Tested in game with a full backpack: it falls, and interact gives
`not collected, inventory full`. Collecting after freeing a slot has not been tested. What the original
server did is not known. Which drops should fly at once and which should stay on the ground has not been
reviewed across all drop sources.

## Creature loot

**What GeoData contains**
- `LootTables` (640 entries): each entry has a SpawnPercentage chance and a Quantity. Each of the Quantity rolls goes to a nested `LootList` or `LootTable`. Entries carry filters (biome, world type, and others).
- `LootLists` (665 entries): either `AddAllValidItems`, or one entry picked by weighted `Frequency`. Each entry is an ItemSpec plus a Quantity.

**Per-species tables**
- Tables such as `Base_Skitterling_LootTable`, `Base_Sheep_LootTable` and `Base_Chicken_LootTable` exist.
- Their entries are filtered to the `EndGame` world type.
- Nothing in the client data (GeoData, Entities) references them. The creature → loot table link belonged to server-only entity components, which were never shipped.

**Emulator behaviour (a guess, not confirmed)**
- The emulator picks `Base_<token>_LootTable` from the first token of the entity name that matches a table name.
- Each drop is thrown from the corpse as an unowned pickup and rests on the ground.

**Meat material**
- Loot list entries give each material slot a `MaterialOrDefault` type. `MeatLoot` gives `Animal_Meat_Raw` the type `Entity`: the material comes from the creature. Without it the item falls back to its default, `Lamb_Meat`, and shows as Raw Lamb Meat.
- The client's loot component (`FUN_00C95360`) lists `LootTables`, `InventoryLootTables`, `AddInventoryLoot`, `OnlyAddInventoryLootOnce`, `MeatMaterialName` and `IgnoreRecipe`. Creature types in `Entities.json` carry no loot component, so each creature's `MeatMaterialName` is not in the client data.
- The emulator (a guess) picks the `Meat` category material named after the species: `Chicken_Meat`, `Wolf_Meat`, `Beetle_Meat`, with Sheep → `Lamb_Meat` and Boar → `Pig_Meat`.

**Picking up (Alpha 10)**
- Pressing interact on a resting pickup sends [ExecuteEntityAction](RPC-Ordinals) (`D7`): full-width u32 acting entity, full-width u32 target entity, then an optional u32 action CRC, here `ResourcePickupAction` (`0x88BBE4AE`). The server sets the pickup's owner to the player, and the client then sends FinalizeCollectionResourcePickup.

## Beta 1 (38328)

**Auto-collect style**
- The style comes from `FUN_00CA33C0`: the item's override, or the per-ObjectType default table at `0x014FBA80` (1, 0, 0, 0, 0, 3, ...).
- The style names in the beta data are None, OnPickupCreated, OnPickupNearby and OnNonDiscardedPickupNearby.
- As in Alpha 10, an unowned pickup on the ground is claimed automatically only for style 3, or style 2 with a non-zero ThrowType (`FUN_00D537C0`).

**Collecting by hand**
- Interacting with a resting pickup runs the `GlobalConstantsUI.InteractionActions.OnResourcePickup` list (action `ResourcePickup`). The client sends it as [RunActionList](Client-RPCs#29-runactionlist) with the pickup as the target entity.
- The ids of the interaction lists, read from the running client:

| Id | List | Action |
|---|---|---|
| 27499 | OnResourcePickup | ResourcePickup |
| 27500 | OnEntityPickup | Pickup |
| 27501 | OnInteract | Interact |

**Emulator flow**
- Creature loot is spawned without an owner, so it rests on the ground.
- On RunActionList 27499, the server sets the pickup's OwningEntity to the player. The client then flies the pickup to the player and sends FinalizeCollectionResourcePickup (ordinal 67).

**Loot tables**
- Beta has no `Base_Chicken_LootTable`.
- `Base_Bird_LootTable` holds a 60% raw meat and a 60% feather entry.
- The emulator uses it for chickens and penguins, and `Base_Fennec_LootTable` for fennec foxes. This mapping is a guess, like the rest of the creature-to-table link.
