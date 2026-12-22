# Starfield modding notes

Reverse-engineering notes for Starfield 1.16.244.0, written while making SFSE plugins. IDs are Address Library IDs from `versionlib-1-16-244-0.bin`; they don't carry over to other game versions unless checked.

- [Starfield 1.16.244 RE notes](Starfield%201.16.244%20RE%20notes.md): method, locks, worn items, editor IDs, highlighting, dialogue camera, input, moving objects, keybindings
- [Pilot seat camera and free look](Pilot%20seat%20camera%20and%20free%20look%20RE%20notes.md): cockpit view limits, free look, ship steering input
- [Companions, pathing and airlocks](Companions%20pathing%20and%20airlocks%20RE%20notes.md): AI step, path requests, followers, airlock and elevator links
- [Menus: per-frame call and Scaleform threads](Menu%20per-frame%20call%20and%20Scaleform%20threads%20RE%20notes.md): where it's safe to touch a menu's movie
- [Official plugins and DLC ownership](Plugin%20loading%20and%20DLC%20ownership%20RE%20notes.md): how the game decides which official plugins load
- [Ship builder and workshop](Ship%20builder%20and%20workshop%20RE%20notes.md): workshop engine, scanner lookup, creating references
- [Workshop Plus SF: menus, history and saves](Workshop%20Plus%20SF%20menus%2C%20history%20and%20saves%20RE%20notes.md): menu buttons, selection, pack-in crash, undo/redo
- [Workshop Plus SF: navmesh](Workshop%20Plus%20SF%20navmesh%20RE%20notes.md): what updates the navmesh when objects move

Much of this comes from static analysis alone. Each note says what was confirmed in game.

`tools/sfre.py` and `tools/addrlib.py`, mentioned in the notes, are in the `MoreInformativeConsole-SF` repository.
