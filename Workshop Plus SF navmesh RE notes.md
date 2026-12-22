# Workshop Plus SF: navmesh (RE notes, Starfield 1.16.244)

Asked by a user (2026-12-12): what happens to the navmesh when statics are moved. Read from the exe only; nothing here is tested in game.

## Three kinds of navmesh in the exe

- **Authored** navmesh (`NavMesh` forms, form factory type 0x57) in handmade cells: cities, interiors, POIs. It's baked when the cell is made, with holes where static collision stood. Nothing at runtime rewrites it.
- **Generated at runtime**: the Recast-based `BSNavMeshGenerator` (task graph `BSNavMeshGen*Task`, settings `[NavMeshGen]`, `bDisableNavMeshRuntimeGen`), used by `BGSPlanet::NavMeshGen` (procedural planet tiles) and for ships (`Spaceship::DynamicNavmeshCompleted`, `bUseEmbeddedSpaceshipNavmesh:Spaceship`).
- **Dynamic navmesh** (`DynamicNavmesh` singleton, global ID 938195, built at 140692c30; `DynamicNavmeshService`; settings `[DynamicNavmesh]`, `bEnableDynamicNavmesh`, `fUpdateDelayTimeSC`): cuts holes in loaded navmesh around tracked objects, injects navmesh that objects carry, and stitches the two with portals (debug settings `bRenderDebugCutHoleNavMeshData`, `...InjectedNavMeshData`, `...ConnectPortal...`). This is what outposts use for what you build. A separate `NavMeshObstacleManager` follows Havok bodies for moving obstacles.

## What triggers an update

- The engine's reference position update **57098** (reached from MoveTo 118176 → 57095 → 57097 → 57098; other caller 57081; 57097 also called from 119908) calls **49579**`(DynamicNavmesh*, ref)` on every move. If the service is on (889730, state +0x454 == 1) and 49589 accepts the ref, 49579 adds the ref to a pending set (+0x408) and posts a command (39823) with its form ID. The workshop item classes also call it: `SingleWorkshopItem` moved 74098, plus 74089, 74090, 74164, 73749 and 121739. 49580 (add/remove; callers include 121616, 73714, 73804, 63194, 63434) and 49578 are the other entry points.
- So a workshop move and the plugin's undo (MoveTo) both reach it.

## Which references count (49589)

- The cell (49571 → **49574**) must be attaching or attached (`cellState` +0x4F == 9 or 10), not form flag 0x40, and not cell 888029. Interior cells whose +0x58 → +0x68 is 2 never count. Type 1 (ship interiors, by GetSpaceship's test) counts only with cell flag 0x8000 (meaning unknown).
- Base type (49588): ACTI 0x1E, CONT 0x24, DOOR 0x25, STAT 0x29, SCOL 0x2A, PKIN 0x2B, FURN 0x2F. MISC, LIGH, MSTT, FLOR and the rest don't count. Doors need `UpdatesDynamicNavmeshKeyword` or 59784(base); actors (0x4B) go through 101336.
- Then **49590**: base vfuncs +0x340 / +0x348 false, and one of these:
  - **73680**: a workshop item. That means 73766 (linked through `WorkshopItem` 913293 to an ACTI with `Workshop` 913255), minus refs with `OutpostInteriorCollisionPrimitiveKeyword` (913218, via 73770) or `OutpostPackinCollisionPrimitiveKeyword` (913216).
  - Ref form flag 0x200.
  - The ship-interior branch: 50112, and no extra 0xD5.
- The base must also have collision data (45243).
- In ship interiors with 0x8000 there is an extra exclusion through the ship's base (43115).
- Last: `IgnoredByDynamicNavmeshKeyword` (DO 895978, form at 895979) removes a ref; `UpdatesDynamicNavmeshKeyword` (DO 895976, form at 895977) adds one that wouldn't count otherwise.

## What this means for the plugin

- Objects the plugin adopts are linked to the workshop with `WorkshopItem`, so they pass 73766/73680 and are tracked like things you build: a move re-cuts the navmesh around them. Moved objects stay linked after workshop mode (README "Not yet"), so they stay tracked. Borrowed ones go back to their own workshop, so they're still workshop items.
- Not tracked: loose items, lights, movable statics and plants, and anything unlinked.
- Likely, not checked: an authored cell keeps its baked hole where a moved pre-placed object stood, because the dynamic system cuts and injects but doesn't regenerate authored navmesh.
- Load doors: the navmesh's door link and the teleport destination stay put.
- Unknown:
  - whether objects linked to a removed Decorate marker still count (73766 needs the linked ref to be an ACTI with the Workshop keyword; deleted refs may still resolve);
  - whether the cuts are rebuilt after loading a save (`fLoadGameDynamicNavMeshOpTimeoutInSec:LoadGame` suggests dynamic operations are redone at load);
  - which ships have the 0x8000 cell flag;
  - whether `fWorkshopBudgetNavmeshCost` (913541; used by 73919, 121561) charges adopted items against an outpost's budget.
