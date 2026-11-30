Metroid: Zero Mission - PC port (work in progress)

1. Double-click mzm.exe.
2. Choose SELECT ROM and pick your Metroid: Zero Mission .gba file,
   or drag the .gba file onto the window.
3. Choose PLAY.

Works with the USA, Europe and Japan versions, plus (experimental) the
USA and Europe prototypes. The launcher works out which one you have
and starts the right game in the same window. A ROM that has been
modified (patched, hacked, or not a clean dump) shows a yellow warning;
you can still try it, but it may glitch or crash.

Keep everything in this folder together: mzm.exe, SDL2.dll and the
"regions" folder (the game for each version, plus .sym files used for
crash reports).

If the game crashes, it saves a report to mzm_crash.txt in this folder.
Send that file so the bug can be fixed.

The ROM is remembered for next time (mzm_pc.ini). Saves go to
mzm_<version>.sav in this folder. F11 = fullscreen. CONTROLS in the
menu shows the keys.

This program contains no game data: graphics, levels, music and sound
effects are read from your ROM. Use a dump of your own cartridge.

Sound plays through your default audio device. If the ROM's sound data
can't be found (some heavily modified ROMs), the game runs silently.

Not done yet: it has not been played through with a real ROM, and the
music hasn't been compared with the real game, so expect bugs.
