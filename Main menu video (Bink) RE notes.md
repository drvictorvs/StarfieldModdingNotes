# Main menu video and its sound (Starfield 1.16.244, 2026-12-23)

Found while making Hearthlight's looping room behind the main menu. The first two sections were read in `Starfield.exe`.

## How the game plays it

- The file is `Data\Video\MainMenuLoop.bk2`. The menu's update (`+1ECC2A0`) fills `{ int track = 1; float volume; const char* file; ...; u16 flags = 0xBE }` and calls the movie player (`+2568690`).
- **The video's own sound plays, but only a sound track with ID 1.** The opener (`+2567D69`) calls `BinkSetSoundTrack(1, {track})`, then `BinkOpen`, then `BinkSetVolume(bink, track, volume)`. A file whose track has ID 0 should be silent in the menu (inferred).
- The volume is `fAudioVolumeMaster:Audio`. Sound goes through DirectSound (`BinkOpenDirectSound`).
- Menu music is separate: `[General] bPlayMainMenuMusic=0` in `StarfieldCustom.ini` leaves only the video's sound. The default is 1.
- Bink 1 (`BIKi`) under the name .bk2 works. A 3840x2160 video plays in the menu (seen in game).

## Colours

The movie shader (technique 1FEAD) treats the planes as BT.709 **full range**. Bink 1's usual limited range would look washed out, so write the planes full range.

## Writing a Bink 1 file without RAD's tools

The format can be taken from FFmpeg's decoder. Traps:

- The decoder doesn't clip: no reconstructed value may leave 0..255.
- The first u32 of a frame's video data is the offset of the colour planes (4 + size of the brightness plane). The planes come in the order Y, Cr, Cb.
- **The per-track u32 in the header must be the largest decoded sound packet.** The library sizes its buffer by it.
- The first sound packet holds 0.76 s in advance (19 blocks of 1920 samples), as in RAD's own files.

## Testing with the game's own library

- `bink2w64.dll` runs under Wine. Frames can be compared one by one with FFmpeg's decode.
- `BinkGetFrameBuffersInfo` returns two frames of five 16-byte planes each: the second frame starts 80 bytes after the first.
- Pulling frames as fast as possible with sound on can crash inside the library (`bink2w64+299A9`). The game's own logo video does it far more often than a new file, so that is the test, not the file.
