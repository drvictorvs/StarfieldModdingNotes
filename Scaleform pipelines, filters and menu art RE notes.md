# Scaleform pipelines, filters and menu art (Starfield 1.16.244, 2026-12-26)

Found while making [Hearthlight](https://github.com/drvictorvs/HearthlightSF), an interface theme that edits the game's menu movies. The scripts named here are in its repository: `menus/safe.py` adds the tint, `menus/drawcheck.py` tests every picture against the game's list, `menus/touching.py` measures the room around every text, `bench/` runs menus outside the game. Most of it was read in `Starfield.exe`; the crash causes were matched against crash logs. Each part says what was confirmed in game.

## Any drawing the game has no pipeline for crashes at `+29D1225`

`Starfield.exe+29D1225` is `cmp byte ptr [rbx+8],3` with RBX = 0, inside Scaleform's mesh draw. RBX is the pipeline that was looked up. No match gives null, and the next instruction reads it.

| Address | What |
|---|---|
| `+2A435F0` | Called with 0xAB, returns the Scaleform technique and its list of **88 pipeline keys**. Nothing outside that list can be drawn |
| `+2AC9370` | Fills the lookup table from the list |
| `+2ACAA70` | Builds the key for a draw and looks it up |
| `+29D1180` | Takes the pipeline and crashes at `+29D1225` if there is none |
| `+2AD2670` | Fill type, flags and batch mode to shader number |
| `+31B3B40` | "Has no tint" test for a colour transform, an exact comparison |

Fill flags: 1 multiply, 2 invert, 4 alpha write, 8 tint (colour transform), 0x10 3D, 0x20 blending.

### What is missing for pictures (bitmap fills)

| | Not masked | Under a mask |
|---|---|---|
| 2D, untinted | everything works | **drawn instanced: crash** |
| 2D, tinted | everything works | everything works |
| 3D, untinted | everything works | only drawn alone; batched or instanced: crash |
| 3D, tinted | everything works | crash |

- Scaleform decides on batching and instancing by itself: several equal rows in a list are enough. A list's mask counts too, also for rows a script adds.
- The tint test is exact, so a colour transform with alpha 255/256 makes a picture "tinted" without a visible change. **Give every added picture in a 2D menu that tint.**
- 3D is used by the watch and health groups of the HUD, the ship HUD's components, the terminal's arrows and the star map markers. No pictures under masks there; solid shapes are fine.
- **A bitmap fill inside a sprite with a 9-slice grid (DefineScalingGrid) crashes** at the same address. Solid fills under a grid are fine, so shaded art can be rebuilt as many small solid facets.
- In a crash log, RBX = 0 at this address means "no pipeline". `[RSP+200]` holds the fill flags, `[RSP+C8]` the number of copies and `[RSP+118]` the index count (30 = a rectangle with soft edges, 54 = nine slices).

In game: the nine-slice, filter and settings menu cases each crashed at this address. That the tint cures the last one hasn't been confirmed in game yet.

### Filters

`+32C84F0` reads a filter's flag byte, `+2AD2220` turns it into an effect number, `+2AC86A0` gives the effect its features or answers -1 (unsupported). An unsupported effect on a clip crashes as above.

- **Work on a clip:** colour matrix (0x200000), blur (0x280000, 0x2A0000), plain outer shadow or glow (0x300000), inner + knockout (0x302800).
- **Crash:** inner shadow or glow alone, knockout alone, shadow only, every gradient and bevel filter.
- **Text fields** use another path (`+32D0E50`): the first shadow or glow with a colour is used, the rest of the list and the inner flag are ignored. Nothing crashes, but only one shadow shows.
- Ruffle and Flash draw all of them, so a good preview outside the game proves nothing.

#### Copying another clip's look from native code

Read in the executable: `DisplayObject.filters` can be read as well as set (it returns copies of the filters, with their real classes), `Transform.concatenatedColorTransform` works (it multiplies everything from the clip up to the stage, offsets in 0 to 255), and `contains` counts the clip itself. So a plugin can give a clip of its own the look of a text field in any theme:

- Colour: the letters' colour (`getTextFormat(0, 1).color`) through the field's concatenated colour transform, divided by that of the clip's parent, set as a multiplying tint on a white shape.
- Shadow: the first `filters` that isn't empty from the field upwards, stopping at the first parent that contains the new clip too. Copy it only if every filter has `inner` and `knockout` and both are false (and `hideObject` is), which leaves the plain shadows and glows the game can draw.
- Put the tint on a child and the filter on its parent, so the tint doesn't colour the shadow.

StarUI HUD has its shadow on the whole tag label, not on the text field, and none on the loot list's title. (Not yet tried in the game.)

## Colours

- Many menus colour a clip with "0 x + colour". That paints everything in it flat: shaded art, key caps and also the text's shadow, which then looks like a second copy of the letters. Turn it into a multiplying tint to keep the shading.
- `MinimalButton.UpdateColor` sets one flat colour on a whole key cap.
- **The weapon on the health panel** (`PlayerHudComponents`, `BottomRightGroup`): `EquippedWeaponIconHolder_mc.EquippedWeaponIcon_mc` loads the class named in `WeaponData.sIconLinkageName` from `WeaponIcons.swf` (white shapes). The holder has a white glow filter (4 px, 0.8) and the ammunition's numbers a black drop shadow (1 px, no blur). Both are repeated on all 120 frames of the panel's fades, so a new colour or filter has to go on every one. A multiplying colour on the holder reaches everything in the loaded clip, also what mods add to it: Ammo Type Icons and Labels (Nexus mod 2519) puts its ammo mark and its label into the weapon's own symbol. The fades already tint the holder by its opacity, and shadow and glow are the same effect for the renderer, so this needs nothing new from the pipelines.
- **Recolouring a picture without flattening it:** keep the multiplier at 256 and add (wanted colour minus the picture's average colour). For something darker than the picture, lower the multiplier instead: a large negative shift gives a colour cast. One white picture of a material can serve many colours that way.
- **A replaced shape lives on in later frames.** A placement without a character number changes the one already there, so if one state gets new art, the states after it show that art too until a frame names a character. Give states that should stay as they are their own shape and colour back. Only for children no script touches, see "keep the child" below.
- **Look at the end of an animation, not only at its first frame.** `MiniCategoryListButton` (`ResearchMenu`) rests in `5f6e70` at first and in `414649` after the pointer has been over it once. Find such pieces by clip and opacity rather than by colour.
- A shape can be used under a script's or a parent's tint in one movie and without it in another. The data rows of the planet cards are the same clip as the ship HUD's, which tints them.

### Light pages turned dark

- `ResearchMenu`, `MissionBoard`, `GenesisTerminalMenu`, `GenesisTerminalKiosk_AssetLibrary`, `TerminalAssetLibrary`, `DataSlateMenu` and `CharGenMenu` are dark ink on a light ground. A darker ground alone makes most of their text disappear: letters get their colour from the text field, from a transform on any clip above it, or from a number in a script. Draw every clip in every state, measure each letter and line against what lies under it, and change the colour where it is set.
- `ResearchMenu` and `CharGenMenu` keep ink colours in their scripts (4343626 and 2308933).
- Faction signs and research icons come from other movies (`Factions`, `ResearchIcons`) and are coloured at their placement, so a check of the movie alone misses them.
- The large text movies use a few other fills than the normal ones: `EDEDED` for the panels of the Crimson Fleet's mission board, `FFE7BD` for the column heads of the research lists.

### Flat pieces that are more than a background

- `MissionBoard`: `RegisteredOverlay` is a grey veil (`323232`, up to half opaque) that lies over the row of a mission you already have. Opaque art there hides the row.
- `DialogueMenu`, `ShipDialogueMenu`: the background of a persuasion row is three rectangles with gaps, and the white `Border_mc` behind shows through as the line between the chance and the words. One picture over the whole row covers that line.
- `SkillsMenu`: the tiers are one clip, `RowBG`, tinted by the transforms in `SkillTab`. The inspect pop-up is one shape with four fields in it (head, two columns, foot), not one panel.
- `DrugsCraftingMenu`: in the normal version the pop-up's title bar is a shape of its own (`686a6e`), in the large text version it is the shared light one (`b7b7b7`). Rules that go by colour have to be checked in both files.
- The recipe cost panels (benches, recipes, workshop and resource pages) are opened by their timeline from almost no height, so size their art for the last frame.
- `CreateButton` (benches, recipes, workshop page) flashes in opaque white for a few frames when it is pressed. That is a separate shape on top, at first with opacity 0.
- `StatusMenu` and `DataMenu` have their own copies of the level patches that `LevelUpIcon` puts together.

## Changing the art of one state: keep the child

A clip in a menu often holds one child through all its frames and only colours it (`selected`, `unselected`, `disabled`). To give one state a picture of its own, the obvious edit is to place another character at the same depth in that frame. **To the game that is a new child**, and it breaks scripts:

- Whatever a script did to the old child is lost: its size, `visible = false`, listeners, text. For a moment the child's name also leads nowhere, so `Border_mc.width` throws.
- *Outpost and ship decoration with StarUI Outpost:* going to the frame `unselectedDisabled` left `Border_mc` empty, `BSScrollingContainer.Update` stopped after the first row and the list kept a height of 0. On screen: one dimmed entry per category, at the bottom. (Seen in game.)
- *Workbenches with StarUI Workbench:* its rows hide the game's own plates once, with `getChildAt(0)` and `getChildAt(1)`, and are half as high. The new plates came back at each selection and covered two rows. So children without a name count too when a script goes by position. (Seen in game.)
- *The game's own menus:* the research laboratory's category buttons set `ButtonBackground_mc.ButtonBackgroundResizable_mc.width` once, so a press animation made of several characters loses the size.
- *Persuasion in the game's dialogue menu:* `PersuasionListEntry.SetEntryText` sets `BG_mc.Base_mc.height` on every line. A picture that replaces the clip `BG_mc` has no child of that name, so the script throws on the first line and the list stays empty. Keeping the one child isn't enough: **it must still have the named children the original had.** Put the picture inside a holder clip and give it the child's name. To check a movie, walk both files from the exported classes down by child names and list each name that exists only in the original. (Seen with a test player and the game's own script, in both dialogue menus; not yet confirmed in game.)

What works: put the one child back in every frame, showing the lightest of the pictures, and get the other states from a colour transform on its placement. Or put all pictures inside the child as frames of its own. To check an edited movie, compare for every clip and depth the frames in which a new character is placed with those in the original file.

Ruffle doesn't show the fault: it keeps the old child unless both characters are plain shapes, so the picture of the first state may stay on screen. For tests, rewrite each such placement as `RemoveObject2` plus a full `PlaceObject2` or `3` with the matrix, colour, ratio and name carried over. Then it behaves like the game, fault included.

### The ship menu's power cells (`spaceshipinfomenu`, 2027-01-01)

- `PowerDisplay` holds one meter per system and one for the reactor. The script only sends the cells and the meters to frames (normal, selected, added, removed), so a cell can become any picture without touching the script, as long as names, labels and frame counts stay.
- The frames around the meters are also what the pointer hits. To remove them from view, place them with alpha 0 instead of deleting them.
- Give the art of each state its own depth and remove the other one. In Ruffle, going back to an earlier frame otherwise kept the later picture at that depth. Not checked whether the game does the same.
- Large text: the systems float in a corner without a background of their own.

### StarUI and colours

StarUI multiplies parts of a menu by its configured colour divided by the colour it takes for the game's own. On painted art that changes the hue of wood and brass.

- StarUI Outpost: `201, 181, 97` as the `sColor` of a section means unchanged. The lists of the build menu follow `sDefaultColorBuild` and `sDefaultColorInspect` instead.
- StarUI Workbench: a bench is left alone if `s...BenchColor` equals the list colour in `BenchConfig.getVanillaBenchColorWeapons` (weapons 179, 85, 44; spacesuits 149, 153, 123; industrial 37, 164, 186; food 64, 144, 86; pharmacy 183, 183, 183). That colour also goes into its text, so for other text on unchanged art the constants have to be changed in the script. `sPanelBackgroundColor` fills the panels with one flat colour.

## Sizes: the size in the file is often not the size on screen

- Many panels open with an animation. Their first placement is tiny (the ship menu's two cards start at 0.222 x 0.0605 and end at 1.0 x 0.75 and 1.0 x 0.4745), so measure the **largest** step of the timeline.
- Others start at almost zero height and a script opens them to the sum of their parts: `BSEaze(clip).ExpandClip(...)`, `ExpandClipFromZero` (`ModularPanelObject.OpenBackgroundAnimation`). Examples: `SystemInfoPanel` and `SystemInfoPanelMini`, `OutpostItemCard`, `AreaResourcesCard`. These sizes can only be read from the script or from a screenshot.
- One shape is often used for panels of very different sizes: in the crafting menus the same rectangle is the side card, the pop-up, the list frame and the whole-screen shade. Fine for a flat colour. A picture needs one copy of the shape per size, or it is stretched.
- The same goes for shapes borrowed from something else: in `ChargenMenu` the slider's thumb, the row highlight and the face editor's background are one shape.
- `InvItemCard` and `FanfareMenu`: the small item cards (frames `MiscDescription`, `Misc` and `Medicine`) reuse the weapon card's background, about 300 units tall, squashed to as little as 0.223 of its height. A flat colour hides that. A framed picture gets a crushed frame, so give each of these frames its own shape.
- 1 unit is 1.333 pixels at 2560x1440 (the stage is 1920x1080).

## Buttons, sliders, text sizes

- **Two button libraries:** `ButtonClips.gfx` and `ButtonClips.swf`, identical apart from the exporter's tag. The HUD movies are .gfx, the other menus are .swf and import `ButtonClips.swf`. Replace both.
- Some movies carry their own copy of the key caps: PhotoModeMenu, GenesisTerminalKiosk, SpaceshipHudMenu, ShieldThrottle, WorkshopSharedAssets, ShipHudQuickContainer.
- `BSSlider` hangs its mouse handlers on `SliderBackground_mc`. Nothing may lie above that clip.
- `_lrg` movies are the large text versions, with their own character numbers and, in many menus, a different layout.

## Lists: the height of a row

- `BSScrollingContainer` puts each row under the one before it: `clipHeight`, which is the height of the row's `Border_mc`, plus the list's `VerticalSpacing`. It stops when the height of the list's own `Border_mc` is used up. `Border_mc` is also the row's hit area. So a list gets lower rows, and shows more of them, by changing matrices on the row's timeline only. The row count, scrolling, the mouse and expanding follow by themselves.
- Clips taller than the row spill into its neighbours, so scale the trackers, icons and spacers too. Most are placed again in the frames for the selected state: change every placement, not just the first.
- `MissionMenu`: `MissionsListEntry` has the frames `Mission`, `Objective` and `Divider` with their own `Border_mc` scale (60.5, 48.4 and 48.4 units, 3 between rows, list 656 high; large text 70.6 for missions, list 767 high). The script cuts names at 67 characters (large text 46) and objectives at 62 (56).
- `ShipCrewMenu`: `CrewListEntry` is 115 units high in a list of 716. In large text, somebody with more than two skills gets the frames `double_selected` and `double_unselected`, twice as high. The script sets `Border_mc.height` from `BG1_mc.height`, and centres name plus assignment type in the height that `BG1_mc` had when the row was made. It uses the height of the text *fields*, not of the text, so the size of the fields decides where the type stands.
- `CrewListEntry` calls `TextFieldEx.setVerticalAutoSize` with `TEXTAUTOSZ_FIT`, a constant meant for `setTextAutoSize`. It seems to do nothing. For names that have to fit on one line, make it `setTextAutoSize` with `TEXTAUTOSZ_SHRINK`, as `TabTextButton` does.
- Skill patches are loaded at their own size, about 75 units high, so scale the clip that holds them.

(Row heights: read in the scripts and tried outside the game, not yet confirmed in game.)

## Menus drawn by script

Some mods build a whole menu with `new Sprite()` and `graphics.drawRoundRect`, so the file holds no clip to give new art to. Skill Menu UI Overhaul (LX6R) is one. What worked:

- **Bring a class of your own.** A second `DoABC` tag with your classes goes after the menu's own, its art clips are linked to classes in the `SymbolClass` tag, and the menu's methods get one call after each part they draw. `InvMenuFix.swf` (StarUI Inventory) runs in the game with 33 `DoABC` tags. The Flex compiler (`mxmlc`, npm package `flex-sdk`, with `playerglobal.swc`) makes that tag, and JPEXS puts the calls in as P-code.
- **Give every `DoABC` tag a name of its own.** The game keys each block by movie path plus block name (`+33699b0`, called from the tag loader `+34F3020`). If that key is already loaded in the same application domain it reuses the old block and never reads the new one, without a message. `mxmlc` names every block `frame1`, so of two blocks of yours only the first one's classes exist in the game. A clip linked to a missing class isn't created, and the menu's script stops at the first call on it. Blocks with an empty name get a number and are safe. Ruffle reads all blocks, so a test there looks fine. Read in Starfield 1.16.244; the fault was seen in the game (Hearthlight 2.27.1, inventory).
- **A sprite's own drawing lies under all its children.** Art added as a child covers lines and marks that the script draws in the same sprite. Give the script a `Shape` above the art and let it draw there.
- **Keep the mouse area.** The flat rectangle is also what catches the mouse. When it goes, draw it again with `beginFill(0, 0.001)`, and set `mouseEnabled` and `mouseChildren` of the art to false.
- Reuse the piece of art by name (`getChildByName`) when a part is drawn again. Parts are redrawn on every hover.
- Set the order of the pieces every time one is added, not by the order of the calls. Functions that a plugin gives a menu may arrive after the first drawing, so a part that depends on them is drawn later than its background, and lands behind it if both ask for the lowest place.
- A framed picture for boxes of any size: nine shapes that show parts of the same bitmap, where the corners keep their size and the middle parts are scaled. Let them overlap by half a unit, or hairlines show.
- Colours that a script keeps as whole numbers sit in the constant pool of the `DoABC` tag. Changing one there changes every place that uses it, so first check that none of them is a mask such as `& 0xFFFFFF`.
- Skill badges: `skillpatches.swf` holds `PatchClip`, and each menu has the script class for it. `SkillHighlight_mc` is the outline under the pointer, `Highlight_mc` (labels `Start` and `Stop`) the glow of a skill that can be ranked up, both blue, and `SkillNameplate_mc` the grey plate with the name. A `ColorTransform` set in the class's constructor recolours them without touching the library.

Horizon UI (moragar) draws its HUD, its settings window and its ship builder this way, in hundreds of methods. One call after each part would have been too many edits:

- **A pen in place of `graphics`.** In P-code, `getproperty graphics` becomes a call of a static function that returns an object with the same methods (`beginFill`, `drawRoundRect`, `lineTo`, `clear`). It passes lines and icons on to a real `Graphics`, and where the script draws a card, a row or a button it lays a painted piece instead. The mod's own code stays as it is, so its settings keep working. It only works where the variable has no type or `*`: a local that is coerced to `Graphics` needs that `coerce` taken out.
- The pen tells parts apart by what the script passes: fill colour, opacity and size. A card is a big box in the card colour, a bar is a pale see-through box followed by solid boxes of the same place and height. So the colours have to be known before the calls are changed.
- The sprite gets two children at the bottom, one for pieces and one for the drawing. Code that counts children (`getChildAt(0)`, `numChildren` at the start of a list) has to be moved on by two.
- A `flash.display.Shape` can't hold pieces. Changing the class name in the script's multinames from `Shape` to `Sprite` is enough, as long as nothing tests for the type.
- Glass over a bar is a child above the drawing, so the liquid can stay a flat box whose width the script sets on every frame.
- A mod that hides parts of the watch by their place among the children still does so with new art, if the art sits inside the same children.

(Tried outside the game, except where it says so.)

## A mod's menu file and the game's current one

- A replaced menu file is a copy of the game's file as it was then. If the mod is older than the last game update, the update's changes are missing. `hudmessagesmenu.gfx` of Enhanced Subtitles 1.2.1 (2024) has no icons for the Terran Armada and for factions from Creations, and looks for a House Va'ruun label with a curly apostrophe, which the current file spells `HouseVaruun`.
- To see what a mod really changed, export both files as XML with JPEXS and renumber the characters first. One added clip shifts all later numbers, and a plain comparison then shows nearly every tag as different.
- Enhanced Subtitles (Seb263) keeps its work in a movie of its own, `enhanced_subtitles.swf`. The HUD file only needs two things to use it, on any version of the game's file: an `ImportAssets2` tag for that movie with no names in it, and the class name `HudDialogue` in place of the character in the `PlaceObject3` tag of `BottomCenterGroup_mc`, at (916.5, 1009) instead of (960, 1009).

## Text and the edges around it

- Where letters stand: the text starts 2 units (the gutter) inside the field. The interface fonts have an ascent of 0.8 and a descent of 0.15 of the size, and capitals are 0.67 high. So the first line's base is at field top + 2 + 0.8 x size, and a line without extra leading is 0.95 x size high.
- Many texts start only 8 to 10 units from the edge of their panel. Fine for the game's flat rectangles, but a drawn frame has to stay thinner than that, 4 units or so.
- In the outpost card (`OutpostItemCard`, 333 units wide) the values on the right end 6 to 7 units from the edge.
- **Keep the scale of a shape you replace.** In `InvItemCard` the list of mods lies on `BGMods_mc`, whose shape is itself scaled (0.72 x 0.218 in the large text version, 1 x 0.25 in the normal one) inside a clip scaled 1.389. A new shape placed at 1 x 1 is drawn 694 units wide instead of 500. In the normal version nothing shows, because the script sets the height anyway.
- The watch (`PlayerHUDComponents`): the place name runs along a circle in the ring around the compass, and the pages with planet data and environment alerts are plain text over the dial. Rings or marks on the dial run through those words. A plain dial behind the pages that fades with them solves it.
- `StatusMenu`: normal and large text use the same page, but the two lists stand elsewhere in each. A page picture with frames needs one version for each.
- `ShipCrewMenu` has a striped strip under its page title, on the left. It is drawn over the page's edge, so a frame has to start to the right of it.

(Read in the files and tried outside the game, not yet confirmed in game.)

### Icons that are characters of the font

Some mods write icons into names as characters of the private use area (IconSortingTags: 995 glyphs, `U+E0F0` to `U+F89C`, in each of the four `NB ...` fonts of `fonts_en.gfx` and `.swf`; StarUI Injector's name icons use 24 of them). The game shows a character the font lacks as a narrow bar in the text's color.

- Any mod with its own `fonts_en` files that wins over the icon mod takes these characters away. The font file has no fallback: whole files compete, not glyphs. The cure is in the winning file: add the characters to its DefineFont3 tags.
- Adding glyphs to a DefineFont3: offsets, outlines, codes, advances, bounds all in the same order, and the codes ascending. Set the wide offsets flag (8), because the table passes 64 KB. The kerning table goes by code, so it stays. Outlines from a font with the same em (1024 x 20) copy byte for byte. The four fonts are `NB Architekt Light` (`$MAIN_Font`), `NB Architekt` (`$MAIN_Font_Bold`), `NB Grotesk R Semibold` and `NB Grotesk R Bold`. Update both the `.gfx` and the `.swf`.

Icons of a font sit next to text by their advance, so uneven ones look crowded however much letter spacing follows them. What works: scale each to the height of a capital (13,640 of 20,480 units in the game's fonts) if it is larger, leave smaller ones, centre the ink on half that height and give all the same advance (16,400 with at most 14,600 of ink). A small arrow or plus that belongs to the icon before it stands close behind that icon. `letterSpacing` on the characters then adds equally to every gap.

### Affliction, treatment and hazard marks

Each menu has its own copy: `BioCondition` and `envAlertIcon` (inventory, data menu, HUD), `PersonalEffect_*` (status page), `TreatmentIcon_NN` (item card `invitemcard`, `drugscraftingmenu`, `fanfaremenu`, `datacardicons`). Containers and trade take them from the item card, and so does StarUI Inventory's Treat column (`InvItemCard_fla.TreatmentIcon_27`, by class name, so the class has to keep that name). Every mark is one shape with the sign as a hole, so the shape can be swapped for a picture under the same id.

### Signs of the item card
`InvItemCard` and the menus with a card of their own (inventory, workbenches, data menu's status page, ship container) draw these as clips with one shape for each labelled frame:
- legendary effects and mods: `Rare` (one star), `Epic` (two), `Legendary` (three), `Exotic` (four), `Normal` (the dot of an ordinary mod), `Blank`
- damage: `physical`, `energy`, `em`
- resistances: `Thermal`, `Airborne`, `Corrosive`, `Radiation`; the HUD has the same four as `HazardEffect_*_Negative`

The labels are the way to find them in any version of a menu, StarUI's included. The rows below a legendary effect follow from the height of its clip: a picture that reaches higher than the shape it replaces moves every later row down, one that keeps its top and bottom doesn't. The damage clips in the lists (the ones with `kinetic` too) are never shown.

The panel under it, `Content_mc.BGMods_mc.Internal_mc`, is grown by script: `InvItemCard` sets its `height` to the text's height plus 75 or 85 (effects), or 29 units an entry plus 55 (mods). `invitemcard` (which inventory, containers and trade load) and `fanfaremenu` each have the clip and it has no class. A framed picture there is pressed or stretched, and a nine-slice grid over a picture crashes the game. Editing `InvItemCard` in `invitemcard.swf` isn't safe, because the menus that load it carry a class of the same name. What works in the test player: give the clip a class of its own by `SymbolClass`, with `override public function set height`, that goes to a frame cut for that height. (The game's own scripts override the built-in `enabled` the same way.) Not yet seen in the game.

### Category signs of the inventory

`InventoryMenu`, `ContainerMenu` and `BarterMenu` (and their large text files) each have one clip for all the categories (`Icon_Category_NN`, 80 x 80) with 13 frames: `New`, `Weapons`, `Spacesuits`, `Packs`, `Helmets`, `Apparel`, `Throwables`, `Aid`, `Notes`, `Resources`, `Misc`, `All`, `Ammo`. `New` is also "Buy back" in trade.

- *Where it appears:* `TypeIcon_mc` and `DisabledTypeIcon_mc` in the rows `InvCategory`, `ContainerCategory` and `BarterCategory`; in StarUI Inventory also the narrow column (`InvCategoryIconOnly`) and item rows without an icon of their own.
- *Who colours it:* the game tints the clip in the row's timeline, one frame for each rarity. StarUI Inventory sets `transform.colorTransform` on the whole row instead (`InventoryModsBase.onCatListSetEntryText`), and copies the highlight's colour to `TypeIcon_mc`.
- *Pictures in full colour there:* taking the tints out of the timeline isn't enough with StarUI. Hearthlight links the clip to a small class that multiplies the colours of its four parents each frame and sets the inverse on itself (alpha stays as it is). Letters and row keep the rarity's colour.
- Tested outside the game with `sorticons.py` of HearthlightSF.

## Open container panel on the HUD

- On foot it is in `HudRolloverActivationWidget.gfx`, in the ship in `ShipHudQuickContainer`. The line to the object is drawn by script in `HudRolloverWidget` and `HudMenu`.
- A row (`QuickContainerListEntry`) has ten one-frame labels: `Normal`, `Rare`, `Epic`, `Legendary` and `Exotic`, each with a `Selected` twin. `InventoryItemUtils.GetFrameLabelFromRarity` picks the name.
- The widget's own copy of that class stops on every frame, `HudMenu`'s copy doesn't. A player that keeps the first definition it loads shows rows running through all the rarities if `HudMenu` comes first.
- StarUI HUD keeps its rows on the first frame and colours them by script, so art per rarity needs a clip of its own that the script switches.
- StarUI HUD's list has no fixed height. `LootList.updateDimensionAndMode` sets it to the number of items x 36.5 units, at least 1 and at most `iHeight` (390), and `setDimension` draws the plain box from 14 units above the list to 5 below it, under a 30 unit name bar. **An empty container gives a height of 1**, so art scaled to the list is pressed flat there, name bar included. Cut the art to length and never scale it: one clip with a frame for every 2 units of height works, and raising the minimum to 14 leaves an empty container a shallow tray. (The squashed box was seen in game; the cure was only tried outside it.)
- The container's name is `title_tf` in StarUI's header clip, 18 units from the box's left edge. StarUI Injector SF puts its icon to the left of the first letter, about 22 units, so with a drawn rim the name has to start at 34 or so.
- StarUI Injector SF adds its icon to the rollover widget itself, as a loader named `SUII_<icon>`: a white shape in a 64 unit box, scaled to the height of the line. Its middle is the middle of the line of text, about 1.5 units above the middle of the capitals. It is only placed again when the name's box changes. Since 0.24.1 it takes the look of the name beside it (up to 0.24.0 it stayed white): the colour and opacity go on the picture inside the loader, the shadow on the loader. Over the loot list's title the colour goes on the loader itself. Each is only written when the name's changes, so a script in the widget can still recolour and move the loader once a frame. In StarUI's movie `CList.eventDisableInput` is an empty method with one argument, which can serve as the `enterFrame` handler. (Tried outside the game.)
- In game the capitals of that name (size 17, field at -40) have their middle 15.5 units below the top of the name bar. Ruffle draws them about 1.7 units higher, so take heights of text from a screenshot of the game.
- StarUI places the button hints from the box's bounds (right end - 5, bottom + 25), so they follow if `setDimension` draws a taller box.

## Loading screen and title screen

- `LoadingMenu`: `Player_Level_Icon` (`LevelUpIcons.LevelUpIcon`) is put together at run time from three library clips: a patch for the hundreds (`Circle_Blue`, `Diamond_Blue`, ...), one for the tens (`Tens_30_39`) and one for the ones (`Ones_6`). The `_Gray` ones are used when `Initialize` gets true as its second argument. The script asks for `Circle_Purple`, but the clip is called `Cirlce_Purple`.
- The sign in the corner is `Spinner_mc` in `LoadingMenu` and `SpinnerIcon_mc` in `FaderMenu`. No script moves either.
- `MainMenu`: the logo in the middle of the title screen is `GameLogo_mc` (`StarfieldLogoAnim_5`). The script only plays its labels `rollOn`, `rollOnShort` and `rollOff`, so its art can be emptied if the clip, its frames and labels stay. Not yet confirmed in game.
- A picture may be stored in the movie at any size, but the fill matrix has to match it.

## Running a menu outside the game

Whole menus run in the Ruffle player with their own scripts, which shows layout, rarity colours and script-drawn parts without starting the game. It proves nothing about pipelines and filters (see above). What it took:

- **Data:** menus ask `BSUIDataManager.GetDataFromClient(name)` for a `UIDataFromClient`. Fill the object from JSON and call `SetReady` a moment later. The names and fields can be read in the scripts (`PlayerFrequentData`, `WeaponData`, `HUDRolloverActivationData`, ...).
- `scaleform.gfx.Extensions.visibleRect` must return a rectangle, 0 0 1920 1080.
- A .gfx file has no FileAttributes tag. Without one the player takes the movie for ActionScript 2, so add it with the ActionScript 3 flag.
- The game accepts classes defined before their base class, the same class in several movies, listeners that take fewer arguments than they get, and new properties on sealed classes. Ruffle needs classes in order, one definition of each, the "needs arguments" flag on methods, and dynamic classes.
- The game finds frame labels regardless of case: `TabTextButton` asks for `Selected`, the frame is called `selected`. Ruffle doesn't, so rename such labels in the copy you test.
- Functions that an SFSE plugin puts on a menu (Fields of Expertise gives the skill menu `SkillsCatGetPoints`) can be stood in for by a static method of a class added to the test copy: one line at the start of a method that runs early sets the property to it.
- Imported clips (`ImportAssets2`) are best merged into one movie, and the text keys (`$...`) replaced from `translate_en.txt`.

## Mod installers (FOMOD) for interface files

- Starfield has loose menus, not plugins, so an installer can only recognise another mod by a file such as `SFSE\Plugins\Name.dll`. In Mod Organizer 2 a `fileDependency` on anything but a plugin counts as missing unless the FOMOD installer's `use_any_file` setting is on. Vortex (read in the source of 1.13.7) asks its list of plugins for every file, so anything but a plugin is always missing there and no setting changes that. Use "Optional" as the default type and "Recommended" when the file is found, and say in the text which mod is needed.
- An installer can find out whether it can see files at all: `Starfield - Interface.ba2` is in every player's `Data` folder, so a `fileDependency` on it with `state="Missing"` is true only when `use_any_file` is off (Settings > Plugins > Fomod Installer, off by default). Put it in the `<visible>` of an install step to show a page that explains the setting, or in a pattern after the one for the mod's own file, to tell "this mod isn't there" from "can't tell". `InstallerFomod::fileState` has the check: plugins go to the plugin list, everything else returns `STATE_MISSING` when the setting is off. The installer keeps no record of earlier choices. Let each option that nothing else identifies leave a small text file of its own in `Docs\<mod>\`, and ask for that file next time: with `use_any_file` on, the choice comes back by itself.
- In a group where one option has to be picked, Mod Organizer 2 takes the first pattern of an option that fits, then checks the first option that is "Recommended". So give each option "Optional" patterns for the mods that win over it before its own "Recommended" one, and exactly one is left.
- A mod that has only menus under the game's own names can't be told by a file. On a first install, its menus lying there loose say that some mod supplies them, not which one.
- When two pages decide one file, set a flag with each option and install the file from `conditionalFileInstalls`. Two options that bring the same file are settled by their order otherwise, which nobody sees.
- Mod Organizer 2 shows `fomod/screenshot.png` as the installer's picture.
- `pyfomod` contains the format's schema (`fomod.xsd`), good for checking `ModuleConfig.xml` before a release.

## The markers of the watch's compass (`PlayerHudComponents`, 2026-12-27)

Read in the game's files and scripts, tried in Ruffle. Not yet confirmed in game.

| Shapes | What | Clip |
|---|---|---|
| 1 to 12, 14 to 21 | Quest target and quest door: ground, resting state, pulse and flash (44 frames) | `FloatingTarget`, frames `Quest`, `Recon`, `QuestDoor` |
| 23 and 24, 28 to 38, 41 | Location and companion, quest on another planet, quest not followed | `FloatingTarget`, frames `Location`, `offPlanet`, `inactiveQuest` |
| 45, 48 | Player's marker, enemy | `PlayerSetMarker`, `EnemyCompassIcon` |
| 50, 55, 57, 61 | Door, above or below, over the horizon, player's marker on the compass | `CompassMarkerWidget` |
| 128 | Suit protection recovering | `envAlertIcon_103`, frame `HazardEffect_RestoreSoak` |
| 1376 to 1382 | Mine and grenade beside the ammunition, one lower in the large text file | `MineIcon_29`, `GrenadeIcon_30` |

- `BottomRightGroup` only chooses between grenade and mine. No script in this movie goes to the red `Near` states. Those show from `ExplosiveIndicator`, which has its own copies.
- `HUDMenu`, `Markers`, `ShipReticle`, `DataMenu` and `InventoryMenu` hold more copies of some of these shapes. The quest marker with a height arrow is `MissionMarker` from `Markers.swf`.
- Mission and enemy markers turn with their direction (`rotation`), so strong light from one side turns too.
- The flash of the `offPlanet` marker paints its clips in one colour (0 x + colour). Shaded art needs a multiplying tint there.

## A second look for the HUD without touching scripts (2027-01-01)

Worked out on the files and a test bench, not yet confirmed in the game.

- The HUD's art can be swapped by replacing only the leaf shapes, with the same id and box. The fades set alpha and matrix on every frame, so a change to a placement is overwritten; a change to the shape isn't.
- Solid fills are in every pipeline list, so a look made of plain colours needs no check for masks, tints or 3D. A soft edge without a gradient or filter: about ten areas inside each other with low alpha each, cut so that none overlap.
- `hudmenu` and `hudrolloverwidget` import `InvItemCard.swf`. The HUD's chain is `.gfx` and the inventory's `.swf`, so the game probably takes `invitemcard.gfx` for the HUD and `invitemcard.swf` for the inventory. That is an inference from the extensions.
- `playerhudcomponents`: the oxygen and CO2 arcs, view cone, rim and glass of the watch are shapes of their own. The bars of health and boost pack share a 6x6 leaf that is scaled; the boost pack's mask uses the same clip, so give it a copy before making the bar thinner.
- The word over the health bar is HTML text with `$health` in lower case. Colour alone doesn't hide it: take the key out and leave the field, because scripts use it.
- The glass over the boost bar lies above the bars and below the word. A ground put in its place needs an opening where the bar is.
- `HUDMessagesMenu` and the one in `commsrelaydevice` (ChronoMark MK II) have the same pieces, so one rule serves both.
- Quest notices for a bench: `QuestUpdateData.QuestUpdatesA` with `uType` 3 for a new mission, `bShowObjectives` and `ObjectiveDataA[].strObjectiveText`.

FOMOD: if a look and a mod's version both decide a file, let two flags pick one folder (`conditionalFileInstalls`) and leave the file out of the option's own folder. Then no file comes from two folders and no priority matters.
