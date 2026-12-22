# Official plugins and DLC ownership (RE notes, Starfield 1.16.244, 2026-12-08)

Why a save can report "The following content is not present: Constellation.esm, OldMars.esm" while both files are in Data and MO2 shows them enabled. Companion to "Starfield 1.16.244 RE notes" (same exe, image base `0x140000000`, IDs from `versionlib-1-16-244-0.bin`).

## How the game decides which official plugins load

- **No `.ccc` file is read.** The exe has no `.ccc` string at all, so `Starfield.ccc` (game root, My Games or an MO2 profile) has no effect in 1.16.244. MO2's Starfield plugin still parses one (My Games first, then the game root) for its own primary-plugin list only.
- **Free official files** (name table ID 836778, 7 entries: SFBGS003, 004, 006, 007, 008, 00D, 047): the list builder ID 150203 (`142cc8920`) adds each one whose `Data\<name>` exists. No ownership check.
- **Paid files are gated on platform DLC ownership.** ID 30192 (`14027c9c0`, static init) fills table ID 936032 (`145fae650`, 4 × 0x10 bytes: `u32 appId`, `BSFixedString path` at +8):

  | Steam app | What (SteamDB) | Plugin |
  |---|---|---|
  | 2401180 | Starfield Digital Premium Edition Upgrade | `Data/Constellation.esm` |
  | 2401181 | Starfield - Preorder | `Data/OldMars.esm` |
  | 2721670 | Starfield - Shattered Space | `Data/ShatteredSpace.esm` |
  | 3763700 | Starfield - Terran Armada | `Data/SFBGS050.esm` |

  ID 150203 first walks the platform DLC list through the singleton accessor at ID 837254 (`145974440`): vtable +0x50 = count, +0x58 = `(index, &appId, &available, name, 0x80)` (the shape of `ISteamApps::BGetDLCDataByIndex`), +0x38 = `bool (appId)` (installed/owned; probably `BIsDlcInstalled`, inferred from the call shape). Each app ID not seen before that passes +0x38 goes to ID 150204 (`142cc8c10`), which looks it up in 936032 and adds that plugin. The `available` flag from +0x58 isn't used.
- On Steam the four DLCs have no depots of their own (the manifest lists only depots 1716741 and 1716742; all their files ship in 1716742), so "installed" means the licence in use owns the DLC and it isn't listed under `DisabledDLC` in `appmanifest_1716740.acf`.

## Helpers

| ID | Address | What |
|---|---|---|
| 150182 | `142cc7ec0` | Index of a name in the paid-name table (ID 836775: Constellation, OldMars, ShatteredSpace, SFBGS050), or -1 (case-insensitive compare ID 36953) |
| 150183 | `142cc7f20` | Same for the free table (ID 836778) |
| 150184 / 150185 | `142cc7f80` / `142cc7fc0` | "Is an official file" tests (by name; by path, splitting at `-` first) |
| 150186 | `142cc8060` | Official-file test used where the game walks its plugin list (`14218b068`, `14218b1a8`), which skips official files there. So listing Constellation/OldMars in Plugins.txt shouldn't force them (untested) |

## Seen in game

One MO2 and Steam setup on 1.16.244: Shattered Space and Terran Armada loaded, Constellation.esm and OldMars.esm didn't, though both files were in Data and the manifest had no `DisabledDLC`. That fits Steam reporting 2721670 and 3763700 as owned but not 2401180 or 2401181.
