# Change log

## Version 2.0.0.1

### Extension (`ClientExtension.hdl`)

**Performance**

- Better frame rate in scenes with many visual effects.
- The area map now costs much less performance.
- New in-game frame limiter (`/maxfps`, 60 by default).

**New features**

- Player / DM button on the main menu.
- Login no longer waits for the old master server; the account password is optional.
- Override subfolders can be excluded. Create `ClientExtension.ini` next to `ClientExtension.hdl`, with a section `[Override]` and a line such as `Exclude=ee_*;my_tests` (names separated by `;`, `*` and `?` allowed).

**Fixes**

- The menu frame limiter now also works when the game is in the background.
- Trees no longer bend more when the frame rate is higher.
- Fixed scaled-down objects not being lit by nearby lights.
- Fixed missing feats in the context menu when a character has many of them.
- Fixed a few other game bugs (camera mode setting, conversation camera, game time calculations).

### Launcher 2.0.1.0 (`NWLauncher.exe`)

- Faster game startup.
- The launcher now starts the game located in its own folder first.

## Version 2.0.0.0

ClientExtension V2 is a new implementation of Client Extension for Neverwinter Nights 2 (1.23.1765). It aim to do everything Skywing's Client Extension 1.0.0.32 did, and adds its own fixes and features.

### Changes from 1.0.0.32

- Copy and paste in text fields (Ctrl+A, C, X, V), with a visible selection.
- Multi-floor walkmesh, movement and path prediction (needs the `xp_walkmesh` server plugin).
- Distant objects no longer stay frozen on their most detailed model.
- Fixed white dots in the fog near point lights (objects).
- Accented and typographic characters are now accepted in text fields.
- Weather: correct rain density when entering an area, rain sounds, and a wind setting for trees.
- Several clients on one computer: `NWLauncher.exe -multiclient -home [folder]`.
- Menu frame limiter (`/menufps`, 30 by default) to reduce CPU and GPU use in the menus.
- Temporary item properties (`/tempprops`).
- Fixed the display of the GOG version window size.
- Fixed crashes with cone and bolt targeting indicators, and with visual effects attached to a missing bone.
- Many internal fixes and safety checks.

### Bugs of Client Extension 1.0.0.32 that are fixed

- `/dm` and `/d` were not accepted (also from the send message window).
- `/saverules` looped forever; one command crashed the client; a lock was never released.
- A whisper in a conversation was shown as "[Unknown]".
- `/formattext`: lowercase `<c=...>` was ignored, red and blue were swapped.
- `/resetwinpos` stretched the player list over the whole height.
- Area map: bands never repainted, cursor never recentered, random height sent to the server.
- Path prediction: no path at the left edge of an area; paths crossing walls beyond 1000 points.
- Server browser: room change ignored; list never ended after an error.
- Clock: two time bases in the game, overflows.
- Files: valid localized descriptions rejected ("Too long string"), booby-trapped GFF files taking almost forever, uncompressed walkmeshes always rejected.
- Spells: a level above 9 was counted as level 0.
- Launcher: more robust injection (addresses, long paths, failures reported, folders with accented characters).
- Stack overflow on an oversized datagram, null pointers, fonts and libraries never released, divisions by zero, out-of-range indexes.

### Not available yet

- Session mirror (not planned).
- Standalone DM client.

### Credits

Originally based on the behavior of NWN2 Client Extension 1.0.0.32 by Skywing.
