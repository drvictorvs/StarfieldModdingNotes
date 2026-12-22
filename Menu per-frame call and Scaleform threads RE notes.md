# Menus: per-frame call and Scaleform threads (Starfield 1.16.244, 2026-12-09)

Found for More Informative Console SF 1.5.2 (repo `MoreInformativeConsole-SF`, `docs/RE-notes.md` has the same section). **Static analysis only; not yet confirmed in game.**

## The rule

A Scaleform movie is driven from one thread at a time; its memory heap has no lock against a second thread. `GFx::Value` calls (GetMember, SetMember, Invoke, CreateObject, `htmlText`, Graphics drawing) allocate from that heap. SFSE permanent tasks run about 9 times a frame on varying threads, in parallel (see the 1.16.244 RE notes), so **never touch a menu's movie from an SFSE task**.

Likely consequence, seen 2026-12-08 (Trainwreck, MIC 1.5.1 loaded, MIC not on the stack): access violation at `Starfield.exe+32A81D0` (`mov rdx,[r8+20h]`, R8 = 7) on `IOManagerThread`, inside Scaleform's small-block allocator (0xB0-byte request; R13/R14 inside the `MemoryHeapPT`), while `BSScaleformMovieLoadTask` loaded the Console menu and its load-time ActionScript received `ControlMapData`. A corrupted free-list link, found by the next allocation of that size.

## Where to do the work instead: primary vtable slot 0x0B

| ID | Address | What |
|---|---|---|
| 130455 | `142542320` | `UI::AdvanceActiveMenus` (fork name). Takes a read lock on ID 937070 (`+4` on entry, `-4` on exit; skipped if its thread owns it). Loop 1 over `UI+0x430`: if flag `0x40` (`kAdvancesMovie`) is set, slot `0x0A` (`IsMovieLoaded`) returns true and bytes `+0xCD`/`+0xCE` are set, calls **slot `0x0B`** `(menu, float delta = UI+0x4F4, u64 UI+0x500)` and queues the menu in `UI+0x440`. Loop 2, same thread: ID 130637 for each queued menu |
| 130637 | `142553ae0` | Per-menu advance: object found through the handle at `menu+0xA8`, its vtable `+0xC0` (with the delta) and `+0xC8` (with `true`, result stored in a renderer table): most likely Advance and the render snapshot; then sets `menu+0xCF` |
| 35606 | `1402b56d0` | `ret`: IMenu's slot `0x0B` |
| 459993 | `144d07018` | `Console` primary vtable (CommonLibSF's `VTABLE::Console[1]`; `[0]` = 459995 is the `+0x50` one) |

- Slot `0x0B` is the menus' per-frame update. 34 menus override it, including `HUDMenu` (114053, calls into its movie at `menu+0x88`), `MainMenu` (114101), `InventoryMenu` (91625), `MonocleMenu` (91907), `FavoritesMenu` (113944), `ContainerMenu` (113669), `PauseMenu` (93637). `Console` keeps IMenu's no-op.
- A vtable hook there runs on the thread that advances the movie, only once the movie is loaded. Don't call into `UI` from it (the read lock is held; anything that wants the write lock would deadlock); read `UI::IsMenuOpen` elsewhere and pass a flag.
- `ConsoleLog::AddString` (113649) takes the console log's spin lock (926378) and posts a UI message; nothing within four calls takes lock 937070, so it is safe to call from slot `0x0B`.
- Menu vtables can be enumerated statically: primary vtables whose slot 6 is IMenu's `LoadMovie` (130618) and slot `0x0A` is 130619; 67 in 1.16.244.

## To check

- In game: that the console reaches slot `0x0B` every frame while open, and on which thread (MIC 1.5.2's debug log prints both).
- Workshop Plus SF changes WorkshopMenu/MonocleMenu buttons from the `PlayerControls` input hook (82442). Not yet checked whether that is the thread that advances those menus; if not, the same move applies (`MonocleMenu` overrides slot `0x0B` with 91907, so a hook there would have to call it first).
