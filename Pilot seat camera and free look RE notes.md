# Pilot seat camera and free look: reverse-engineering notes

Starfield 1.16.244.0 (`Starfield.exe` MD5 `0a73ecdc1d54b14a91818cddeb03aa9e`, image base `0x140000000`). IDs are Address Library IDs from `versionlib-1-16-244-0.bin`.

Everything here was read from the disassembly. **Nothing here has been tested in game.** Names in quotes are descriptions, not the game's own names.

## What the game already does

- **Landed or docked:** cockpit free look turns on by itself.
- **In flight:** the mouse steers the ship. Holding the free look key for 0.25 s (`fSpaceshipToggleFreeLookHoldTime:Controls`) turns free look on and it stays on; a tap turns it off. A tap outside free look switches to the outside flight camera.
- **During free look in flight, the ship gets neutral steering input**: no pitch, yaw or roll, from the mouse or the keyboard. Only throttle is kept.
- The view range is capped by three game settings, only in a pilot seat:

| Setting | Default (degrees) | Setting ID | Value ID (float) |
|---|---|---|---|
| `fSpaceshipPilotFirstPersonFreeLookLimitSides` | 40 | 892409 | **892410** |
| `fSpaceshipPilotFirstPersonFreeLookLimitUp` | 60 | 892412 | **892413** |
| `fSpaceshipPilotFirstPersonFreeLookLimitDown` | 20 | 892415 | **892416** |

They are game settings, so `setgs` in the console should widen the range with no mod, for example `setgs fSpaceshipPilotFirstPersonFreeLookLimitSides 150`. Keep up and down below 90.

## Camera side

`PlayerCamera` (singleton 937788): `+0x10` current state, `+0x188` first person (state 0), `+0x1C8` flight camera (state 8).

`FirstPersonState` (vtable 459617, `144d04360`): `+0xB8` seated yaw offset, `+0xBC` seated pitch offset (radians, positive = down), **`+0xDC` byte: 1 = free look off, 0 = on**.

| ID | Address | What |
|---|---|---|
| **113329** | `141e856b0` | "Update seated look", called every camera update by 113318. Needs `+0xDC` = 0, sit state 3 and looking enabled (user flag 2). Adds the look input (`PlayerControls` +0x64 / +0x68), then clamps: the three settings above in a pilot seat, other limits (925944, 899181, 923397) in other furniture. **If `+0xDC` is non-zero, it zeroes both offsets** |
| 113322 | `141e84a20` | Slot 13, camera rotation: base node rotation plus the two offsets. No other limit found |
| **113436** | `141e91980` | "Set free look" `(PlayerCamera*, bool on)`, first person only. Flips `+0xDC` and sends a bool event (source 74599) |
| 113437 | `141e91a00` | The same for first person and the flight camera (whose flag is `+0x184`) |
| 113435 | `141e91900` | Writes `+0xDC` directly, no event |
| 113328 | `141e85660` | "Is free look on": `+0xDC` = 0 and sit state 3 |
| 97873 | `1417daa00` | "Is the player in ship free look": player is the pilot, and either camera is in free look. Used by ship aiming code (119848, 119971) and 89274 |
| 113316 | `141e83240` | Slot 10, Begin: if piloting, calls 113436 with true when landed or docked, else false |
| 113317 | `141e83450` | Slot 11, End: calls 113436 with false |
| 113332 | `141e85ab0` | Slot 8, buttons: the hold and tap logic above |
| 113393 / 113394 | `141e8c5c0` / `141e8c600` | Takeoff event (turns free look off) / dock event (on when docking, off when undocking) |
| 57414 | `14093af80` | "Is in the pilot seat of this ship" `(player, ship)`: the occupied furniture has keyword 892860 (probably `SpaceshipCockpitPilotSeatKeyword_DO`; not checked) |

## Steering side

`PlayerControls::Manager` (singleton 938464), offsets from the manager:

- `+0x58` / `+0x5C` movement keys or left stick
- `+0x64` / `+0x68` look input, used by cameras
- `+0x6C` / `+0x70` the steering cursor; `+0x74` / `+0x78` the same, normalized, used by flight
- `+0x208` `FlightMovementHandler*`

| ID | Address | What |
|---|---|---|
| **82448** | `1412c5e60` | Gives the controlled object its movement input: `(manager+0x20, form ID, out)`. Slot 1 of vtable 433843, no direct callers. For a ship: **if first-person free look is on, it writes the neutral input**; otherwise it copies the keys and the cursor to the flight handler and calls the current flight mode's slot 2 |
| 82208 / 82213 | `1412ba5e0` / `1412baf60` | Slot 2 of `StandardFlightControlMode` (vtable 433532) / `AlternateFlightControlMode` (433530): turns the four inputs into rotation (out +0x10, +0x14, +0x18) and thrust (out +0x00..+0x08) |
| 82469 | `1412c9480` | Builds the cursor from mouse movement: adds to `+0x6C` / `+0x70` and clamps to a circle. **It has no free look check** |

`FlightMovementHandler`: inputs `+0x58..+0x64`, throttle `+0x6C`, active byte `+0x7C`, mode array `+0x88`, current index `+0x94`.

**Why the ship can turn hard after free look:** the mouse keeps moving the hidden steering cursor while the player looks around, so it can sit at the edge when free look ends.

## Plan for a plugin

1. **Range:** write 892410 / 892413 / 892416 after data load, and keep the originals to restore. No hook needed.
2. **Keep flying while looking:** swap slot 1 of vtable 433843 and call the original first. If first-person free look is on, the object is the player's ship and it's in flight, fill the handler's inputs with the keys, zero the cursor part, and call the current mode's slot 2. That should keep roll and strafe on the keyboard; the base game has no pitch or yaw keys.
   - Don't flip `+0xDC` around the original call: a camera update in that window would zero the view offsets (113329).
3. **No turn after free look:** hold or restore `+0x6C` / `+0x70` while free look is on.
4. **Optional, start in free look when sitting down in flight:** hook slot 10 (Begin) and call 113436 with true. It takes the mouse away from steering, so off by default.
5. Later goal: movement while seated.

Open questions: whether the seat or the body shows badly at wide angles, and which thread calls 82448.

## Related mods

- [Ship Free Look](https://www.nexusmods.com/starfield/mods/17912) by Frozy: look with the mouse while the keyboard flies the ship.
- [SomaticCameraSF](https://www.nexusmods.com/starfield/mods/17513): visible body in first person, including in the cockpit.
- [Seamless Immersive Navigation](https://www.nexusmods.com/starfield/mods/18779): uses the game's free look for its lists.
- [Starfield Engine Fixes](https://www.nexusmods.com/starfield/mods/10457): fixes a heading jump when leaving free look.

These notes come from the game's executable and don't use code from any of them.
