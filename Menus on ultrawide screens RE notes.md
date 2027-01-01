# Menus on ultrawide screens (Starfield 1.16.244, 2027-01-01)

How the game puts menus between black bars on screens wider than 16:9, and what a menu needs to use the whole width. Found for the ultrawide menus of [Hearthlight](https://github.com/drvictorvs/HearthlightSF): `plugin/wide/` there takes the bars away, `menus/wide/` lays the menus out. Read in `Starfield.exe`; the layout was tried in Ruffle with sample data. **Not yet confirmed in game.**

Addresses are offsets into `Starfield.exe`. Numbers in brackets are Address Library IDs, where they are known.

## A flag of the menu asks for the bars

Menu flags are the `u32` at `IMenu+0xC0`. **Bit 27, `0x08000000`, means "show me in 16:9".** Constructors set it with `or dword ptr [menu+0xC0], imm32`:

| Menu | Flags | Instruction at |
|---|---|---|
| InventoryMenu | `0x28000313` | `+15E74B0` |
| ContainerMenu | `0x28001381` | `+1EAB996` |
| BarterMenu | `0x28000383` | `+15D0B41` |
| The five workbenches, ResearchMenu, WorkshopBuilderMenu | `0x28000201`, the last one `0x28020201` | |
| MainMenu, DataMenu, StatusMenu | `0x28000583`, `0x29000713`, `0x28000393` | |
| SkillsMenu, BSMissionMenu, ShipCrewMenu, PauseMenu | `0x0800058B`, `0x08000791`, `0x08000313`, `0x08000713` | |
| MissionBoardMenu, GenesisTerminalMenu, ChargenMenu, DataSlateMenu | `0x08000213`, `0x08000203`, `0x09000383`, `0x08031323` | |
| MarketplaceMenu, LoginDialog, DocAcceptMenu | `0x08003B5B`, `0x08004313`, `0x08000303` | |

- HUDMenu, MonocleMenu, DialogueMenu, FavoritesMenu, PowersMenu, WorkshopMenu, BookMenu, LoadingMenu, MessageBoxMenu, ShipCrewAssignMenu and ShipRefuelMenu don't have it.
- Four menus take it from a setting: SpaceshipEditorMenu (`bShipBuilderShowLetterBoxed:Spaceship`), StarMapMenu (`bShowStarMapLetterBoxed:StarMap`), PhotoModeMenu and PhotoGalleryMenu (both `bPhotoModeLetterBoxed:Interface`). Which setting goes with which menu is taken from the names. The defaults in the program are 0, 0 and 1: so the ship builder and the star map have no bars unless someone changes the setting, and photo mode has them.
- Each number in the table occurs exactly once in `.text`, except `0x28000201`, which the five workbenches and ResearchMenu share (six places). Look for the exact number: without bit 27, MissionBoardMenu's `0x00000213` stands in two other constructors as well. So `81 88..8F C0 00 00 00` plus the number finds the instruction without an address. Changing the last byte from `28` to `20` (`29` to `21`, `08` to `00`) takes the bit out for every menu of that kind made afterwards.

## Who reads it

| Offset | What |
|---|---|
| `+2551AB0` (130618) | `IMenu::LoadMovie`, vtable slot 6. After the first `Advance(0)`: with bit 27 the bars go on; without it, and with bit 8 (`0x100`), they go off. Then it sets the viewport |
| `+2551D70` | Called when the menu on top changes. If it is this menu, bars on or off by its bit 27 |
| `+253F580` | "Should there be bars": the top menu's bit, or that of any open menu if there is no top menu |
| `+25518A0` | `IMenu` destructor, asks the function above and switches the bars if needed |
| `+2553FF0` | Sets a movie's safe rectangle and viewport. The viewport is the whole picture area, so 16:9 with bars and the full width without |
| `+2497800`, `+2497B00` | The window object: `+0x28`/`+0x24` width and height, `+0x30`/`+0x2C` the same without the bars, `+0x41` bars on, `+0x44` their aspect ratio (1.7778). Without the forced ratio the limits are two settings, one of them `fWideAspectLimit:Display` |

Only the area changes. With the bars gone the game's picture and the item or character scene fill the screen.

- **The preview of items and of the character is already right without bars.** `+15CB6E0` asks the top menu's bit 27: with it, the camera gets a fixed field of view and 16:9; without it, both are worked out from the real width and height. So models aren't stretched.
- `BSAnimating3DSceneRect` sends its corners in stage units, and `IMenu` slot 24 (`+2552090`) divides them by the movie's 1920 x 1080. **0 to 1920 always means the whole width**, whatever the screen. A menu that moves itself has to keep the preview rectangle at 0..1920.
- **A smaller rectangle has to be told in that measure too**: the planet, ship and weapon of the data menu, the item on the workbenches. With `edge` units visible beyond the stage on each side, a place `x` on the stage becomes `(x + edge) * 1920 / (1920 + 2 * edge)`, and widths shrink by the same factor. The clips are `ModelPreview_mc.ModelBounds_mc`, `PlanetPreview_mc.PlanetTextureHolder_mc`, `InventoryWeaponPreview_mc.InventoryTextureHolder_mc` and `InventoryPreviewClipMask_mc`. This follows from the code and hasn't been seen in game.

## What the movie sees

- All menus with bars, and nearly all others, use the scale mode ShowAll (vtable slot 5 returns 1). So the 1920 x 1080 stage stays in the middle at full height, and a wider screen shows places left of 0 and right of 1920.
- `scaleform.gfx.Extensions.visibleRect` gives what can be seen: `(-330, 0, 2580, 1080)` at 3440x1440, `(0, 0, 1920, 1080)` on 16:9 or with bars. The HUD's `GlobalFunc.LockToSafeRect` works with it.
- The movie's constructors run before the viewport is set, so look at `visibleRect` in `enterFrame`, not in a constructor. Then the same file works with and without bars.
- **Don't move clips that the timeline fades.** Once a script sets a clip's position, the timeline no longer controls that clip, and it stays at the opacity it had. In the inventory these are the category list, its header, the footer and the title. Move the whole menu to the left edge instead, and put back what belongs to the middle or the right: item cards, button bar, player status, quantity pop-up, preview rectangle. For the trader's credits, which fade too, move the parts inside.
- A clip can also be given a class just by an entry in the `SymbolClass` tag. That needs no change in the menu's own script: the class of the background clip can do the layout.
- StarUI Inventory sets the item cards' position itself if `iItemCardScale` isn't 100 (to 1910 minus their width). So compare a clip's position with the one you set last, and take a new one as its new home.

## A menu that stays in the middle

Most menus only need a wider page. `menus/widemenus.py` in Hearthlight puts a clip of its own around the page picture, with a class from a `SymbolClass` entry; names, order and scripts stay.

- The page is loaded from a file of its own, in three pieces, only when more than the stage can be seen. On 16:9 nothing is loaded and the menu looks the same.
- Flat colours with a window for the 3D scene (workbenches, outpost builder) and the data menu's curtain can simply go on beyond the stage, in the shape itself. One edge record can't be longer than 65535 twips, so split it.
- `pausebackgroundassets.swf` is stretched by the pause menu's own script. Measure the clip with `localToGlobal` there.
- ChargenMenu is a sheet with a window for the character, and each of its 15 page parts is as wide as the stage. `menus/widecreator.py` puts each part in a clip with two mirrored copies of it, left and right, so leather, rails and lines go on without a seam and the window gets wider too. The character's place is the clip `ChargenPaperdollSceneRect_mc`. Like the other previews it has to be told in the measure above: at 3440x1440 `x` goes from 622.2 to 708.7 and the scale from 1 to 0.7442 (checked in Ruffle, not in game). CharGenMenu (Nexus 6850) keeps the names, so the same script does both.
- The copies need a colour transform of their own, even one that changes nothing: the game has no pipeline for some untinted pictures.
- DataSlateMenu is the only one of these menus with another scale mode, NoScale (vtable slot 5 returns 0).
- Menus better left with their bars: MainMenu (16:9 video), and MarketplaceMenu, whose buttons end up in the wrong place without them, according to the page of Native Ultrawide Menus.

## Other mods

- [Native Ultrawide Menus](https://www.nexusmods.com/starfield/mods/9410) (LarannKiar) takes the bars away for all menus. A menu made for 16:9 then stands in the middle.
- A 16:10 screen has bars above and below for the same reason. Without them there is room above 0 and below 1080 too, so a menu needs a layout for that before the bit goes.
