# Ship workshop (decoration mode) expansion: RE map (Starfield 1.16.244.0)

Goal (2026-12-01): extend the **workshop opened inside a ship** (decoration mode, the workshop engine; not the hangar ship builder) so that more objects can be selected and moved, and open it from the scanner anywhere in the world. Plugin: **WorkshopAnywhere-SF** (now WorkshopPlus-SF): 0.1.0 opens the workshop anywhere (works in game, see "Confirmed in game"); 0.2.0 makes any qualifying object selectable (works in game); 0.3.0 adds doors and leaves one workshop per place (option A; detaching on exit, option B, is deferred). IDs below were mapped against the 1.16.244 executable and `versionlib-1-16-244-0.bin` (six IDs confirmed in game earlier matched); nothing here is confirmed in game unless it says so.

**Warning: the names in the Ghidra project are mostly wrong.** `starfield.rename` (974 names, 938 applied) uses an older game version's Address Library numbering: `TESForm::DecRefCount` 35164 (1.16.244: 38742), `GetSmartPointer` 72432 (35638), `REFR_LOCK::GetLockLevel` 84103 (45439), `TESObjectREFR::GetLock` 107581 (64290), `ConsoleLog::Print` 166358 (113647), `g_PlayerCamera` 878523 (937788), `TESObjectREFR::GetSpaceship` 173851 (119881). In 1.16.244, `AL139645_FUN_MonocleMenu_Outpost__GetEventSource` is a `BSSystemFileAsyncFunctor` constructor, the `Workshop::*Event::GetEventSource` names (119432, 119434, 119440) land on `std::function` helpers, and `AL118392_...RevertActorForSyncAnim` is really the Papyrus `PlaceAtMe` worker. Ignore every `ALnnnn_` name in the project and the export. CommonLibSF's commented IDs (`{ 0 }; // nnnn`) are the same old numbering. A replacement rename file built from the fork's live IDs (268 names) was made on 2026-12-01.

## Confirmed in game (0.1.0, 2026-12-01)

Test in `AATestCellTemplate` (000C9651, interior), log and save:

- The scanner refused (status 4); the hooked calls let the button through, and on close the plugin created workshop `FF008920` from `002EF273` (46570, called on a UI thread, not the main one) and the game opened workshop mode on it with the decoration categories.
- **The created workshop gets into the game's workshop registry by itself:** on the next scanner use in that cell, and after reloading the save (as `FF0078EF`: created references get new runtime form IDs on load), the game's own lookup returned it, no plugin action needed.
- **Items belong to their workshop by a linked reference:** the placed `Outpost_Display_WeaponRack01` (0FAEB9) was saved as `FF008937` with linked refs `WorkshopItemKeyword` (00054BA6) → `FF008920` and `WorkshopStackedItemParentKEYWORD` (001C5EDD) → `000AA27D` (the cell object it stands on), plus actor value `HandScannerTarget` (0022A2B6). The workshop's own change form names the item too.
- What is built stays in place and saves like the game's own items (2026-12-01).

**Save files (.sfs):** `BCPS` container: u32 version 1; u64 offset of the chunk-size table (0x48); u64 0; u64 offset of the data (0x70); u64 uncompressed size; u32 `2.0f`; u64 chunk size (0x40000); u64 alignment (0x10); u32 3; `"ZIP "`; then one u32 compressed size per chunk. Each chunk is zlib, starting on a 16-byte boundary. The body starts with `SFS_SAVEGAME`. References in change forms are 3-byte RefIDs, top 2 bits = kind (1 = Starfield.esm form, 2 = created `FFxxxxxx`), e.g. `80 89 20` = `FF008920`, `45 4B A6` = `00054BA6`.

## Selecting objects in workshop mode (0.2.0, works in game)

- **Engine data** (ID 928921, `145f5d2e0`; the third argument of state handlers, `service + 0x4A0`): +0x588 = pick handle (the global ID 928943, `145f5d868`), +0x608 = the workshop in use (`TESObjectREFR*`).
- **Per-frame pick** 121659 (`1421e7570`): a shape cast along the view; for each hit (0x70-byte results): skip the player, actors (base vtable +0x340), extra flag 0x61; a movable static (0x2C) is swapped for its linked flora; skip if `1421dcaa0` (keyword at `145f5e398`); then **the per-hit filter 121612** (`1421dc750(?, engineData, ref, ?)`, called at 121659 + 0x70E, `rdx` = engine data, `r8` = reference; `rcx`/`r9` unused); the first accepted becomes the candidate for 121613. If none, 121613 with the invalid handle.
- **Filter 121612:** refuses if no workshop (+0x608), the reference is deleted (form flags +0x20 bit 5), disabled (+0x2C bit 0) or the player. Accepts if 73766 (actors / refs linked to an activator with a keyword), 73734 (a base form or keyword), **121749** (workshop item) or **73767** (a keyword, or a **door, form type 0x25, with no ExtraTeleport (0x29) or a null teleport data pointer at +0x18**, unless 63640 says unavailable). Otherwise: keyword checks with vfunc +0x868, 121871 returning 1 or 2, or 73724/73769 with the area test 73891. Final refusal for all: 64239 (ExtraUsedMarkers 0x11 with a count, i.e. in use).
- **121749** (`1421f1500`), "is a workshop item": `1421f16b0` looks the reference up in the item table (`1421bbae0`) and requires the entry's byte +0x40 = 1; not deleted; then (setting byte `145f0c910`) `1421f1620` or a pack-in group rule.
- **121613** (`1421dc940`, update pick) → **121611** (`1421dbc30`, set pick: writes +0x588, highlights the item with `1421c23a0`, style 0 or 7). 121798 / 121801 post `RotateItemEvent` / `RemoveItemEvent`.
- **Menu actions for the pick** (90236 `141589840`, flag word): item (121749) → 0x100 or 0x400 (edit); 73767 → 0x1000 (activate, i.e. open a door), **independent of the item flag**; 74347 → 0x80; 121871 = 2 → 1. **Dispatcher 96259** (`14173b980`): action 1 / 0x100 / 0x400 → tail-jumps to **121800** (`1421f4f30`, no arguments), which posts `EditItemEvent` for the pick handle only if 121749 says it's an item (otherwise it edits the build menu's selection); 0x10 → 121801; 0x1000 → `ActivateItemEvent` for the pick handle.
- **Item table** (ID 928955, `145f5d960`; second map `145f5da00`): built by **121522** (`1421c6f90(table, workshop, flag)`) from the workshop's linked-ref children (extra type 0x4D) under WorkshopItemKeyword, each through `1421c71b0` (skips references with extra flag 0x800 linked under `145e61430`; no object-type restriction). Rebuilds only when the workshop's handle differs from table + 0x98 (ID 928965); workshop start passes flag 1, the workshop-level handlers 0 and reset +0x98 themselves.
- **SetLinkedRef** 64299 (`140ba0d40(ref, target, keyword, bool)`): if changed, `AddChange`, updates the extra and the target's children; the game unlinks with a null target. **GetLinkedRef** 44922 (`140517d60(ExtraDataList*, keyword, bool)`); the workshop code passes false.
- WorkshopAnywhere-SF 0.2.0: hooks the 121612 call; when it refuses a qualifying object (furniture 0x2F, container 0x24, light 0x27, movable static 0x2C, generic base form 0x41; loose items 0x22/0x23/0x28/0x30/0x31/0x36 by setting; statics 0x29 by setting; never quest-alias refs (extra 0x80) or another workshop's items), links it under WorkshopItemKeyword, rebuilds the table (invalidate 928965, `121522(table, workshop, 1)`) and asks again; unlinks unmoved ones when you look away. **0.3.0 (untested):** also links doors the filter accepted (openable, not any workshop's item) so the edit action appears, keeping the activate action; load doors (teleport) only with `bSelectLoadDoors`.
- Engine event runners (`BSService` commands): 121464..121468 call the state's slots 30, 34 (Exit), 31, 32 (StartWorkshop), 33 (PlaceOutpost). `StateIdle` (vtable ID 466669) implements slots 1, 2, 16-18 (workshop-level: take the workshop reference), 31-33, 35, 36.

## Leaving workshop mode (for option B, deferred)

- **`Workshop::WorkshopModeEvent`**: GetEventSource is **73954** (`140f4f2a0`; static source at `14621b688`; CommonLibSF's ID is the old 119440). Event: +0x00 `NiPointer<TESObjectREFR>` workshop; +0x08 a reference read from a global (player?); +0x10 float (`140f4cb70(workshop)`, or a constant without one); +0x14 bool, 1 = entering. Sent with 1 by 121312 (`1421b64c0`, StateIdle start) and with 0 by **121564** (`1421d0650`, engine exit; workshop = engine +0x608, sent last), through Notify 123824 (synchronous). The fork's `BSTEventSource::RegisterSink` (123821) and `Notify` (123824) IDs are live. Other users of 73954: 97535/97537, 119195/119196, 121205/121206 (probably sink registration).
- **Detaching:** each linked-ref child of the workshop under WorkshopItemKeyword, `64299(item, nullptr, WorkshopItemKeyword, true)`.
- **Workshop-built items are not made persistent:** the creators (121547, 121556) leave NEW_REFR_DATA +0x8B (persist) at 0, so persistence comes from the base only (63246 `140b367d0`); they set +0x8F = 1, which makes 46570 set in-game flag 0x200 (+0x2C) on the new reference (meaning unknown; few readers: 63034, 63282, 101040).
- NEW_REFR_DATA bytes read by 46570: +0x8B persist (or base says so); +0x8F → in-game flag 0x200; +0x97 → 0x1000; also +0x8A, +0x8C-+0x8E, +0x90-+0x96, +0x99-+0x9B.
- **No co-save:** SFSE disabled its serialization interface in 0.2.17, so a plugin can't record in the save which workshop is its own; it must recognise it from the reference itself (e.g. created reference, base = the template, not in a ship).
- Registry walk per-entry check 73847 (`140f46420`): same worldspace (63395), skips form flag 0x800; 63640 (`140b6d970`) is the "not available" check. Outside, the area radius comes from 73741 (default for any workshop), so a workshop left in place is found again within it.
- **What decoration recipes build** (Starfield.esm COBJ with OutpostCategory keywords, form lists resolved, nested recipes not followed): Decorations 146 PKIN, 90 STAT, 16 CONT, 8 ACTI, 2 MSTT; Furniture 54 FURN, 39 STAT, 20 PKIN, 4 MSTT, 4 ACTI; Displays 14 CONT, 8 PKIN, 4 NPC_ (mannequins); Crafting 6 FURN. So most decorations are pack-ins and statics, which 0.2.0 doesn't adopt (statics only by setting): detached builds couldn't be picked up again.

## IDs (1.16.244)

| ID | Address | What |
|---|---|---|
| **73738** | `140f38a40` | Scanner workshop lookup `bool (TESObjectREFR** out, bool, u8* status, u32 handle)` |
| 90526 / 90545 / 86123 | `14159f920` / `1415a37e0` / `1414642a0` | Scanner UI updates calling 73738 at +0x7B / +0x36 / +0x232 (publish button availability) |
| **91880** | `1415f6a90` | `MonocleMenu_Outpost` (button press): calls 73738 at +0x2C; on failure shows "Cannot place outpost: ..." by status; on success records the request (flag ID 828189 `145918040`, workshop handle ID 828190 `145918044`) |
| **91908** | `1415f9080` | MonocleMenu message handler: on close with the request, calls 73738 at +0x1E6 (`rcx` = &ref, `dl` = 0, `r8` = &status, `r9d` = handle from 828190) |
| 91906 | `1415f8a80` | Clears the request flag |
| 73885 | `140f4a140` | Builds a workshop's buildable area |
| 73762 / 73721 | `140f3c7e0` / `140f35ee0` | Position finder / registry walk |
| 121371 | `1421baa70` | Start workshop mode (queues `StartWorkshopEvent`) |
| 121381 | `1421bb7d0` | Is workshop mode active |
| 121316 | `1421b6dc0` | `WorkshopEngine::StateIdle` handler for `StartWorkshopEvent` (slot 32; slot 33, ID 121318, handles `PlaceOutpostEvent`) |
| 121467 / 121422 | `1421c0450` / `1421be970` | Engine command runner / post an event (Exit) |
| **73954** / 121564 / 121312 | `140f4f2a0` / `1421d0650` / `1421b64c0` | WorkshopModeEvent source / engine exit (sends it, entering = 0) / start (entering = 1) |
| 73767 | `140f3cd30` | Pick filter's "openable door" test (also gives the menu's activate action) |
| 90236 / 96259 / 121800 | `141589840` / `14173b980` / `1421f4f30` | Menu action flags for the pick / action dispatcher / post `EditItemEvent` |
| 67014 | `140c7ae50` | Console `StartWorkshop` (`workshop`) handler |
| 118482 | `142082cc0` | Papyrus `ObjectReference.StartWorkshop` |
| 86155 | `141467340` | Start on a reference by handle |
| **46570** | `1405a0520` | Create reference `u32* (TESDataHandler*, u32* handleOut, NEW_REFR_DATA*)` (works in game) |
| 396343 | `144b0f6c8` | `NEW_REFR_DATA` vtable |
| 937572 | `145fd9b28` | `TESDataHandler*` (CommonLibSF's is right) |
| 118392 | `142078b20` | Papyrus `PlaceAtMe` worker (VM and stack ID in its parameters) |
| 66341 | `140c44310` | Console command that copies a reference to another's position (fills `NEW_REFR_DATA`) |
| 66992 | `140c79570` | Console `SetLinkedRef` handler |
| 42794 | `14047fce0` | `TESObjectREFR::HasKeyword(ref, keyword)` (CommonLibSF's is right) |
| 47401 | `1405de3b0` | `TESForm::LookupByID` (CommonLibSF's is right) |
| 63417 | `140b4eb40` | `TESObjectREFR::GetParentWorldSpace` (CommonLibSF's is right) |
| 913255 | `145f0b380` | `BGSKeyword*` WorkshopKeyword (default object "Workshop") |
| 913293 | `145f0b3d8` | `BGSKeyword*` WorkshopItemKeyword (default object "WorkshopItem"): items link to their workshop with it (confirmed in a save) |
| 913313 | `145f0b7c0` | `BGSKeyword*` WorkshopLinkedPrimitive |
| 913160 / 913158 | `145f0a0e0` / `145f0a088` | Outpost beacon activator / beacon pack-in forms |
| 913515 | `145f0c6d0` | WorkshopUseDecorateTextKeyword |
| 828189 / 828190 | `145918040` / `145918044` | Scanner's outpost request flag / workshop handle |
| 937832 | `1461dd718` | Workshop registry manager |
| 922868 | `145f43230` | `PlayerCharacter*` |
| 121659 / 121612 / 121613 / 121611 / 121749 | see "Selecting objects" | Pick / per-hit filter / update pick / set pick / is workshop item |
| 121522 / 928955 / 928965 | `1421c6f90` / `145f5d960` / `145f5d9f8` | Build item table / item table / its workshop handle |
| 64299 / 44922 / 37878 | `140ba0d40` / `140517d60` / `140347170` | SetLinkedRef / GetLinkedRef / extra data by type |
| 928943 / 928921 | `145f5d868` / `145f5d2e0` | Pick handle (engine data +0x588) / engine data |

Default-object records are static 0x58-byte objects registered by `1409e6c20(record, name, form type)`; the resolved form pointer is at record +0x48.

## Forms (Starfield.esm)

Workshop activators (ACTI with WorkshopKeyword `00054BA7`): `00024DC7 OutpostPlayerHouseActivator` (decorate; a lever), `002EF273 SFBGS006_SBShipDecorationMarker` (decorate; effects marker), `002C60E9 OutpostBeaconActivator` (all outpost categories), `00260ED4 FC07OutpostActivator`. The activator's `OutpostCategory*` keywords decide the build menu's categories. Decoration workshops: Crafting, Furniture, Decorations, TestAssets, Displays, Power_InteriorLights, MiscInterior, plus WorkshopUseDecorateTextKeyword and OutpostBlockFlycam. All have MustPersist. `WorkshopItemKeyword` is `00054BA6` (same IDs as Fallout 4); `WorkshopStackedItemParentKEYWORD` is `001C5EDD`.

## Scanner flow

Button press (91880) → lookup; on failure, message by status (1 area restricted, 2 missing skill, 3 maximum outposts, 4 location, 5 in a vehicle) and stop; on success record the request. When the menu closes (91908, message type 2, request flag set): lookup again; failure → "UIMenuGeneralCancel" and a message; workshop → closes the dialogue menu, runs the dialogue-camera cleanup (102808), hides menus, `121371(ref, 0)`; none → queues `PlaceOutpostEvent`.

Lookup 73738: `*status = 1`; returns false at once if the player's process (`player+0xF0`, vtable +0x1A0) reports non-zero; resolves `handle` and checks it (`140f3c8c0`), else the position finder (73762); without a handle, `140f387f0` sets `*status` (0 = an outpost beacon may go here); `142116840(player, 1)` and more checks. Returns true with a workshop, or with none when a beacon may be placed. The status byte is left as is when a workshop is found.

## Starting workshop mode

121371 queues `StartWorkshopEvent { ref, bool }` on the engine service (`145f5ce70`) while the engine is up (byte `145f5de49`). The scanner passes 0, the console and Papyrus 1. StateIdle (121316) starts only if: the reference's base (`ref+0x98`) is form type 0x1E (activator); it has WorkshopKeyword (42794); and the player is in its buildable area (73885 builds it, `140f4aa50`/`140f4aab0`/`140f4a910` test it).

**Buildable area types** (area +0x34): 0 = outpost border polygon from the location; 1 = linked collision primitives (`WorkshopLinkedPrimitive`, tested by `140f4b8c0`); 2 = radius (+0x28, from 73741) and maximum height (+0x2C) around the centre (`140f4ac50`); 3 = always inside. 73885 picks 1 if the workshop has linked primitives, **3 if its cell is an interior (cell +0x48 bit 0) or it is in a ship** (`142116840(ref, 1)`), otherwise 2 (or 0 when the location has a border). Centre = reference position plus `Workshop::ExtraData` (extra type 0xBC, as CommonLibSF says) offset at +0x60.

**Console command `StartWorkshop` (`workshop`)**, 67014, in the console table built by `1400b2160` (same table as `tcl`, `tcd`, `diel`): "Enter Workshop mode if the player is within the buildable area of a Workshop." Finder statuses: 0 started; 1 not within any workshop's area; 2 already in workshop mode; 3 nearest workshop not available (`140b6d970`); 4 in a vehicle (`14219bb40`).

**Workshop registry** (937832, walked by 73721): lock at +0x2B0, entries at +0x2C8 (0x10 bytes: handle `u32` at +4, `-1` at +8 = empty), count at +0x2D0; nearest workshop whose area contains the point.

## Creating references

`NEW_REFR_DATA`, 0xA8 bytes (console 66341 and Papyrus 118392 agree): vtable +0x00; position +0x10; angle +0x1C; scale `float` +0x28 (1.0); base object +0x30; cell +0x38 (interiors only, else null); worldspace +0x40 (63417 of the reference); source reference +0x48 (Papyrus: null); refcounted extra data +0x60; u8 flags +0x8B (persist), +0x8E (Papyrus parameters); +0x8C = 1, +0x8D = 1, `u32` +0x98 = 1. 46570 returns the handle.

**Deleting** (Papyrus `Delete`, `14206b650`): `SetDelete` (TESForm vtable slot 0x33), `1418c1ad0`, `1405a0010` (refuses spaceships), `140b3f5d0(ref, true)` (in-game flag bit 0 at +0x2C, `AddChange`), then a `DeleteFunctor` on the task queue (`141fb5540`). Too tied to the VM to call from a plugin. WorkshopAnywhere-SF 0.1.0-0.2.0 moved one reference around (`MoveTo`, 118176); 0.3.0 leaves a workshop at each place instead.

## Two systems (orientation)

**Ship builder** (hangar module editor, not the target): `SpaceshipEditor::SpaceshipEditorMenu`, states `ShipBuilderState_*`, `ModuleModeState_*`, `Spaceship3DManager`, `SpaceshipPart`; settings `[Spaceship]` `fShipBuilder*`.

**Workshop** (outposts, ship and home decoration): `WorkshopEngine` with event objects (`StartWorkshopEvent`, `NewItemEvent`, `EditItemEvent`, `RotateItemEvent`, `CommitEvent`, `CancelEvent`, `ExitEvent`, `PlaceOutpostEvent`, `ActivateItemEvent`, ...) and states (`StateIdle`, `StateUpdateSnapped`, `StateUpdateCommitSnapEdit`, `StateWait3D`); items `Workshop::SingleWorkshopItem`, `DecoratedHabWorkshopItem`, `PackinWorkshopItem`, ...; menus `WorkshopMenu`, `WorkshopBuilderMenu`, `WorkshopQuickMenu`, `WorkshopTargetMenu`; settings `[Workshop]`, `[Camera]` `fWorkshopIsoCam*`.

## Leads (not yet checked)

- Load doors: moving one leaves the arrival point of its partner (the partner's ExtraTeleport data, +0x18) at the old place. A fix would move that point with the door and mark the partner changed (`AddChange` with the door-teleport change flag, not yet found).
- Whether the game allows saving while in workshop mode (`$CantSaveNow` is shown by 90995 for status 4).
- Meaning of in-game flag 0x200 on workshop-built references: if it means "built in a workshop", it would tell built statics and pack-ins apart from a cell's own.
- Where `bOutpostAllowed` (scanner data model +0x280) is computed; the three availability callers may be all of it.
- `GetLinkedRef`'s bool parameter (the workshop code passes false for WorkshopItemKeyword).
