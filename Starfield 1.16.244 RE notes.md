# Reverse-engineering notes (Starfield 1.16.244.0)

Executable MD5 `0a73ecdc1d54b14a91818cddeb03aa9e`, image base `0x140000000`,
Address Library `versionlib-1-16-244-0.bin` (format 5, 1,274,968 IDs).

**Warning:** the commented IDs next to `{ 0 }` entries in the CommonLibSF fork's `IDs.h`
(for example `GetLock{ 0 }; // 107581`) are from an older numbering. In 1.16.244 they point to
other functions (`107581` -> `0x141c49850`, not the lock getter). Never reuse them as they stand.

**Units: Starfield's world unit is the meter**, not Skyrim/Fallout 4's ~1.43 cm unit. The defaults show it: `fActivatePickLength` 2.14 (Skyrim's 150 units / 70), `fActivatePickLength:Interface` 2.4, `fZKeyMaxContactDistance` 0.14 (Skyrim's 10 / 70). Distances, speeds and offsets ported from Skyrim mods must be divided by about 70 (DropOverhaul-SF up to 0.3.1 carried held objects 40 m away because of this).

## Method

1. Find a string the code of interest uses (console command output, setting name, Papyrus name).
2. Find the instructions that reference it (RIP-relative), and the function containing them (`.pdata`).
3. Disassemble; identify calls and globals; convert each address to its Address Library ID
   (`ID = offsets.index(address - 0x140000000)`).
4. Confirm independently: known IDs from the fork must appear where expected
   (here `PlayerCharacter::Singleton` 922868 and `ConsoleLog::Singleton` 938104 did).

`tools/sfre.py` and `tools/addrlib.py` do steps 1-3 from the raw executable, no Ghidra needed
(Python 3 with `pefile`, `capstone`, `numpy`).

Address Library format 5 file layout: a 96-byte header (format `5`, game version, `Starfield.exe` name, padding), then one `u32` offset per ID (index = ID).

**Papyrus natives** are registered with `lea r9, <function>; lea r8, <script name>; lea rdx, <function name>` before the native-function constructor (`141f32520`), so a native's implementation is found from its name string. Many `ObjectReference` natives (SetPosition, SetAngle, SetMotionType) only queue a functor to the game-thread task queue (`141fb5540`); the work is in the functor's vtable (RTTI names like `.?AVSetPositionFunctor@?A0xdff6d96f@GameScript@@`).

**Console commands** are built as 0x58-byte entries on the stack of one big init function (`1400b2160` and neighbours): name, short name, ..., help text, ..., execute function at +0x30 from the name. A command is found from its name string; its handler from the `lea rax` stored 0x30 bytes later.

**Settings defaults:** float settings are registered with the default in `xmm2` (`vmovss xmm2, [rip+...]`) right before `lea rdx, <name>`; read the float at the RIP target. Color (`a`) settings get theirs in `r8d`, often built byte by byte on the stack just before.

**SFSE `AddPermanentTask` is not "once per frame on the main thread".** Measured in game (DialogueOverhaul-SF 0.3.0 log): ~540 runs a second (about 9 per frame) on varying threads, in parallel. Code there must be thread-safe and must not assume one call per frame.

**Once per frame, confirmed in game (DropOverhaul-SF 0.3.0-0.3.1):** a jump hook at the start of the `PlayerControls::Manager` input pass (82442, see "How Dialogue Movement Enabler does it") runs once per frame (59 and 118 calls a second at those frame rates), one call at a time, though the game moves its frame work between threads (the thread ID changes from frame to frame). `MoveTo` and `SetMotionType` work from there.

**Syntax-checking a plugin without MSVC:** `zig c++ -target x86_64-windows-gnu -fsyntax-only -fms-extensions` (zig from pip `ziglang`) with the CommonLibSF and spdlog include paths. CommonLibSF's own headers report about 58 errors (static size asserts, MSVC type info: the GNU target's C++ ABI differs); only errors in the plugin's own files matter. `clang++ --target=x86_64-w64-windows-gnu` with the MinGW-w64 headers (apt `g++-mingw-w64-x86-64-posix`) works the same way.

## Locks

| ID | Address | What |
|---|---|---|
| 65051 | `140be4890` | `GetLockLevel` console command handler (prints `"GetLockLevel >> %0.f"`) |
| **64290** | `140ba0610` | `REFR_LOCK* GetLock(TESObjectREFR*)`: own `ExtraLock` (type 0x28, lock at +0x18); if none, the `ExtraTeleport` (0x29) linked reference's lock |
| **64342** | `140ba6740` | `uint16 GetAreaLevel(TESObjectREFR*, bool)`: encounter-zone level, else worldspace level map; console passes `false` |
| **45439** | `1405456d0` | `LOCK_LEVEL REFR_LOCK::GetLockLevel(const TESObjectREFR* owner) const` (lock in `rcx`, owner in `rdx`): computes the effective level as below, then tail-calls 45441 |
| 45441 | `1405457a0` | Level to `LOCK_LEVEL`: first of Easy/Average/Hard/VeryHard/Barred/Chained/Terminal/Inaccessible maxima with `level <= max` gives 0/1/2/3/7/8/6/5; otherwise 4 (Requires Key). Matches CommonLibSF's `LOCK_LEVEL` values |
| 37878 | `140347170` | Extra-data lookup by type (`ExtraDataList*`, type byte) |
| 113646 | `141eaa950` | Console print variant (next to the fork's `ConsoleLog::Print` 113647) |

When there is no owner (`rdx` = null), 45439 and the console use the player's level instead
(`PlayerCharacter::Singleton` 922868 -> `+0x98` -> `+0xE8`, ID 47237).

Layout confirmed: `TESObjectREFR::extraDataList` at 0xC8; `REFR_LOCK` flags at 0x0C (0x04 = leveled), base level at 0x0D.

Effective level (console rule): `level = base`; if leveled and `base != iLockLevelMaxImpossible`:
`level = min(99, base + GetAreaLevel(ref, false) * (int)fLeveledLockMult)`. The multiplier is
truncated to an integer (`vcvttss2si`), so the default 1.5 acts as 1.

### Lock-level settings (value IDs = setting object + 8)

| Setting | Value ID | Default | Name setting | Name value ID | Default name |
|---|---|---|---|---|---|
| iLockLevelMaxEasy | 887875 | 25 | sLockLevelNameEasy | 820329 | Easy |
| iLockLevelMaxAverage | 887878 | 50 | sLockLevelNameAverage | 820333 | Average |
| iLockLevelMaxHard | 887881 | 75 | sLockLevelNameHard | 820337 | Hard |
| iLockLevelMaxVeryHard | 887884 | 100 | sLockLevelNameVeryHard | 820341 | Very Hard |
| iLockLevelMaxBarred | 887887 | 251 | sLockLevelNameBarred | 820357 | Barred |
| iLockLevelMaxChained | 887890 | 252 | sLockLevelNameChained | 820361 | Chained |
| iLockLevelMaxTerminal | 887893 | 253 | sLockLevelNameTerminal | 820345 | Requires Terminal |
| iLockLevelMaxInaccessible | 887896 | 254 | sLockLevelNameinaccessible | 820349 | Inaccessible |
| iLockLevelMaxImpossible | 887899 | 255 | sLockLevelNameImpossible | 820353 | Requires Key |
| fLeveledLockMult | 887872 | 1.5 | | | |

Every rung is a range, read in the table's order: the first with `level <= max` wins, and anything above
Inaccessible is Requires Key (ID 45441). So a level of 180 counts as Barred. Integer and float
settings are registered at startup (`ID 36435` / `ID 36434`, value in `r8d` / `xmm2`); string
settings are static objects `{?, value char*, name char*}`. Data files can replace the values
(localized names, modded thresholds), so read them at run time.

Other settings seen: `fLockLevelBase` (obj `145ed9800`), `fLockLevelMult` (obj `145ed9820`, default -1.0),
`fLockLevelAutoattemptPoints{Novice,Average,Hard,VeryHard}`.

## Worn items, biped slots and armor addons

Confirmed offsets (constants in `src/GameIDs.h`, `GameID::Layout`). CommonLibSF's compiled layout agrees with all of them; only its offset comments were stale (written for a 0x48 `TESObject`; it is 0x50). The one real difference was the slot mask's width, fixed in the fork branch `fix/armor-biped-material-swaps`.

| Field | Offset | How confirmed |
|---|---|---|
| ARMO base classes | `TESFullName` 0xE8 ... `BGSBipedObjectForm` 0x200 ... `BGSInstanceNamingRulesForm` 0x270 | game RTTI base-class offsets |
| ARMO biped slot mask | 0x208, **u64** (CommonLibSF had u32) | the component loader reads the `BO64` subrecord as 8 bytes into the component at +8 |
| ARMO addon list `BSTArray<{u16 index; TESObjectARMA*}>` | 0x310 (size), 0x318 (data) | entries 0x10, addon at +8 |
| ARMA race (`TESRaceForm` at 0x50) | 0x58 | RTTI |
| ARMA biped slot mask (`BGSBipedObjectForm` at 0x60) | 0x68 | RTTI |
| ARMA male / female biped model (`BGSModelMaterialSwap`, 0x28 each) | 0x90 / 0xB8 | ARMA Load (ID 61147): the MOD2 branch passes `arma+0x90` and the MOD3 branch `arma+0xB8` to the model loaders (IDs 47641, 47645); later members (0x130, 0x158, 0x180, 0x1A0, 0x1E0-0x1F8) match too |
| ARMA additional races | 0x230 | follows from the confirmed layout |
| `TESModel::model` (BSFixedString) | 0x08 | setter ID 47641 writes `[this+8]` |

The worn flag is the inventory item's `flags & 7`, as in the fork. Slot numbers in the panel are bit indices (0-63).

## Material swaps

- `GetModelMaterialSwaps` (ID 47660, `0x1405F1F10`): `void (const TESModel* component, Visitor* visitor, bool create)`. Takes the global swap map's write lock, looks the component up (the key is the component's address), and if found (or `create`) calls `visitor->vtable[1](visitor, const Array*)`, then unlocks. Array is `{ u32 size; u32 capacity; BGSLayeredMaterialSwap** data }`.
- Callers: TESModel code (ID 47640) with `create = false`; the model loader (ID 47645) with `create = true` while reading swap subrecords. The mod calls it with `false` and its visitor only copies the pointers, because the lock is held during the call.
- `BGSLayeredMaterialSwap` (LMSW, form type 0xC6): entries `BSTArray` at +0x50, 0x1C0 bytes each: key material BSFixedString at +0x00, `KeyMaterialPathForm` at +0x08, `OverrideMaterialPath` BSFixedString at +0x10.
- Not done yet: the reference's own `ExtraMaterialSwap` (0xB5, XMSP) and the swaps the renderer actually applied to the loaded 3D.

## Editor IDs

Most form types in Starfield don't keep their editor ID on the form (`GetFormEditorID` returns an empty string for factions, packages, quests, material swaps and more). The engine still has them in a global hash map, which `TESForm::LookupByEditorID` (ID 47403) searches:

- **ID 883342**: pointer to the map.
- Map layout (from 47403 and its find routine, ID 35641): entries at +0x10, capacity at +0x18 (a power of two), `BSReadWriteLock` at +0x30.
- Entry, 0x18 bytes: `BSFixedString` key at +0x00, `TESForm*` at +0x08, `u32` next index at +0x10 (`0xFFFFFFFF` = empty slot; a chain ends at index == capacity).

The mod walks the map once, under its read lock, and keeps the editor IDs of factions, packages, quests and material swaps by form ID.

## Active magic effects

From the `HasMagicEffect` condition (ID 65160), which calls the list walker ID 1016564:

- `Actor`'s `MagicTarget` is at +0xD8 (RTTI; `Actor` vtable slot 0x4E0, ID 101882, returns `this + 0xD8`).
- `MagicTarget` vtable slot 8 (ID 101877, both `Actor` and `PlayerCharacter`): the active effect list is at `process(+0x150) -> middleHigh(+8) + 0x238`, i.e. inside `MiddleHighProcessData`.
- List: `BSReadWriteLock` at +0, then `{ u32 size; u32 capacity; ActiveEffect** data }` at +8 (reference-counted pointers; the walker copies them under the read lock).
- `ActiveEffect`: caster `ObjectRefHandle` +0x44 (resolved by `GetCasterActor`'s helper, ID 96315), source +0x58, `EffectItem*` +0x60 (its +0x10 is the `EffectSetting`), elapsed seconds +0x80, duration +0x84 (timer update, ID 96332), magnitude +0x88 (returned by ID 96342 when flag 0x200 is set), flags +0x8C.

## Default objects and the cosmetic toggles

Default objects are `BGSDefaultObject` (DFOB) forms whose editor ID is the default object's name, so `TESForm::LookupByEditorID` (ID 47403) finds them; `object` (+0x48) points to the target form. The hide-spacesuit and hide-helmet actor values are reached through `ActorShouldHideSpacesuitCosmeticSettlementAV_DO` and `ActorShouldHideSpacesuitHelmetCosmeticBreathableAV_DO` (names from the executable).

## Quest aliases on a reference

`ExtraAliasInstanceArray` (extra type 0x80; CommonLibSF has its type and vtable IDs but no layout). From the walkers IDs 45555 and 45566, reached through 45039/45043 (which take the reference's `ExtraDataList` read lock at +0x20 for the lookup):

- Array `{ u32 size; u32 capacity; Entry* data }` at +0x18, `BSReadWriteLock` at +0x28.
- Entry, 0x18 bytes: quest at +0x00 (checked at run time to be a `TESQuest`), `BGSBaseAlias*` at +0x08.
- `BGSBaseAlias` (from the `ShowQuestAliases` printer, ID 68500): name `BSFixedString` at +0x08, alias ID at +0x20, alias kind from vtable +0x28 (0 reference, 1 reference collection, 2 location). A quest's own aliases are at quest +0x90 (count at +0x88).

## Highlighting objects (2026-11-26)

The engine has two highlights. More Informative Console used the first in 1.4.0 and the second from 1.5.0 (not yet tested in game).

### The console's own: `aConsoleSelectedRefColor` (weak on most materials)

The game can already highlight the reference selected in the console, in the color of the INI setting `aConsoleSelectedRefColor:Menu` (`[Menu]`). Its default is 0, fully transparent, so nothing shows. The Nexus mods "Highlight Console Reference" and "ClickLight" just set it with `setini` through Console Command Runner. **In game (MIC 1.4.0), it shows on some materials (the ground, a suit patch) and barely on an NPC.**

| ID | Address | What |
|---|---|---|
| 830364 | `14591DA98` | The setting object (`SettingT<INISettingCollection>`, vtable ID 393317): `{ vtable; value; default; key }` |
| **830365** | `14591DAA0` | Its value, `u32` `0xAARRGGBB`: the same hex `setini "aConsoleSelectedRefColor:Menu" FFC6331E` takes and `getini` prints. The INI file takes `r,g,b,a` in decimal |
| 830367 | `14591DAB0` | Its key, `const char*` |
| 944389 | `1461FABE0` | `INISettingCollection*` singleton (CommonLibSF's ID is right) |
| 113588 | `141EA5E60` | The console's set-selected-reference function (`this`, new handle in `edx`, a bool in `r8b`; the current handle is at `this`+0x58) |
| 100069 | `1418C5E40` | `(manager ID 883606, NiAVObject* root, const float rgba[4])`: queues (or, on the render thread, runs) a walk that sets each geometry's 8-bit RGBA "geometry instance highlight"; alpha 0 clears it. Only while the byte at ID 935631 is set |

113588 reads the color on every selection change; if it's non-zero, it calls 100069 for the old reference with the color saved at `this`+0x5C (cleared, so: off) and for the new one with the setting's color. With 0 it does neither, so setting 0 while something is highlighted leaves that highlight on. Materials blend the instance color in themselves, which is why most of them hardly show it. CommonLibSF's `Setting` has no RGBA accessor (its value union's `a` member is private).

### The engine's object highlight: `HighlightManager` (fill and outline)

The fill and outline the hand scanner, outpost building and the crafting menus draw (render passes `HighlightMask`, `HighlightPrepare`, `GatherHighlights`, `Highlight`; settings `[Highlight]`, `aHighlight*:Workshop`, `aHighlight*:Crafting`, `aHighlightScannable*:Monocle`). It's drawn over the object's shape whatever its materials. Each user owns a `HighlightManager`:

- RTTI `.?AVHighlightManager@@`, vtable ID 400578 (only a destructor), 0x48 bytes: refcount +0x08, the set of geometry instances it highlighted at +0x18 (12-byte entries at +0x20, count +0x28), and the handle of its style in the renderer's style table at +0x40.
- **Constructor ID 48694** `(HighlightManager* storage, const Style*)`: allocates the style slot and copies the style. Each user creates its own: game init (ID 102619, from the `[Highlight]` defaults, stored at ID 936871), the crafting menus (ID 95761, from the `:Crafting` settings), and IDs 97831, 97835, 121562.
- **Style**, copied as is (0x20 bytes): fill `u32` +0x00 and outline `u32` +0x08, both `0xAARRGGBB` like the a-settings; outline thickness `float` +0x0C and hardness `float` +0x10; zeros elsewhere in every caller. Defaults: `fDefaultHighlightOutlineThickness` 1.0, `fDefaultHighlightOutlineHardness` 0.1 (value ID 820783). The weapon workbench: fill `40B3552C`, outline `FFB3552C`, thickness 1.0, hardness 0.1.
- **ID 48700** `(const u32* styleHandle, const Style*)` rewrites a style (the scanner does it every frame to pulse its outlines); objects under the manager change with it.
- **To highlight an object:** walk its 3D with **ID 126922** `bool (LocalFunction* visitor, NiAVObject* root)` (calls the visitor's slot 2 for each leaf, recursing through nodes: children at +0x138, count `u16` +0x142; holds a reference to each child while visiting it) and the visitor whose **vtable is ID 400574**: `{ vtable; Context* }`, `Context { HighlightManager*; u32 styleHandle }`. For each geometry (leaf vtable +0x50 = as-geometry; instance handle at geometry +0x1F0) it sets the instance's style (ID 48702, which records a change in the renderer's table every call) and adds the instance to the manager's set. The crafting menu (ID 97833) does exactly this; vtable ID 400572 is the matching remove visitor (`Context { HighlightManager* }`), and ID 400568 sets a style without the set (`Context { u32 styleHandle }`).
- **ID 48696** `void (HighlightManager*)` takes the highlight off every instance in the set (checking each handle is still alive) and empties it.
- `TESObjectREFR` vtable slot 0xAC returns the reference's 3D as an `NiPointer<NiAVObject>` through a hidden pointer (refcount `u32` at +8; at zero, vtable slot 1 deletes).

## Player camera and the dialogue camera (2026-11-25)

For DialogueOverhaul-SF (based on the approach of JonathanFeenstra/DisableDialogueCameraSFSE, last built for 1.7.29, which hooked `SetCameraState` and skipped `kDialogue`). In game (0.1.0-0.3.0), skipping state 17 keeps the normal camera, **but leaves the player unable to move, permanently**, when the game's Dialogue Camera option is on (see "Why skipping the dialogue camera locks the player"). During a conversation the game requests state 17 again every frame (~60/s, from several threads). **DialogueOverhaul-SF is shelved:** the vanilla option plus Dialogue Movement Enabler does what it was for (below).

| ID | Address | What | How confirmed |
|---|---|---|---|
| **937788** | `1461DD460` | `PlayerCamera*` singleton (global pointer) | written right after the `PlayerCamera` constructor call at `141a1e128` |
| 113379 | `141e89c90` | `PlayerCamera` constructor | stores primary vtable `144d04f88` (ID 459725; RTTI `.?AVPlayerCamera@@`, COL offset 0) |
| 113384 | `141e8a3a0` | Creates the camera states and stores them in `cameraStates[]` | constructs `DialogueCameraState` (vtable `144c27500`, ID 431020; alloc 0x388) with state id `0x11` |
| **113375** | `141e89940` | `void PlayerCamera::SetCameraState(PlayerCamera*, u32 state)` | `rbx = [rcx + state*8 + 0x188]`; current state at `+0x10`; special-cases current == `[+0x210]` (dialogue state) when leaving it, calling 102808 with the player; 29 callers with constant states |
| 113405 | `141e8cea0` | Starts the dialogue camera (`PlayerCamera*`, target) | fills the dialogue state (`[+0x210]`: +0x360 position, +0x37A, +0x28A), calls `141e8d410(cam, target)`, then `SetCameraState(cam, 0x11)` at `141e8cfea`; one caller |
| 102807 | `141a56fe0` | Dialogue start (player in `r15`) | reads the Dialogue Camera option (923937); sets **player `+0x208` \|= 0x400000** (`141a57a37`); calls 102602(true) (`141a57c83`), then 113405 (`141a57c94`) |
| 102602 | `141a1c480` | Sends a bool event through the source from 102601 (visitor vtable `144cbf400`, `BSTEventSource::Notify` 123824) | `true` from dialogue start, `false` from 102808 |
| **102808** | `141a57d20` | Dialogue-camera cleanup (player, bool, bool) | **runs only if the camera is in the dialogue state** (`[cam+0x10] == [cam+0x210]`); calls 102225, camera 113406, 100927(player), clears player `+0x208` bit `0x400000`, sends the event with `false`. Called by `SetCameraState` on leaving state 17 and by the settings handler (88706) when the option is turned off |
| 74555 | `140f9b8b0` | `DialogueCameraState` vtable slot 10 (its Begin): uses the "DialogueCamera Input Layer" | |
| 66916 | `140c6f020` | `ToggleControlsDriven` (TCD) console command handler | Param 0/1/2 branches; 0 and 1 call `141e90300` (camera target setter, with the player or the command's reference) |

Layout: `PlayerCamera::currentState` at +0x10 (its state id at `TESCameraState + 0x50`; 0 = first person); `cameraStates[]` (ref-counted `TESCameraState*`, count at +0x40) at +0x188; dialogue state at +0x210 (index 17); index 23 at +0x240. `TESCamera::cameraRoot` (`NiNode*`) at +0x08; camera code reads its world rotation rows at node +0x80/+0x90/+0xA0 and translation at +0xB0, confirming `NiAVObject::world` at +0x80. In first person, the camera root's view direction is its rotation matrix's column 1, negated (found by DropOverhaul-SF's calibration in game).

**Enum shift:** in 1.16.244 the dialogue state is **17**, not CommonLibSF's `kDialogue` = 16; states from there on are one higher than CommonLibSF's list.

**Stale CommonLibSF IDs (1.16.244):** `PlayerCamera::SetCameraState` 166078 -> `14323af10`, `ForceFirstPerson` 166029 -> `1432381f0`, `ForceThirdPerson` 166031 -> `143238370`, `QCameraEquals` 166081 -> `14323b1d0`, `Singleton` 878523 -> `145d8eef8`: none are the camera functions. Console Command Runner's `ExecuteCommand` 166307 and Scaleform manager 879512 are stale too (its last commit is January 2024).

Unique `.text` signature for `SetCameraState` (32 bytes, includes the 0x188 offset); the first 5 bytes (`mov [rsp+8], rbx`) are position-independent, so a hook can copy them into a stub:
`48 89 5C 24 08 48 89 6C 24 10 48 89 74 24 18 57 48 83 EC 30 8B EA 48 8B F9 48 8B 9C E9 88 01 00`

### Why skipping the dialogue camera locks the player

With the Dialogue Camera option on, dialogue start (102807) sets player flag `0x400000` (`+0x208`) and sends the bool event with `true`, then asks for the dialogue camera. The only code that undoes both is 102808, and it does nothing unless the camera is in state 17. A hook that drops the state-17 request leaves the flag set and the event at `true` for good: the player can't move during or after the conversation (in-game result with DialogueOverhaul-SF 0.3.0; Feenstra's 1.7.29 plugin had the same problem and ran `player.ToggleControlsDriven 1` on dialogue close). **Use the game's own Settings > Accessibility > Dialogue Camera = off instead**: the game then skips the close-up itself.

## Dialogue controls and input (2026-11-25)

**Input-enable layers are not what blocks walking in conversations with the camera option on.** DialogueOverhaul-SF 0.3.0 logged, 30 frames into a conversation (option on): enabled user flags `FFFFFFBF` (only fighting off), so walking was enabled; force-enabling walking/looking/jumping/sneaking (`0x483`) and running/sprinting (`0x500`) changed nothing.

- **`BSInputEnableManager`** (singleton ID 938036, `1461DF328`): CommonLibSF's layout is right for 1.16.244. Cache lock (`BSSpinLock`) +0x88, enabled user flags +0x90, enabled other flags +0x94, force-enabled user flags +0x98, force-enabled other flags +0x9C, layer lock +0xA0. CommonLibSF's `BSSpinLock::Lock` (123819) is the function the game calls, and `Unlock` (35630, takes `BSSpinLock**`) is the same code the game inlines.
- The console command **`DumpInputEnableLayers` (`diel`)**, handler ID 66982 (`140c77c60`): "Dumps all currently used input enable layers to the console". It prints "Force-enabled controls:" (from +0x98/+0x9C) and "Layer-disabled controls:".
- `EnableUserEvent` (63121, `140b21940`): `(layer*, flags, bool enable, sender)`; it runs its update through ID 124231. Layers are allocated with `AllocateNewLayerImpl` (124211) or the wrapper ID 124210 (`1422f6d10`), each with a debug name.
- **Dialogue menu** (ID 90371, `141591490`): allocates "DialogueMenu Input Layer" (menu + 0x688), disables user flags 0x40 (fighting), then, **only when the Dialogue Camera option is off**, also 0xD61 (walking, POV switch, fighting, menu, jumping, bit 11).
- **Dialogue Camera option** (bool, ID **923937**, `145F467F0`, .bss; 1 = on): the game's Settings > Accessibility > Dialogue Camera toggle, which update 1.11.36 added. Its object is ID 923936 (vtable with an on-change callback at +0x10; value at +8). The settings handler (ID 88706) writes it; turning it off mid-dialogue calls 102808. The settings menu builder (ID 88735) creates it as item `0x4A` (`$Dialogue Camera` / `$Dialogue Camera Desc`).
- Other dialogue-related layers: "Post-Dialogue Attack Delay" (ID 90370; disables 0x40), "SceneActionDialogue Input Layer" (ID 67836), "DialogueCamera Input Layer" (ID 74555).
- Other named layers (for later): Workshop Message, Favorites Menu, Console/old script system, Animation objects, ShipActionCameraState, Workshop Camera, Activation Handler Disable, Toggle POV, Cruise Mode Arrival, MonocleMenu, PhotoModeMenu, Scope Menu, SpaceshipHudMenu, Workshop Menu, Far Travel, Waiting for wait menu.

### How Dialogue Movement Enabler does it (RoseEden30/DialogueMovementEnabler, 1.1.1, 2026-10-21, GPL-3.0)

Works only with the Dialogue Camera option **off** (it stays inactive when the option is on). **Confirmed in game (2026-11-25):** with Dialogue Camera off and W/A/S/D unbound from the Menu Up / Down / Left / Right actions in the game's control settings, it gives movement during conversations and the movement keys no longer choose lines. All its IDs check out in 1.16.244:

| ID | Address | What |
|---|---|---|
| 460296 | `144d08418` | `DialogueMenu` vtable (RTTI `.?AVDialogueMenu@@`); slot 7 = 113829 (`141eb8b70`), the menu's open handler |
| 938423 | `1461E2320` | `DialogueMenu*` instance pointer (its input layer at +0x688) |
| 433847 | `144c43f70` | `PlayerControls::Manager` vtable (RTTI `.?AVManager@PlayerControls@@`); slot 1 = **82442** (`1412c5730`), `PerformInputProcessing(this, InputEvent* head)`. The manager (constructor ID 82438) has base vtables at +0, +0x10, +0x20 ... +0x50; its singleton pointer is ID 938464 (`1461E23E0`) |
| 937580 | `145FD9B80` | `UI*`; byte `+0x539` is 0 while a menu blocks gameplay input |
| 938003 / 469954 | | `ControlMap*` and its vtable (`.?AVControlMap@@`); context table at +0x10, index 0 = MainGameplay; per device (4) `{ u32 count; u32; KeyMapping* keys }`; `KeyMapping` 0x28 bytes: `BSFixedString userEvent` +0x00, `i32 key` +0x08, `i32 modifier` +0x0C (0xFF = none) |
| 116731 | | Papyrus `Actor.GetSitState` (used to keep a seated player seated) |

1. After the dialogue menu's open handler, it re-enables walking (and optionally jumping, POV switch) on the menu's own layer (`EnableUserEvent(layer, flags, true, Menu)`).
2. **The key part:** while a menu is open, key events carry the menu's user-event names (W/S arrive as menu navigation), so `PlayerControls` ignores them. Its `PerformInputProcessing` hook renames each `IDEvent` whose device and key match a MainGameplay binding to that binding's name (`Forward`, `Back`, `StrafeLeft`, `StrafeRight`, `MoveUp`, `MoveDown`, `Move`, `Run`, `Sprint`, `ToggleAlwaysRun`, `Jump`, `Sneak`, `TogglePOV`, `ZoomIn`, `ZoomOut`) and clears its `disabled` byte (4 = disabled) before calling the original. Only while UI `+0x539` != 0. The renaming doesn't keep the dialogue menu from reading the same keys: that takes unbinding them from the menu actions.
3. Extras: ends the conversation past a distance (19 m by default), drag/edge/free look.

Its vtable hooks check the slot still holds the original function before installing: another plugin that hooks the same vtable slot first makes it refuse ("PlayerControls not recognized"). Hooking `PlayerControls` input elsewhere should patch the function body, not the slot. Its in-game success also confirms CommonLibSF's `InputEvent`/`IDEvent` layout (`next` +0x18, `strUserEvent` +0x28, `idCode` +0x30, `disabled` +0x34) for 1.16.244.

`PerformInputProcessing` itself (82442): resets the movement input (+0x58..+0x6B) and adds the frame time (global at `145FBF9A8`) to a timer at +0xAC before reading the events; one call per frame, confirmed in game. It starts with 22 position-independent bytes, the first 5 (`mov [rsp+18h], rbx`) copyable into a stub:
`48 89 5C 24 18 55 56 57 41 56 41 57 48 83 EC 20 48 8B FA 48 8B F1` (not unique in `.text`: check it at the known address, don't search for it).

### Keyboard and mouse input devices

- The game reads both with Raw Input (`RegisterRawInputDevices` in ID 99374: keyboard usage 6 and mouse usage 2, **flags 0**, so Windows still gets normal messages and `GetAsyncKeyState` works). Raw input is read in ID 124052 (`1422d7a00`).
- **Keyboard** (`BSPCKeyboardDevice`, vtable `144d5b938`): key state is a byte per Windows virtual-key code, current at device +0x180, previous at +0x80 (Shift split into left/right with `MapVirtualKey`, numpad keys remapped by NumLock). Its poll (ID 124263, vtable slot 2) sends a `ButtonEvent` every frame for each key that is down or was down last frame: **`idCode` = virtual-key code**, value 1.0 down, 0.0 released.
- **Mouse** (`BSPCMouseDevice`, vtable `144d5ba28`): ID 124260 sets button bits at device +0x81 from the raw flags (bit 0 left, 1 right, 2 middle, 3 and 4 the side buttons) and the wheel at +0x82; the poll code at `1422fad30` sends a `ButtonEvent` per button that is down or was down last frame: **`idCode` 0 left, 1 right, 2 middle, 3 / 4 side** (left/right swapped when a game flag at `145FAE600` is set), wheel `0x800` up / `0x900` down.
- So a Windows key code from settings (as OSF Settings stores them; "MOUSE3" = `0x04`) maps to keyboard `idCode` unchanged, and `0x01/0x02/0x04/0x05/0x06` to mouse codes 0/1/2/3/4. DropOverhaul-SF 0.3.1 confirmed in game that both its sources (these events and `GetAsyncKeyState`) see the side button (`0x05`). On the mouse used for testing, the middle button reached neither.

## Objects: crosshair target, moving, physics (2026-11-25)

For DropOverhaul-SF (a Starfield take on Skyrim's Object Manipulation Overhaul). **In game:** 0.1.0-0.3.0 never reacted to the pick-up key (0.2.0 relied on OSF Settings key presses and an SFSE task; 0.3.0 polled `GetAsyncKeyState` from the frame hook, with the middle mouse button, which didn't register). **0.3.1 picks up and puts back objects correctly** (`GetActivatePickRef`, `SetMotionType`, `MoveTo` and the reference's position all confirmed), but carried them 40 m away because its distances assumed Skyrim's units; 0.4.0 measures distances and speed in meters.

| ID | Address | What | How confirmed |
|---|---|---|---|
| **938422** | `1461E2318` | `ViewCaster*` (global pointer to the static ViewCaster, ID 950058 at `1482D7B60`) | set in game init (ID 102619, `141a1e15c`) right after the PlayerCamera; vtable `144c44568` (RTTI `.?AVViewCaster@@`) |
| **82616** | `1412e2680` | `ObjectRefHandle* ViewCaster::GetActivatePickRef(ObjectRefHandle* out)`: returns `+0x10` under the lock at `+0x50` | 18 engine callers; in game |
| 82617 | `1412e2740` | Same for `+0x14` (a second target handle; 2 callers) | |
| 82615 | `1412e2580` | Copies the update data: hit position `+0x40` (`NiPoint3`) when `+0x4C` is set, `+0x10` handle, `+0x20`/`+0x28` | |
| 82613 | `1412e2490` | Resets: `+0x10..+0x1C` = invalid handles, `+0x20/+0x28/+0x30` = 0, `+0x34` = FLT_MAX (distance) | |
| **944496** | `1461FAE90` (.bss) | `u32` invalid `ObjectRefHandle` value, set at startup | passed as MoveTo's target handle by the SetPosition/SetAngle functors |
| **118176** | `142062f50` | `MoveTo(TESObjectREFR*, const ObjectRefHandle& target, TESObjectCELL*, TESWorldSpace*, const NiPoint3& pos, const NiPoint3& angle)` (0xA49 bytes; actors go through ID 101064) | called by SetPositionFunctor/SetAngleFunctor apply (IDs 118197 / 118200); in game |
| 118468 / 118440 | `1420810e0` / `14207f690` | Papyrus `ObjectReference.SetPosition` / `SetAngle`: queue `SetPositionFunctor` (vtable `144d39e10`) / `SetAngleFunctor` (`144d39e78`); slot 4 = type id (6 / 7), slot 5 = save, slot 6 = load, slot 7 = apply | |
| 118463 | `1420809a0` | Papyrus `SetMotionType(int, bool abAllowActivate)`: accepts only 1 (dynamic) and 2 (keyframed); queues `SetMotionTypeFunctor` (vtable `144d3a460`, run = slot 1, ID 118460) | |
| **125023** | `142357d20` | `bool SetMotionType(NiAVObject* root, u32 type, bool, bool, bool)`: the functor calls `(root, type, true, false, !abAllowActivate)` | returns false early if the 3D has no physics (check via ID 128205); in game |
| **38044** | `140353250` | `bool (TESObjectREFR*, u32 mask)`: `LOADED_REF_DATA` flags (`ref+0xB8` -> `+0x20`) under its lock; SetMotionType requires mask 1 | |
| **147423** | `142be6710` | `void (PhysicsOwner*, bool)`: wakes the bodies; the functor calls it after switching to dynamic | |
| 118235 / 118277 / 118327 / 118356 / 118385 / 118394 / 118447 / 118486 / 118487 | | Papyrus `ApplyHavokImpulse`, `EnableNoWait`, `GetSafePosition`, `Is3DLoaded`, `MoveTo`, `PlaceAtMe`, `SetScale`, `StopTranslation`, `TranslateTo` natives | name strings |
| 117391 | `14200bcb0` | Papyrus `GetPlayerGrabbedRef` native (the vanilla E-grab target) | |
| **86800** | `1414915a0` | `BSTEventSource<ShowHUDMessageEvent>*()`; Papyrus `Debug.Notification` (ID 117311) sends `{ BSFixedString text; BSFixedString sound (empty); u16 1 }` through `BSTEventSource::Notify` (123824) | CommonLibSF has this ID as `ShowHUDMessageEvent::GetEventSource`, without a layout; its `HUDNotificationEvent::GetEventSource` is 0 |

SetMotionTypeFunctor's run, step by step: get the 3D through `TESObjectREFR` vtable slot **0xAC** (`NiPointer<NiAVObject> Get3D()`, returned through a hidden pointer, `rdx`); require `38044(ref, 1)`; `125023(...)`; `ref->AddChange(4)` (vtable slot 0x17); then walk up from the root (`NiAVObject::parent` +0x38): a node with bit 14 of its flags (+0x118) set holds the physics (its vtable slot 7 returns an object with the ref-counted owner at +0x180); a node whose vtable slot 14 returns non-null ends the walk. For dynamic, `147423(owner, true)`; for keyframed, `owner+0x70`'s vtable slot 8.

Layout (game code): `TESObjectREFR` angle +0x80, position +0x8C (`OBJ_REFR` at +0x80), parent cell +0xB0, `LOADED_REF_DATA*` +0xB8 (3D at +0x08), form ID +0x28, form type +0x2E (0x4B = actor). **`TESObjectCELL`: the interior flag is at +0x48 and the cell data at +0x58** (CommonLibSF says `cellFlags` +0x40: 8 bytes off); an exterior cell's worldspace is at +0x110.

### Hold Activate and the physics pick (2026-12-24)

For Grab Props SF 0.1.0 on Steam 1.16.244.0. **In game:** the earlier LodgeGrabTest.esm experiment worked for the player. It pointed three placed refs at new MISC forms using the same models. **First live DLL launch confirmed.** SFSE loaded GrabPropsSF 0.1.0 and the plugin logged `Ready` with all 112 models. This confirms installation of the hook. The plugin keeps the original MSTT and supplies a target only during a grab attempt. Aiming alone produces no HUD prompt and no `hold:` log line. Target selection and the physics grab still need a live test.

| ID | Address or offset | Evidence |
|---|---|---|
| 82176 | `1412B7D50` | Activate handler. Checks button value and elapsed hold at +48/+4C, reads `fZKeyDelay:Controls` (915151), calls 102774 at +14A and +250. Checks player +F54 after the call. Calls 102780 at +5BD for release. |
| 102774 | `141A4DBF0` | Native grab attempt. At +70 calls 82615 with ViewCaster (938422) and a 32-byte result at rsp+48. Checks the hit, resolves the reference, examines body state and compares mass with `fGrabMaxWeightWalking` (908177) or the ragdoll limit (908180). Calls 102778 at +6CC. |
| 82615 | `1412E2580` | Reads the pick under the ViewCaster lock. The caller's result has scene-space XYZ +00, handle +0C, node +10 and a second pointer +18. The two pointers come from ViewCaster +20/+28. 82616 only returns a handle. |
| 102778 | `141A4F060` | Starts the regular physics grab. In the observed path, writes the handle to player +DA4 and the grab state to +F54. 117391 reads +DA4. |
| 63989 | `140B91BF0` | Handle getter with a this-adjustment. Pass **ref +60** as the first argument. The function subtracts 60 hex, uses the lookup at +24, writes a 32-bit handle and a tag byte to the output. Round-trip through 35638 and release the temporary strong reference with 38742. |

**Hook boundary.** The one call at `141A4DC60` (102774 +70) is on the grab path. Grab Props calls the original 82615, then offers a new local pick only for a matching dynamic prop. A different valid activation handle wins. No change to ViewCaster's shared target, the global activation filter, the input pass (82442), or the base form. Check the call destination and surrounding instructions before installing. Avoid converting all MSTTs. This type also includes traps, effects and ship parts.

**Physics ray.** Drop Overhaul SF's later surface-placement code provides a working reference for the hknp query. In 82620 the engine calls 125018 at +1C1C and 63285 at +1D32. For a closest hit, initialize a zeroed, 16-byte-aligned 0x110-byte pick buffer, use 36866 on its result at +70 and leave the collector at +F0 null. Set the filter hint at +10, query fields at +20, start/delta/inverse at +30/+40/+50, layer mask at +E8 and flags at +100. Honor the skip byte +102. Release the world wrapper stored at +E0 with 156224, including on failure. Use 44831 on interior cell extra data (+50) or the exterior world via 938080.

- The grab routine takes its camera node from `(*936470)+80` and reads translation +B0 and forward +80/+84/+88. Work in scene coordinates. The normal range comes from 915607 (`fActivatePickLength:Interface`, default 2.4 m). At 102774 +17C..+1A4 the game reads the camera state via 937788, adds state +268 if the state ID at +50 is at least 0x14.
- Hit XYZ is at pick +70, body ID +B8 and collision filter +CC. Use the low 7 bits for the layer. Test the body ID through slot 11 on wrapper +20, get the body through slot 14. ID 125405 tests byte +54 on the body against mask 5. Collision object at body +98, slot 39 returns the owner, owner +10 is the scene node. Pass that node to 63285 to resolve the placed ref.
- **MSTT layout:** 59718 writes type 2C at +2E, the model component vtable (410414) at +E8 and the data byte at +1C0. The path's BSFixedString is at +F0. The destructible component is at +178 with data at +180. For this build the actual model and data offsets are eight bytes later than the older header comments.
- The baseline list is 112 exact mesh paths matching 127 Starfield.esm MSTT forms. The default rules exclude 123 vanilla placements with an attached VMAD. A path match also covers mod-added copies. It cannot identify every script or quest alias added by another plugin.

**Field test.** Disable LodgeGrabTest.esm and use a save from before that experiment. Stand close in first person with the scanner and console closed. Aim directly at the prop and **hold Activate even when the HUD is blank**. With `Debug=1`, check `GrabPropsSF.log` for `hold:` lines after trying both a prop and a loose mug. In the Lodge basement compare open bin `001518DB`, filing box `001518E4`, ladder `001518D8`, a mug and a wall. Confirm the three bases still show MSTT, a tap does not take them, and a hold moves and releases them. A logged submission only confirms target selection. Verify the actual grab separately.

### Grab Props SF 0.2.0 inventory and cell attachment (2026-12-24)

**Status.** The 0.1.0 DLL loaded in game. The initial test stopped at the blank HUD before any hold. That build deliberately left tap activation unchanged. The 0.2.0 inventory build replaces its grab hook with a cell listener and adds `GrabPropsItems.esm`. Only the earlier three-reference LodgeGrabTest.esm has a confirmed live pickup result. The new build has passed offline checks. Its HUD, hold, tap, drop, save and reload behavior still need an in-game test.

**What changed.** A small master (TES4 flags 0x101, Starfield.esm as sole master) defines 127 new MISC records for 112 previously reviewed meshes. Local IDs 800–87E are stable, with filing box 800, stepladder 801 and open bin 802. Exact base matching retains variants with different material lists. The ESM contains one MISC group and zero overrides. Preserve the item master on saves that use these forms. The DLL changes the loaded reference's base in memory before the cell attaches. It does not patch input, the native grab call or UI code. Other runtime users can see the changed base. It may affect quest conditions, scripted props, ownership interactions, material variants and stacking.

| ID | Checked behavior on 1.16.244.0 |
|---|---|
| 46117 | CellAttachDetachEvent getter at `140586340`. Returns source 945360 at `14620FC88`. The initialization at +71 uses vtable 399392. The older getter number in the header comment is stale. Register the sink via 123821 after SFSE PostPostDataLoad (type 3). |
| 62768 | At +61 the event is {cell pointer at 0, 32-bit phase at 8}. +6C gets the source and +8F calls 123824 with phase 0 before attachment. +31C/+33F sends phase 1 afterwards. The visitor at 399336 slot 2 calls sink slot 1 with the event pointer and source. 62770 sends 3 and 4 for detach on this build. Only use phase 0 for the conversion. |
| 62768 | +192/+1A0 locks cell +118 using 123863. The reference BSTArray starts at +80 with size, capacity and pointer at +88. +297 unlocks with 35983. 0.2.0 acquires the same write lock during the pre-attach pass. |
| 63144 | REFR vtable 413258 slot 11 hex. At +C68..+C95 the load path stores the base at +98, increments the new TESForm's packed count at +08 by `0x80000200001` and releases the old form with 38742. 0.2.0 retains first, compares and exchanges only the expected old pointer and releases the appropriate form. 63400 (SetObjectReference, slot F7) can clear extra data and flag change 80 hex on a live reference, so avoid it for bulk changes. |
| 61464 / 59718 | MISC primary vtable 411780, model component 411762 at +F8, model string +100, type 28 hex. MSTT primary 410416, model component 410414 at +E8, string +F0, type 2C. Validate types and expected model paths before assignment. |
| 937572 / 47401 | Read TESDataHandler's small file array at +1590. Resolve the companion via file name +38 and small index +21A. Check runtime ID `0xFE000000 \| (smallIndex << 12) \| localID` via TESForm lookup. A missing master or failed catalog check leaves the listener inactive. |

**Coverage and testing.** 42,901 vanilla placements matched before filtering. The reviewed load order touched 265 of them. 9,546 references are excluded by ID, including scripts, enable parents, links and workshop associations. Additional runtime filters cover disabled, deleted, destructible and FF-generated objects. The exclusions cannot cover all mod scripts or quests. Mod-added MSTT bases sharing a supported path can fall back to the first variant. The default scope covers the full catalog. `LodgeOnly=1` limits the test to the three original placements. Mutagen independently read all 127 items. The simulated host checked mappings, exclusions, invalid catalogs, repeated attach and reference count balance. Both local Steam .244 executables passed the 14 binding and instruction checks.

**Live test.** Disable the old ESM and 0.1.0. On a separate pre-test save, enable the 0.2.0 DLL and item master, enter the Lodge and check `GrabPropsSF.log` for `Ready`, `Pre-attach cell=0006BB29` and `Assigned ref=001518DB`. Confirm a MISC base and the native Take or Steal prompt. Try holding E, releasing, taking a permitted item, saving in a new slot, reloading and dropping it. Check for duplicates and compare a normal mug. The new build has no hold log.

### Grab Props SF 0.3.0: more props, mesh physics and add-on indices (2026-12-24)

**Status.** Source, item table and scan tools: [GrabPropsSF](https://github.com/drvictorvs/GrabPropsSF). Offline only: full scan of the installed plugins and mesh archives, simulated host, checks of the built ESM. No game code IDs changed from 0.2.0. In game the plugin loads, finds all four add-ons and converts refs (Lodge: 124, of which 17 are new props). Holding and taking the new props is not confirmed yet.

**Which MSTT can be a loose item.** The catalog has 254 of the 1,771 MSTT in Starfield.esm, plus 27 from Shattered Space and SFBGS050. All of them pass these checks:

- Record flags 0 and `DATA` = 4, no `VMAD`, no `DEST`. Explosive tanks (`TRP_*`) fail this. Record flag 0x02000000 marks larger obstacles (floor cleaner, industrial crates).
- Every Havok body in the mesh is dynamic and on collision layer 4 (clutter). A fixed body next to dynamic ones means built-in furniture with moving parts (cabinets, toilets, server racks). Layer 29 is ship parts, asteroids, space junk and star station pieces.
- Several dynamic bodies are normal for hinged props (stepladders, bucket handles, microwave door). Vanilla does the same: MISC `Broom_03_SwapToMovableStatic` uses the two-body `ih_broom_03.nif`.

**Reading physics from a NIF.** `bhkPhysicsSystem` holds a Havok tagfile (`TAG0`; section sizes are big-endian, low 24 bits). In `DATA`, the u32 at +56 is the `ITEM` index of the body array. Each body is 192 bytes: collision filter u32 at +16 (layer = low 7 bits), motion type byte at +40 (0 static, 1 keyframed, 2 dynamic), mass float at +112. All 1,456 meshes with physics parsed this way, and 252 matched an earlier separate reading.

**Model bounds.** A Starfield `BSGeometry` stores its bounding sphere (4 floats), then box center and half-extents (6 floats) right after the NiAVObject fields. Walked through the node transforms, this gives the record's `OBND` to within 0.1 mm at the median over 127 props. Human bones and three alien skulls have an all-zero `OBND` in the game data, so the items use computed bounds.

**Form IDs of official add-ons.** ShatteredSpace, SFBGS00D and SFBGS050 are full masters. SFBGS003 is a medium master (`FDxxyyyy`: index in bits 16-23, 16-bit local ID). To find an index at run time with only the calls 0.2.0 already uses, look up one known MSTT local ID (47401) under every index and check form type and mesh path. This needs no layout for the full or medium file arrays.

| Add-on | Local ID used | Mesh |
|---|---|---|
| ShatteredSpace.esm | 0E426A | `sfbgs001_cremationurn01.nif` |
| SFBGS003.esm (medium) | F52F | `sfbgs003_hope_riser_b.nif` |
| SFBGS00D.esm | 011BC6 | `fireextinguisher01hulk.nif` |
| SFBGS050.esm | 09C7C2 | `sfbgs050_terranarmada_robotpart01_arm_l_movablestatic.nif` |

**Exclusions.** 14,877 base-game and 3,861 add-on placements are skipped: `VMAD`, linked refs, enable parents, activate parents, pack-in, ship blueprint and workshop fields, plus persistent refs. 0.2.0 checked only Starfield.esm IDs and converted about 2,450 such add-on placements. Placements added by other mods still have no list.

**Statics (STAT) survey.** Starfield.esm has 20,607 STAT. Only 88 use a mesh whose bodies are all dynamic on layer 4, placed 1,635 times (desk lamps, loose books, single sheets of paper, human bones, conference phones). About 15,200 have one fixed body (motion type 0) on layer 1. In the Lodge (cell 0006BB29) 5,246 of 7,069 placed refs are STAT, and 8 of those have a dynamic mesh. Closed versions of loose props are often fixed statics while the open ones are MSTT: `cardboardbox01.nif`, `storagebina_02.nif`, `wastebarreldrum_01.nif`. Pointing such a ref at a MISC with the same mesh would not make it movable, since the mesh's own body is fixed; that needs a mesh with a dynamic body. Bethesda did this for Shattered Space's floating props (`sfbgs001_storagebina_02.nif` and others under `dlc001\oracle\floatingobjects`). Not tested: whether a STAT ref can be switched to MISC before attach the way MSTT can.

**Static records and making a fixed mesh movable (works in game for 12 kinds of object in the Lodge).** `BGSMovableStatic` derives from `TESObjectSTAT`: STAT has primary vtable 411800, `BGSModelMaterialSwap` 411796 at +E8 (path string +F0) and form type 0x29 (written by the constructor, 61490), and no destructible component. Fixed bodies differ from movable ones in motion type (0), layer (1), motion properties (index 0xFFFF), mass data (none) and body flags (0 against 138), and most use `hknpCompressedMeshShape` or `hknpLodShape`, which can't be dynamic. The game's plainest movable body is a 15-item tagfile around one `hknpBoxShape` (for example `packagedfood_carrot.nif`). Only its numbers depend on the prop: with outer size s, radius r = 0.00866 and center c, the hull is s/2 - r, volume is the outer box, inertia per kg is 1.5 times the solid box, `maxAllowedPenetration` is 0.33 times the smallest half size, and the compressed mass properties assume 1000 kg per cubic meter. This reproduces all 24 such boxes in the game to rounding. In the NIF, movable props have `BSXFlags` 66 (fixed: 2) and usually the collision object on the root node.

**Statics on a larger scale (2026-12-24).** Findings from picking 398 kinds for Grab Props SF 0.4.0:

- Of the 363 fixed meshes, about half use a convex, box or compound shape, and the rest a triangle mesh (`hknpCompressedMeshShape`, alone or inside `hknpLodShape`).
- 36 have a loose twin in the game with the same bounds, mostly `*_static.nif` beside a havok version, or `sfbgs001_*` in `setdressing\dlc001\oracle\floatingobjects`. The twin's whole `bhkPhysicsSystem` block can be copied when its collision object is on a node without a transform.
- Bounds are not stacking heights. Stackable crates (`CrateStackable[AB]_0x`) are 0.92 tall but stack at 0.66, and their pallets are 0.15 tall but carry the crate at 0.10, because the rim goes around the next one. A box as tall as the bounds would overlap it.
- Assembled objects are separate statics that overlap: flood lamp heads on tripods, mech parts, skeleton parts, trash inside `*_Empty` cans, plants in `*_Empty` pots. Making them loose one by one would push them apart.
- References defined by the medium plugin SFBGS003.esm have top byte `FD` in its own file, not the number of its masters.

**Turning a frame with loose drawers into one body (2026-12-25, not tested in game yet).** `IH_*` carts are MSTT with a fixed body for the frame (motion type 0, layer 1) and a loose body per drawer, joined by `hkpPrismaticConstraintData`.

- When the frame's shape is a `hknpCompoundShape` of convex parts, it can move as it is. A triangle mesh can't.
- Mass distribution of a loose compound: center, volume and inertia of a box around the shape's AABB, inertia times 1.5, axes identity. It fits all 343 loose compound bodies in the scanned meshes. The parts' own mass properties are not added up.
- Tagfile: an array takes its length from its `ITEM` entry, so keeping one body means pointing that entry at one 192-byte record with count 1. `PTCH` lists every offset that holds an item index, grouped by type, and never lists null pointers. An emptied array or pointer is 0 and must leave `PTCH`. Items that nothing refers to have to go, and the rest be renumbered (`DATA` itself can keep the gaps). The section sizes of `ITEM`, `PTCH`, `INDX` and `TAG0` follow.
- A drawer's body record already has the flags (138), layer and mass distribution pointer of a loose body, so it is easier to give it the frame's shape than to change the fixed record.

### Containers: contents, the quick-look panel and dragging (2026-12-24)

Read in the executable for Grab Props SF. Taking empty crates through the panel works in game (nine crates in the Lodge). Turning a dropped crate back into a container, and its contents after a reload, are not tested yet.

| ID | Address or offset | What |
|---|---|---|
| 61316 | `140A84060`, +F1 / +11E / +24B | CONT constructor. Primary vtable **411665**, form type **0x24**, `TESContainer` at +E8 (411660), name at +100, model component at **+110** (vtable 411656, path string +118), open/close form at +150 |
| 63152 / 63153 | REFR slots 0x780 / 0x788 | Create / delete the ref's `BGSInventoryList` (vtable 400511). Pointer at **ref +A0**, read-write lock at +A8. Null until something needs it; readers build a temporary list from the base's container component (63149, 63734) |
| - | `BGSInventoryList` | Items: `BSTArray` at +28 (size +28, data +30, stride 0x28). An entry's stacks: `BSTArray` at +10 |
| 63187 | REFR slot 0xD8 (load) | Change flag 0x80: reads the base form first and sets it (slot 0x7B8). Flag 0x20 or 0x8000000: creates the inventory **whatever the base type is** and loads it. 63388 afterwards skips refs whose base has no container component |
| 63380 | `140B47920` | `ActivateRef`. Calls the base's vtable slot **0x2A0** at +D44 with `{ref, activator, object, count, flag}` |
| 61029 / 61326 | slot 0x2A0 | Activate for items (calls the actor's slot 0xAD0, pick up) / for containers (opens the menu through 113663) |
| 102688 / 102689 | `141A36560` / `141A368A0` | Player: activate what the crosshair has / activate a given ref (`Actor*`, `NiPointer<REFR>*`) |
| 436935 | `144C5C348` | vtable of `HUDRolloverActivationQuickContainerListener`. Slot 0x40 (86556) fills a button, slot 0x48 (86557) handles a press. Ref handle at +48, container handle at +70 |
| 64118 | `140B994D0` | `BSTEventSource<TESContainerChangedEvent>*()` -> 838299 (vtable 413803). Event: from +0, to +4, base +8, count +C (form IDs, `i32`), **ref form ID +10** (set when an item is dropped into the world), reason +20 |
| 64151 | `140B9A340` | `BSTEventSource<TESObjectLoadedEvent>*()` -> 838433. Only sent for refs that pass 63310 (a flag on the ref or base, or certain extra data), so not for ordinary items |
| 116856 -> 100547 | | Papyrus `IsSneaking` native and the function it calls |

- **The quick-look panel has two buttons.** 0 is Take (or Steal) and takes what is listed; 1 is Transfer and opens the full menu directly, without `ActivateRef`. Take is switched off when the container is empty. Button data values: enabled at +60, visible at +A0, each `{vtable, owner, ..., value at +18}`; after changing one, call its slot 0x48 with `true`.
- **Dragging has no check on form type.** 102774 needs an activation target with a loose body that weighs less than `fGrabMaxWeightWalking` (default 100; `fGrabMaxWeightRunning` 50). Its own ray (125119) only hits cloth, so an MSTT or STAT is never a target. `XenofreshContainer01` (0003EC4D) is a vanilla container with a loose 40 kg body.
- **A plain mesh works as a container record.** `SFTER_Loot_Space_MG02_Logs_TerranArmada_01` (SFBGS050) uses `DeskStandard01.nif` with no animation component: `EDID OBND ODTY FULL MODL FLLD COCT CNTO DATA NTRM STOP WED0 WED1`. `NTRM` is 0038D14B on most containers.
- **Approach used by Grab Props SF 0.4.0:** a STAT is switched to a CONT before the cell attaches. For an empty crate, slot 0x40 turns Take back on and slot 0x48 switches the base to a MISC and calls 102689, so the game's own pick-up runs. On the inventory event for a drop, the new ref's base goes back to the CONT and change flag 0x80 is set.

### Grab Props SF 0.5.0 and save-created props (2026-12-26)

- **Diagnosis.** In the Undisclosed Research Laboratory the [0.4.1 pre-attach filter](https://github.com/drvictorvs/GrabPropsSF/blob/62f366b84f851a5bb487fc9f636329ec94a2462c/src/GrabPropsSF.cpp) skipped all references whose high byte was `FF`. The log showed `Pre-attach cell=FF078D38 refs=8462 converted=0` with 683 catalog entries ready. All six pictured bases were already mapped. The cell and reference IDs belong to that save.
- **Matching in the local 0.5.0 test build.** Set `GeneratedRefs=1` and `ModPlacements=1`. Leave `ModBases`, `FixedObjects` and `Containers` enabled for full coverage. At pre-attach the DLL checks the original plugin and local base ID, form type and mesh. It resolves the add-on's load index at runtime. Only 76 Starfield and nine Shattered Space bases qualify for the FF exception. A generated ref with an existing inventory at +0xA0 is skipped. Static placement exclusion lists cannot prove that a generated ref has no quest or script dependencies. Set `GeneratedRefs=0` to disable the exception.
- **Scope.** 13 waste drums and lids, 17 utility carts, six loose cart bins, 30 storage bins and parts, and 19 cardboard boxes and parts. Utility carts offer drag and storage only, even when empty. With `Containers=0` they stay unchanged. Loose cart bins can still be taken. Excluded the scripted explosive test barrel and tape residue.
- **Lab regression cases.** `WasteBarrelDrum_Open01` (002366C7) maps to an item. `IH_UtilityCart03A` (00137E46) maps to storage. `StorageBinA_01` (00237543), `_02` (00237542), `_03` (00237541) and `CardboardBox03` (00125AA3) map to containers that can be taken when empty.
- **Persistence and physics.** The DLL swaps the reference's base under the cell lock. Other runtime consumers can see that swap. Moving or taking objects and changing contents can affect saves. The light master has 706 new MISC and 65 new CONT records, with no CELL, WRLD or REFR overrides. Some new meshes use simplified collision. Drawers and lids move with their frames. The open long-bin lid lacks separate collision.
- **Verification.** Rebuilt from the source archive for Steam 1.16.244.0. The host simulated the six targets in an 8,462-slot cell and checked all 85 allowed bases and 17 storage-only carts with containers on and off. Checked 27 game bindings, read the ESM with Mutagen and validated 389 meshes. The 732 existing records and 367 existing meshes match 0.4.1 byte for byte. Live behavior remains unverified. Use a separate save, enter from outside, inspect `generated=` on the pre-attach log line, and check pickup, dragging and cart contents after a reload and cell return.

## Control map and saved keybindings (2026-12-19)

Checked in the installed `Starfield.exe` with `versionlib-1-16-244-0.bin`. It agrees with OSF's CommonLibSF fork, `docs/control-map.md`.

| ID | RVA | What |
|---|---|---|
| 938003 | `0x61DE668` | `ControlMap*` singleton |
| **124116** | `0x22EA8F0` | `LoadMappings()`: builds the baked default text, then calls `ParseMappings` at `+0x45` (RVA `0x22EA935`, bytes `E8 46 01 00 00`). **It does not re-apply saved bindings** |
| 124117 | `0x22EAA80` | `ParseMappings(text)`: clears every mapping and builds them again from the defaults |
| 124127 | `0x22EDF00` | `ApplyCustomMappings(device, block)` |
| **124129** | `0x22EE330` | `LoadCustomMappings()`: reads `ControlMap_Custom.txt` and applies it |
| 124124 | `0x22ED270` | `ResolveLinkedMappings()` |

- The `ControlMap` constructor calls 124116 (`0x22EA6FD`), then 124129 (`0x22EA70C`, only if the main context exists), then 124124 (`0x22EA714`). The Controls menu's reset calls only 124116 and 124124. **A plugin that calls `LoadMappings` after startup sets every binding back to the default in memory.** The file stays as it is until the player changes a binding, and then the game saves the defaults plus that change.
- `ControlMap_Custom.txt` is in `Documents\My Games\Starfield` and is binary. There is one block per device (keyboard, mouse, gamepad). Each block starts with version byte `3` and a big-endian `u16` length that includes the 3-byte header. Each record holds a context name, an action name (both NUL-terminated), a key count (1-2), big-endian `u32` keys, the current slot, the original slot and flags. Records name the action, so mod actions survive changes in load order.
- **Collision seen in one setup (2026-12-19):** Cutaway Door Manager (SiOD, Nexus 19082, `cutaway.dll`) hard-codes the call site `0x22EA935` and redirects it before `DualStarbornPowers.dll` loads, because SFSE loads plugins in name order. After that, Starborn Power Slots 1.3 finds no `E8` call to `ParseMappings` ("call sites patched: 0"). At data load it falls back to calling 124116 on the `ControlMap` ("reloading the bindings"), which resets every keybinding on every launch. OSF Settings hooks the same call site later, through `REL::THook`, which chains whatever is there.

## Contributing to CommonLibSF

`libxse/commonlibsf` (which OSF's fork syncs from) still has both at 0 in `include/RE/IDs.h`:
`TESObjectREFR::GetLock{ 0 }; // 107581` -> **64290**, and `REFR_LOCK::GetLockLevel{ 0 }; // 84103` -> **45439**.
Both match the signatures CommonLibSF already declares (`REFR_LOCK* TESObjectREFR::GetLock() const`;
`LOCK_LEVEL REFR_LOCK::GetLockLevel(const TESObjectREFR*) const`).

Also candidates: `PlayerCamera::SetCameraState` -> **113375** and `PlayerCamera::Singleton` -> **937788** (confirmed in game through DialogueOverhaul-SF 0.1.0), and the `CameraState` enum (insert one state before `kDialogue`; which one is not yet identified). From DropOverhaul-SF (confirmed in game with 0.3.1): `TESObjectREFR::Get3D` is vtable slot 0xAC (its `Unk_AC`); `TESObjectCELL` member offsets from `cellFlags` on (+0x48, not +0x40); `HUDNotificationEvent::GetEventSource` (0) vs `ShowHUDMessageEvent::GetEventSource` 86800, which is what `Debug.Notification` uses. `Setting` could get `GetRGBA`/`SetRGBA` for `a`-type settings (value `0xAARRGGBB`). A `HighlightManager` class (layout and IDs above) once confirmed in game.
