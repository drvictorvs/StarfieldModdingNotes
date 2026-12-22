# Companions, pathing and airlocks: RE notes (1.16.244)

From the Airlock Companions SF work, 2026-12-21. Static analysis; not confirmed in game yet unless noted. IDs are Address Library IDs.

## AI step
- 97721: frame step; at +0x23 it jumps (E9) to 103248 `(ProcessLists*)`, the parallel AI update that waits for its threads. Doesn't run while paused. The plugin replaces that jump and works right after the update.

## Paths
- 101198 `int(Actor*, TESObjectREFR* target, float speed, float turnSpeed, float radius, bool hardRadius)`: Papyrus PathToReference; speed clamped to 0.1-2 (2 = run), -1 on failure.
- 100905 `bool(Actor*, NiPointer<request>*)`: every path goes through it. Callers between 70105 and 71050 are package procedures (Follow is 70536).
- 82034 `bool(ref)`: no active path (pass the result of 101831 `(Actor*)`).
- 899489: value of fFollowPlayerAlwaysSprintDistance (default 30; Improved Follower Behavior sets 10).

## Speeds
- Actor vtable 451614 slot 0xBC (ID 100617) `(Actor*, data*)`: applies scale and SpeedMult to float speeds[9][7] at data+8 (rows 0-5 moving, 6-8 turning; columns idle, walk, jog, run, sprint...).
- Speeds are cached; byte `*(actor+0x228)->+0x10->+0x581 = 1` makes the game work them out again.

## Followers
- Player extra data type 0x1B: count +0x18, entries +0x20 (8 bytes, handle first). 100977 `bool(Actor*, player)`: following and not waiting.
- Actor +0x208: bit 1 AI on, bit 3 in a scene. +0xF8 & 0x1E0000: life state. Vtable 0x10D dead, 0x16B in combat; ActorState (+0xF0) slot 0x34 sit state.

## Nearby references
- TES (883589): interior cell +0xE8, grid +0x30 (count +0x44, lock +0x50), worldspace +0x188 (persistent cell through 64473). Cell refs: count +0x80, data +0x88, lock +0x118.
- TESModel is at +0xF8 in DOOR and ACTI (RTTI), its path at +0x100; CommonLibSF's comments are 8 bytes off.
- 47134 GetOpenState, 44922 GetLinkedRef, 119881 GetSpaceship.

## Airlocks and elevators
- SQ_Airlock_Doorway_Volume (ACTI 00046611) links to its two doors with SQ_Airlock_Link_Door_Inside / _Outside. Improved Follower Behavior only covers these.
- Examples from the Abandoned Griplite Manufacturing Plant: switch ACTI 00075B2B (PoweredLever03), door DOOR 00051598 (OpiExtPodDoorHatch01).
- ElevatorMasterScript masters link to their parts with Elevator_PlatformHelper, Elevator_InteriorButton, Elevator_InteriorDoor, Elevator_TopButton/BottomButton, Elevator_TopDoor/BottomDoor. The IsPlayerInElevator global is 1 while you ride.

## Building without Visual Studio
- `pip install ziglang`; target x86_64-windows-gnu with `-shared` (adding `-static` makes a static library instead). The SFSEPlugin_Version block is hand-written; its layout matches Drop Overhaul's DLL (SFSE loading it isn't confirmed yet).
