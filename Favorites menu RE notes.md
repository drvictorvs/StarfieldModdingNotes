# Favorites menu (`FavoritesMenu`, Starfield 1.16.244, 2026-12-31)

Read in the scripts of `favoritesmenu.swf` (the game's, and Faster Favorites Menu's) and disassembled from `Starfield.exe`. The way to set an icon below is built in StarUI Injector SF 0.24.0; **not yet confirmed in game.**

## What the movie gets

- Feed `FavoritesData`: `aFavoriteItems` (12), `ItemToBeAssigned`, `uStartingSelection`. Each entry (its fields are registered at `141ebc370`): `sName, uCount, sAmmoName, uAmmoCount, iconImage, bIsEquippable, bIsEquipped, bIsPower, aElementalStats`. There is no FormID or handle in it.
- `iconImage` is `{iFixtureType, sDirectory, sImageName}`; type 2 (`ImageFixture.FT_SYMBOL`) is a class from a SWF. Filled at `141ebc960` for items and `141ebc6a0` for powers:
  - weapons: a class from `WeaponIcons.swf`, named by a keyword of type `0x35`, else `Weapon_Generic`
  - other items: one class per kind, inside the menu's own file: `Mine, Grenade, Pack, Helmet, Spacesuit, Apparel, Drink, Food, Meds`
  - powers: a class of `PowersLibrary.swf`
- **From a slot to its item:** `141ec3580` compares the slot's index with the signed byte at `BGSInventoryItem+0x24` (`unk24` in CommonLibSF). So a pass over the player's inventory, taking the items with 0 to 11 there, gives each slot's base form without any new Address Library ID. The powers are forms in an array at `FavoritesManager+0x440`.

## How a slot draws its icon

- `root.Menu_mc` is the `FavoritesMenu`. `GetEntryClip(slot)` is public and returns the slot's `FavoritesEntry`, whose public `LoadIcon(entry)` unloads the old icon and loads `entry.iconImage`. It reads nothing else of the entry but `bIsPower`, so an object with those two members is enough to show any icon.
- `SymbolLoaderClip` looks for the class `sImageName` in the menu's domain, else loads `<sDirectory>.swf` into it, then makes one and fits it to `BoundClip_mc`. The class must be a `MovieClip`: the instance goes into a variable of that type. A name that starts with `CCSUP` is taken as the file's name as well.
- `Icon_mc` has a colour transform with multiplier 0 on the timeline, so every icon is one flat colour (the game: `B7B7B7`, selected `363636`), whatever its own colours are.
- `BoundClip_mc` grows over the first three frames of the icon clip (scale 1.2, 1.6, 2.0). An icon fitted before that comes out small.
- The menu sets all twelve icons again on every update of `FavoritesData`. A function given to `BSUIDataManager.Subscribe` after the menu's own runs right after it, in the same dispatch.
