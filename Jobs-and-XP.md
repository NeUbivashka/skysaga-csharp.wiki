# Jobs and XP

Alpha 10 (client 36731). The HUD XP bar, job ranks and the XP notification.

## The HUD XP bar shows the Unified job

The XP bar (`ui_xpBar_v3`, update `FUN_008CD090`, text `FUN_008CDDC0`: rank and
`{currentXP}/{targetXP}`) shows one job. Its name comes from a static string, `Unified`
(`0x01345F1C`, resolved into the global at `0x014883F0`). `FUN_00BB4B10` looks the job up in the
player's `clientjobrankcomponent.joblist` by name CRC and returns:

- rank shown = the entry's `JobRank` + 1, capped at the number of `RankExperienceValues`;
- current XP = `ExperienceTowardsNextRank`;
- target XP = the job's `RankExperienceValues` for the current rank (`FUN_00BB4980`).

GeoData `Jobs` (5): Crafter, Explorer, Gladiator, Tutorial (hidden), Unified. The visible jobs need
5000, 5500, 6050, ... XP per rank.

An empty `joblist` leaves the bar at zero.

## joblist

`clientjobrankcomponent` binding 0. SyncData vtable `0x0133A930`, reader `FUN_00BBBF10`, list
reader `FUN_00BBDFE0`:

| Field | Bits | Encoding |
|---|---:|---|
| count | 7 | ranged max 64; at 64 a bit and a full-width u32 count |

Each entry (`FUN_00BBED30`, 0x30 bytes in memory):

| Field | Bits | Encoding |
|---|---:|---|
| JobNameCRC | 33 | presence bit, full-width u32 CRC of the job name |
| JobRank | 8 | ranged max 200 (`FUN_00BB98D0`), 0-based |
| ExperienceTowardsNextRank | 32 | full-width u32 |
| NormalAvailableJobChallengeList | 4+ | ranged max 10 count (`FUN_007D71D0`), at 10 a bit and a u32; then per entry a presence bit and a u32 CRC |
| MasterAvailableJobChallengeList | 4+ | same |
| PrestigeRank | 32 | full-width u32 |

## XPGained (91)

Wire id `E1`. Reader object vtable `0x012C08FC` (registered by `FUN_007DE0B0`), reader
`FUN_008021B0`, payload reader `FUN_007EA210`:

| Field | Bits | Encoding |
|---|---:|---|
| entity | 32 | full-width u32, the player |
| XPGained | 32 | full-width u32 |
| JobChallenge | 11 | ranged index into `JobChallenges` (`FUN_007D7E90`); 0 = none, otherwise GeoData index + 1 |
| Job | 3 | ranged index into `Jobs` (`FUN_007D7E10`), GeoData index + 1 |
| TargetCRC | 1+32 | presence bit, full-width u32 |
| ItemSpec | 1+ | optional [item reference](Items#item-reference) |
| PlayerName | 1+ | optional string |
| LandmarkEntityID | 1+32 | optional full-width u32 |
| XPGainedAsBonus | 32 | full-width u32 |

The client shows the gain on the XP bar. The server updates `joblist` itself; the client does not
add the XP to it.

## Where XP comes from

In 36731 XP comes almost entirely from job challenges (`JobChallenges[].Awards.Experience`,
1989 entries). The 21 `Grinder_*` challenges give XP on every occurrence
(`GrinderAwards.Experience`), but in PvE only `Grinder_FindChest` (15) is non-zero; kills,
harvesting and discovering landmarks give 0. `Resources[].XPForHarvesting` is 0 for all but two
items.
