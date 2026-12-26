# Entity Sync

How entity state travels from the server to the client: the EntityAdd and EntitySync packets,
the sync block inside them, and the encodings of individual parameters.

## EntityAdd

RPC 153, wire id `FF 20`. Client stub `FUN_007F1140`.

| Field | Bits | Encoding |
|---|---:|---|
| type hash | 1 or 33 | optional u32 |
| entity id | 32 | |
| parent id | 1 or 33 | optional u32 |
| sync block length | 19 or 33 | escaped length, in bits |
| sync block | length | see below |

The stub copies the sync block into its own stream before applying it (`FUN_00C71550`).

## Sync block

Applied by `Entity_ApplySyncEx` (`FUN_00B43760`). It has three parts.

### 1. Dirty mask

One bit per synced parameter of the entity type, for example 169 bits for Player.

- Full 32-bit words are written **byte-reversed** (big-endian). The client reads each word and
  swaps it (`FUN_00B44AD0`).
- The tail (`count % 32` bits) is written in natural order, right-aligned. The client swaps it
  only on a big-endian host (`FUN_00EA76A0`), so never on x86. Reversing the tail as well drops
  Player parameters 160 to 168.

### 2. Parameter block length

An escaped length in bits. Leaving out its escape bit shifts every parameter by one bit.

### 3. Parameters

For each set mask bit, in sync-index order, the parameter's own encoding. There are no
separators or per-parameter lengths. One wrong width shifts every later parameter of the
entity, and the client does not report it: the values silently turn into garbage.

## Sync index and binding index

Each parameter has two numbers:

- **Sync index**: its position in the dirty mask. This is the alphabetical order of the entity
  type's parameter names in `Data/Entities.json`.
- **Binding index**: its position inside its component's reader.

The two orders differ, so always map between them by name.

On the client, an entity type's parameter table is at `type+0x44 .. type+0x48`, 0x1C bytes per
entry: `+8` component hash, `+0x10` binding index, `+0x18` sync index. `type+0x86` is the
parameter count. Components hang off `entity+0x90`. A component's bindings object is at
`component+0x20`, and its vtable slot 2 is `read(binding, stream)`.

### Server rules

- A component's `TrySync` must return `false` for every parameter it does not write. Returning
  `true` sets the mask bit with no data behind it, which shifts everything after it.
- When a component property's name differs from the sync parameter name, `SetIfChanged` must be
  given the parameter name explicitly. Otherwise a runtime change never sets its mask bit and
  never reaches the client.
- `GetSyncData` clears the marks of changed parameters. When a player enters, the pending changes must
  therefore go out to the players who are already initialised before the full entity data is built for
  the new one (`WorldInstance.SyncBeforeEntering`). Otherwise a change made in the same tick never
  reaches them. Found with the Group Play button of [Build Off](PvP-and-Game-Queues), which stayed grey
  for the leader when a member arrived. Keeping the marks with `clearDirty: false` is not a substitute
  there: every parameter of a new entity is marked, and the resulting flood of updates crashed the
  clients.
- `SKYSAGA_SYNC_TRACE=1` logs every parameter the server writes: sync index, component, name and
  width.

### taglist

The client tests creatures and devices by the tags of their `tagscomponent` (`taglist`, CRCs of the names in lowercase), not by the entity
type. 746 entity types have tags in `Data/Entities.json`, and the server must send them. Until 2026-12-26 the emulator sent an empty
list for everything but items and players; a photo quest for a creature therefore never found its subject.

**The list must be sorted by the CRC as an unsigned number, ascending.** The client looks a tag up with a binary search (`FUN_00C2BFF0`, called
from the tag test `FUN_00BD9250` through `FUN_00DF32A0`). In an unsorted list it finds some tags and misses others: a Forest bear had the tag `bear` and still was
not recognised in a photo. The same goes for `savedtaglist`.

## Player parameters

Encodings confirmed against the client readers. Item-related parameters are on [Items](Items),
equipment and settings on [Equipment and Hotbar](Equipment-and-Hotbar), the feature set on
[Feature Unlocks and HUD](Feature-Unlocks-and-HUD).

| Sync | Parameter | Client reader | Encoding |
|---:|---|---|---|
| 12 | availableplayersigillist | `FUN_00C535D0`, `FUN_00C53760` | escaped count, escape 0x100 (9 bits); per entry a sigil index (5 bits) and 2 full-width u32, see [medals](Quest-Chains#medals) |
| 28 | craftingdropslots | `FUN_00D18620` | escaped count, escape 2 (2 bits); then exactly 2 item references |
| 29 | craftingslots | `FUN_00C03F70` | see [Crafting](Crafting#clientcraftingcomponent) |
| 36 | currentsigil | `FUN_00C53190` | ranged index into the 27-entry sigil table (5 bits) |
| 78 | inputmovementdirection | `FUN_00BF46F0`, `FUN_007D6590` | 3 × 8 bits, `v * 64 + 0x40` |
| 79 | inputmovementspeed | `FUN_00BF4580` | 7 bits, `v * 8`, ranged max 0x78 |
| 81 | inventoryentitylist | `FUN_00BC7550` | escaped count, escape 0xF9 (8 bits); full-width u32 entity ids |
| 111 | mailitemlist | `FUN_00CE9250` | see [Mail](Mail#mailitemlist) |
| 113 | maxcraftingslots | `FUN_00C03230` | ranged max 12 (4 bits) |
| 125 | numberofrecipescrollsused | `FUN_00BEE6B0` | ranged max 1000 (10 bits) |
| 129 | owner | `FUN_007EA3B0` | [UUID](Packet-Format#uuids) (ClientOwnerComponent) |
| 140 | recipelist | `FUN_00C4D9C0` | see [Crafting](Crafting#recipebookcomponent) |
| 149 | shoplist | writer `FUN_00CE0750` | `List<ShopData,2>`: escaped count, escape 2 (2 bits); per shop the item list (escaped count, escape 0x800, 12 bits; items 0x138 bytes, `FUN_00CE0AD0`), then a u64 |
| 150 | syncedfullhpvalues | writer `FUN_00BEE960` | current HP: ranged max 0x7FFF (15 bits), then 1 bit; if set, a second value ranged max 0x7FFF. Not sent until the first damage: the client computes full HP itself from PhysicalProperties `Health` (Creature_Player 1000), and sending a value overrides it |
| 165 | vaultinventoryentity | `FUN_00BCB0A0` | full-width u32 entity id of the player's `VaultInventory` entity (inventory binding 6) |
| 118 | narrativescompleted | `FUN_00CFBBD0` | see [conversations](Quest-Chains#conversations-narrativescompleted) |
| 114 | maxinventoryslots | `FUN_00C3F490` | ranged max 0xF0 (8 bits) |
| 135 | position | `FUN_00BF88F0`, `FUN_007D66A0` | X 17, Y 15, Z 17 bits (see [Packet Format](Packet-Format#fixed-point-values)) |
| 162 | unlockedfeaturecrcset | `FUN_00C426B0` | see [Feature Unlocks and HUD](Feature-Unlocks-and-HUD) |
| | scale | `FUN_007D6410` | 6 bits, `v * 8`, ranged max 0x38 |

Also confirmed:

- The aspect flags are 1 bit each (`FUN_00C75410`): CanEditMap 0 to IsSpectator 5,
  IsDebugPlayer 9, IsLocal 0x11.
- premiumexpirytime (sync 136) is reader case 0x10: a 64-bit `TimestampSavable` (`FUN_00C71680`),
  a server RakNet time in milliseconds, like the perk ExpiryTime. Premium emotes and other
  premium checks read it (strings `EmotePremiumAvailable`, `EmotePremiumUnavailable`). The
  emulator stores the end of premium per account (`accounts.premium_until`, set in the admin
  panel) and sends `RakNet time now + time left` at login, or 0 when there is none.
- takeonly and locationspecificquestsready are 1 bit each.
- joblist is an escaped count with escape 64.
- playername is a string.
- yawdegrees is 15 bits.

### Charge bar: clientchargebarcomponent

The player's energy bar. Reader `FUN_00CEF010` (bindings vtable `0x01355720`).

| Sync | Binding | Parameter | Encoding |
|---:|---:|---|---|
| 31 | 0 | currentcharge | value ranged max 40000 (16 bits, `FUN_00BF60A0`); then 1 bit; if set, a second value ranged max 40000 (`FUN_00BF63F0`) |
| | 1 | currentlockindex | ranged max 3 (2 bits, `FUN_007D6F90`) |

This is the power bar ("Fill it to unleash a deadly power attack"). currentcharge counts
eighths of a point: the player's `ChargeBar` stat is 70 and the bar is full at 560 (tested in
game; 40000 draws it far past the edge of the screen).

| Data | Value |
|---|---|
| `Creature_Player` `ChargeBar` | 70, the bar's size |
| `Creature_Player` `ChargeBarBoost` | 1 |
| `Creature_Player` `ChargeBarRecoveryRate` | -7 per second |
| `GlobalConstants.ChargeBar` | PauseTime 7, DecreaseMultiplier 2, LockPoints 0 |
| `ChargeBarBoost` calculation | ActionTimesCharTimesEquipment |

The action's value comes from the physical properties of its `EquippedActions` entry
(`Action_Generic_Basic_1`, `Action_Sword_Basic_2` and the other basic attacks 10, quick lunges
12, `Action_Shield_Block` 2); the equipment value from the item's physical properties (most
weapons 1, others 0.76 to 2).

The emulator adds action × player × held item for every hit on a creature (an empty hand counts
as 1, an item without a value as 0), and after 7 seconds without a hit takes 7 points a second
off, synced once a second. `Tools/maps/make_charge_bar.py` writes the values to
`Data/ChargeBar.txt`. Filling and draining were tested in game with sword hits.

#### Power attack

With a full bar, holding the attack button starts the weapon's `Power` combo (`SwordCombo`:
`Sword_Super_1`, then `Sword_Super_2` and `Sword_Super_3`). The client decides this itself:
`FUN_00DCD1F0` checks the combo prerequisites, and for `ChargeBar` with `IsFull` compares the
bar's smoothed value (`FUN_00CEECB0`) with the `ChargeBar` stat (`FUN_00CEEE00`, stat 0x28). The
prerequisite tests are ActionIndex 0, ActionType 1, NoAction 2, ChargeBar 3 (table
`0x01408DBC`). The client then sends EntityStartedSequentialCombo (78) and RunActionList for each
hit.

`Sword_Super_1` (and `Dagger_Super`, `Mace_Super`, `Spear_Super`, `TwoHanded_Super`) runs the
`ConsumeChargeBar` always-action (ConsumeAll) when its active window is entered; the emulator
empties the bar when the client runs one of these action lists. The super actions' physical
properties carry a `WeaponLevelModifier` (sword 6, 6, 12; dagger 10; mace 12; spear 14;
two-handed 12); the emulator adds it to the weapon level for the damage lookup (sword level 0:
142 basic, 231 for Super 1 and 2, 324 for Super 3). Both tested in game. Not handled yet:
`SuperAttack_Stun` (perk `Perk_Vulnerable_Shield` for 1 second on the target), and where
DecreaseMultiplier applies (the game's hint says getting hit lowers the bar).

## Character customisation: clientcharactercustomisationcomponent

Players, NPCs and most creatures carry this component. Parameters: customisationdata,
customisationlistcrc, ischaractercustomised, scalerangecrc. Sync indices differ per entity type.

customisationdata is a fixed **231-bit** block, client reader `FUN_00BFA830`:

| Field | Bits | Encoding |
|---|---:|---|
| gender | 2 | ranged max 2: Male 0, Female 1 |
| tribe | 6 | `Tribes` index |
| material count | 3 | escaped count, escape 3 (always 3) |
| materials | 3 × 10 | `Materials` index: Skin, Eye, Signature |
| attachment count | 4 | escaped count, escape 5 (always 5) |
| attachments | 5 × 19 | per slot a `CharacterAttachments` index (9 bits) and a `Materials` index (10 bits); slots HeadTop, HeadSides, HeadFront, Back, Tail |
| customisation count | 5 | escaped count, escape 9 (always 9) |
| customisations | 9 × 9 | `MaterialCustomisations` index; slots PatternA, PatternB, PatternEmissive, PatternPalette, DecalA, DecalB, DecalPalette, Eye, Mouth |
| backstory | 5 | `Backstories` index |

Every index is the GeoData `Index` plus one, 0 meaning empty, and is written as a ranged index
(see [Packet Format](Packet-Format#primitives) for the byte order of 10-bit values). The
escaped counts carry their extra presence bit (0) because each count equals its escape value.

The emulator stores the block as 29 bytes and sends it with `WriteBits(data, 231, true)`
(right-aligned). The 7 bits of the last, partial byte must therefore sit in its low bits. With
them in the high bits, the last 7 bits of the block arrived shifted by one. Those 7 bits are
bit 0 and bit 8 of the 9-bit Mouth index plus the 5-bit backstory, so the Mouth index came out
wrong and mouths turned into other entries. Harana's `Mouth_Cat_Female01_Neutral` became
`Eye_TreasureGoblin`, so no mouth was drawn. Eva Icestrider's `Mouth_Human_Female01_Neutral`
became `Mouth_EvilMonkey_Mal`.

The flag `ischaractercustomised` is a separate 1-bit parameter. The server sets it to 1 whenever
it sends `customisationdata`.

The client applies the customisation slots in `FUN_00839BD0`: the pattern and decal slots feed
the `patternA`, `patternB`, `patternEmissive`, `decalA` and `decalB` textures; the Eye slot
feeds `eyeDiffuseMap`, `eyeNormalMap`, `IrisTexture`, `ShapeMaskTexture` and `EyeEnvTexture`;
the Mouth slot feeds `mouthDiffuseMap`. An empty Eye or Mouth slot leaves that texture unset.
The mouth texture is an atlas of 12 mouth shapes (for example
`t_char_Feline_Female_Neutral_Mouth_c`) on a separate mouth mesh. The shape shown follows the
face pose.

### Face pose: clientfaceanimationcomponent

Parameters: defaultfacepose, overridefacepose, overridefaceposeactive. The client plays the
animation `to_expression_<name>` (`FUN_0073AB10`). The current pose is read in `FUN_00853490`:
the pose at `+0x25` in one state, the override at `+0x28` while one is running, otherwise the
default at `+0x24`. The ten pose names, table at `0x0140B134`:

| Value | Pose |
|---:|---|
| 0 | Neutral |
| 1 | Angry |
| 2 | Close |
| 3 | Dead |
| 4 | Eat |
| 5 | Happy |
| 6 | Hurt |
| 7 | Sad |
| 8 | Shock |
| 9 | Sleep |

In `Entities.json`, creatures default to pose 1 and the Player to pose 0. `HUB_NPC_*` types do
not have this component.

An entity without customisationdata is drawn without textures. NPC and creature types name
their GeoData `CharacterCustomisationLists` entry in the customisationlistcrc default in
`Entities.json` (for example `HUB_NPC_Explorer_Customisation`,
`Customisation_Tribe_Arctic_Human`). The emulator builds the 231-bit block from the first entry
of that list, taking the first valid value of every slot (`Tools/maps/make_customisations.py`
writes `Data/Customisations.txt`), and sends it with ischaractercustomised set.

The general enemy lists (`Customisation_Tribe_Arctic_Human` and others) leave skin, eyes,
mouth, decals and hair empty, and such creatures appear as a bare body. The emulator fills an
empty slot with a choice of its own, made from the entry's tribe:

- skin and eye materials come from `Materials` with that `LockedToTribe`;
- eye, mouth and decal customisations come from `MaterialCustomisations` with that
  `LockedToTribe`, picked to match the gender;
- a HeadTop hairstyle comes from `CharacterAttachments`, with the tribe's `CharacterHair`
  material.

Which values the original server chose is not known.

## Perks: clientperkcomponent

Reader `FUN_00C86340`; the bindings and the PerkData encoding are on [Perks](Perks#clientperkcomponent).

## Creatures: clientenemyaicomponent

Bindings vtable `0x0133BA80`, name-to-binding lookup `FUN_00AB0AB0`, reader `FUN_00BD84E0`.

| Binding | Parameter | Encoding |
|---:|---|---|
| 0 | mood | ranged max 6 (3 bits, `FUN_00BD82A0`) |
| 1 | targetentityid | full-width u32 (`FUN_00BCCF00`) |
| 2 | constantdata | |
| 3 | threatlevel | |
| 4 | spawninasleep | |

`Entities.json` lists exactly these five parameters for the component. The other names the
emulator's old component had (aicapabilities, enemytype, enemysubtype,
relationshiptable, statename and others) are not bindings of this component in 36731.

Writing mood as a string (1 bit when empty) shifted every parameter after it, and the client
did not show any creature. Which mood each value 0 to 6 stands for is not known yet; 0 works.

## Job challenges: clientjobrankcomponent

Binding indices (name lookup `FUN_00AD45B0`): joblist 0, activejobchallengelist 1,
completedjobchallengelist 2, numberofjobchallengescrollsused 3, normaljobchallengerefreshdata 4,
masterjobchallengerefreshdata 5, currentrefreshmasterjobchallengeexpirytime 6,
activecommunityquestlist 7, communityquestexpirytime 8, availablecommunityquestlist 9,
oldcommunityquestlist 10, jobchallengecompletioncountlist 11, activerewardtracklist 12,
questsforentitylist 13, locationspecificquestsready 14, activeprogressiontreeslist 15.

completedjobchallengelist is a `List<CRCValueBase<uint>, 0x4000>` (RTTI at `0x0142EE2C`):

| Field | Bits | Encoding |
|---|---:|---|
| count | 15 | escaped count, escape 0x4000 |
| per challenge | 33 | presence bit, then the full-width CRC32 of the `JobChallenges` name |

The CRC is the same lower-cased UI hash as for feature names. The emulator sends the list
sorted ascending. `SKYSAGA_COMPLETE_CHALLENGES=1` marks all 2010 challenges complete.

### NPC names follow their narrative list

An NPC's `narrativelistcrc` names a GeoData `NarrativeLists` entry. When that list has
`IsLockedList` set, the NPC shows no name or title until its `UnlockCondition` holds. Most of
these conditions are `JobChallengeComplete` tests against completedjobchallengelist (for
example `Condition_FTUE_EnteredHomeIsland` → `FTUECOFL_Enter_HomeIsland`). NPCs with an open
list, or with no list at all, always show their name.

With every challenge complete, three NPCs stay nameless because of conditions of other kinds:

| NPC | Condition |
|---|---|
| `HUB_NPC_CommunityQuests` | `Condition_AlwaysFalse` |
| `HUB_NPC_ExpertQuests` | `Condition_AtLeastOneBiomeMasterySigil` |
| `HUB_NPC_GuildShop` | `Condition_IsGuildLeader` (see [Guilds](Guilds)) |

## World entities

### TimeOfDay: clienttimeofdaycomponent

Reader `FUN_00D462E0`, bindings vtable `0x0135DCC8`.

| Sync | Binding | Parameter | Encoding | Stored at |
|---:|---:|---|---|---|
| 0 | 2 | daynightcycleduration | ranged max 0x780 (11 bits), ×1/64 | `+0x14` |
| 1 | 1 | fixedtimeofday | 1 bit | `+0x20` bit 0 |
| 2 | 3 | realworldstarttime | 64 bits | `+0x08` |
| 3 | 0 | starttimeofday | ranged max 0x10000 (17 bits) | `+0x10` |
| 4 | 5 | timeofdayoffset | ranged max 0x10000 (17 bits) | `+0x1C` |
| 5 | 4 | timestretch | ranged max 0x1FC0 (13 bits), ×1/64 | `+0x18` |

`Timer_GetFraction` (`FUN_00D45E60`) divides by daynightcycleduration, so a duration of zero
crashes the client.

realworldstarttime is a server RakNet time in milliseconds, written in network byte order: the
64-bit reader `FUN_00C715B0` swaps the 8 bytes and converts the value to the client's clock.
The client timer (`FUN_00D459B0`) computes the fraction (now - realworldstarttime) /
(daynightcycleduration * 60000 / timestretch) and only moves forward: a fraction lower than the
last one is ignored, so a garbled start time freezes the sky. The time of day is
frac(timeofdayoffset + fraction); starttimeofday is not used while the cycle runs.

### WorldComposition

Sync indices: activeeventlist 0, eventcalendar 1, minwalkableyposition 2, palettecrc 3,
primaryquestdata 4, secondaryquestlist 5, terraintype 6.

`clientworldcompositioncomponent` reader `FUN_00C7A7E0`:

| Binding | Parameter | Encoding | Stored at |
|---:|---|---|---|
| 0 | palettecrc | ranged index into the BiomePalette table: 6 bits for 46 entries | `+4` (u16) |
| 1 | terraintype | ranged max 6 (3 bits) | `+6` (u8) |
| 2 | minwalkableyposition | 8 bits, value + 100, clamped to -100..100 | `+8` (i32) |

**palettecrc is an index, not a CRC.** The client keeps its BiomePalette list at
`[0x01487BCC] + 0x19DC`, entry 0 null and entries 1 to 45 the palettes. Known indices:
29 = `BiomePalette_FTUE_The_Old_City` (CRC `0xBC9FADBF`), 43 = `BiomePalette_SocialHub`
(CRC `0x00B42798`).

TerrainType values (name table `0x01404A0C`): 0 Sky, 1 Sky_BonusWorld, 2 Surface, 3 Peak,
4 Subterranean, 5 Enclosed.

## Client table sizes

Tables hang off `[0x01487BCC]`. A ranged index into a table of N entries takes
`16 - clz16(N - 1)` bits.

| Offset | Table | Entries | Index bits |
|---|---|---:|---:|
| `0x19C8` | backstories | 22 | 5 |
| `0x19E0` | biome palettes | 46 | 6 |
| `0x1DDC` | materials | 522 | 10 |
| `0x1EC0` | sigils | 27 | 5 |
| `0x1F2C` | items | 1810 | 11 |
| `0x201C` | tribes | 36 | 6 |
| `0x3E70` | material customisations | 266 | 9 |

## clientcharacterstatecomponent

Reader `FUN_00B4AF50`, bindings vtable `0x01334E6C`, name-to-binding lookup `FUN_00A9EBD0`.

| Binding | Sync (Player) | Parameter | Encoding |
|---:|---:|---|---|
| 0 | 22 | characterstateid | ranged max 10 (`FUN_00CBBB00`), movement state of [SetPlayerState](Client-RPCs#51-setplayerstate) |
| 1 | 20 | charactermentalstateid | ranged max 7 (`FUN_00B4AB00`), mental state of [SetPlayerMentalState](Client-RPCs#52-setplayermentalstate) |
| 2 | 70 | hitbyresource | item table index (`FUN_007D8110`), then 1 bit |

Creatures carry the same sync data under the name `characterstatecomponent` with only
characterstateid and charactermentalstateid. The client registers `CharacterStateComponent`
with the same name-to-binding lookup (`FUN_00DF4A50`).

`CharacterAnimationBehaviour` (event handler `FUN_0070CBF0`) turns state changes into anim
graph events: event 0x2B (mental state) sends the hash of "To " + the state name, from the
tables built in `FUN_0070C0C0`. In the test zoo, chickens show no change for any mental state,
set at spawn or changed later with `!mental`.

## clientknowledgecomponent

Reader `FUN_00C4FEC0`, bindings vtable `0x013465FC`. Binding 0 is `resourceknowledgelist`
(`FUN_00C50340`); binding 1 is not read.

| Field | Encoding |
|---|---|
| entry count | ranged max 0x1000 (`FUN_00C4F870`); at 0x1000 a bit, and if set a u32 count |
| per entry | a presence bit and a full-width u32, then the material list |
| material count | ranged max 0x100 (`FUN_00B47760`); at 0x100 a bit, and if set a u32 count |
| per material | a presence bit and a full-width u32 (`FUN_007EA4B0`), then a list, then 1 bit (`FUN_00C50620`) |
| list count | ranged max 0x40 (`FUN_00BB9940`); at 0x40 a bit, and if set a u32 count |
| per list item | a presence bit and a full-width u32 |

The client type names are `ResourceKnowledgeEntry` (up to 0x1000 per player) and
`MaterialKnowledgeEntry` (up to 0x100 per resource).

The u32 of an entry is the CRC-32 of the resource name (the hash array of the resource table,
`DAT_01487BCC + 0x3FC8`). `FUN_00C4F820` finds an entry by it, and `FUN_0078AB40` is its only
caller, so the client uses nothing but the presence of a resource. The material u32 is taken to
be the material name CRC, as in [item references](Items#item-reference); the client never reads
it, nor the inner list and the bit.

**Effect: the recipe list.** `FUN_0078AB40` gives every recipe output a state:

| State | Meaning | Cell in the crafting window |
|---:|---|---|
| 0 | the resource is flagged hidden (`+0x10C`) | not listed |
| 1 | resource not in `resourceknowledgelist` | `?` |
| 2 | resource known, recipe not known | empty cell, no icon (`FUN_008A9B70` clears it below state 3) |
| 3 | recipe known, cannot be crafted now | icon with a cross |
| 4 | can be crafted now | icon with a tick |

Seen in the 36731 client: with *Status: All* and the search `rope`, the four outputs the player
had owned were empty cells and the other four stayed `?`.

**Server.** The list is stored per character (`characters.known_resources`, jsonb). On login the
items in the inventory are added without a notice. While playing, every change of the inventory
list adds the resources and materials that are not in it yet and sends
[NewResourceEncountered](Server-RPCs#58-newresourceencountered) for each new resource. Which
event counts as an encounter is an emulator choice (the item enters the inventory), and so is
sending no notice for a new material of a known resource. The inner list is sent empty and the
bit as 0.
