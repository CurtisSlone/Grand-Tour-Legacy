GRAND TOUR LEGACY
=================

A new game that plays the cars and tracks of your own Gran Turismo 1 to 4 discs. Nothing from a disc comes with it: you
need disc images of games you own.

Start
-----
1. Put your disc images into the ROMS folder. Gran Turismo 2 is needed; the others are up to you.
2. Start game.exe (Linux: ./game) and open Library. Choose the file for each game with left and right, then Install: about
   5.5 GB and 20 to 30 minutes for all four. Stopping, or closing the game, loses only the game it was at: choose its file
   and Install again. The game starts itself again when it has new games to show.
3. New Game starts a career: a name, then a fresh start or the cars of a Gran Turismo 2 memory card. There can be as many
   careers as you like; the Saves page loads, names, copies and deletes them.
   A race of the Endurance League is saved at each of your pit stops: Continue in the league's list goes on from there.

To add a game later, put its disc image into ROMS and open Library again. To install one again, from the same or another
file, choose a file for it: the installed files are replaced only when the new ones are complete.

Your Gran Turismo 2 cars
------------------------
1. Put a copy of your memory card file into the saves folder: .mcr, .mcd, .gme, .vmp, .mcs and others are read.
2. New career: New Game, Start with, left and right to the card. A career you have: Garage, Import cars.
3. The cars come with their parts, settings and colors. Money, licenses and races won stay in Gran Turismo 2.
The card shows up while the game runs, with the reason if it cannot be used, and is only read. Saves of the American game
work; one of the European or Japanese game is refused unless everything in it fits the game you installed.

Mods
----
A mod that is a whole disc image can add its cars and tracks to a game that is already installed. Put the mod's image,
already patched, into ROMS, then open Library, Mods: choose the Mod file and the game it is for, then Install mod. Its
cars and tracks are in Arcade Mode with the mod's name. The game itself stays as it was, and Remove mod takes them out
again. Installing that game again also takes them out: install the mod again after it.

Your own mod: drive a car in Arcade Mode, then Library, Mods, Export car. Its files are in the MODS folder next to
ROMS, with a README of the steps. Check mod and Install mod put your changed car beside the original.
Export track does the same for the course of that race: its names, light, sky and pictures.
Share mod makes one small .gtmod file of your changes to give to others. They put it into their MODS folder and install
it the same way. It holds only what you changed, so they need the same game and the same car installed.

Windows may warn about a program it does not know: More info, then Run anyway.

Folders
-------
ROMS       your disc images (only read; not needed after the install)
content    what the install made, and content\game: the game's own menu and pictures (do not delete that one)
saves      your careers and ghosts, and Gran Turismo 2 memory cards to import
music      your own music, if you like: MP3, OGG, FLAC and WAV, in folders too (made by the game, which lists it at its start)
logs       what the game writes about each start (made by the game)

Controls
--------
Controller: D-pad or left stick, Cross to select, Circle to go back. Xbox controllers work, and DualSense and DualShock 4
by USB or Bluetooth with no other program. Vibration is under Options, Controllers.
Keyboard: arrows, Enter to select, Esc to go back. In a race: W / S throttle and brake, A / D steer, E / Q shift up and
down, Space handbrake, R reverse, V view, C look back, Esc pause.
Music: hold Select and press R1 for the next song, L1 for the one before. Keyboard: . and , (full stop and comma).
Options, Sound has what plays in races (Race music: your own songs too), the music's volume and the song display.
F11: full screen. Options changes the buttons and keys. The game keeps what you change there in game.cfg, which it makes
at the first change; delete it for the first settings.

If something goes wrong
-----------------------
The logs folder has game.log, and game-error.txt when the game had to close. The install writes content\install-gt1.log to
gt4. The log of the last session that installed something is kept as logs\game-install.log.
If a DualSense or DualShock 4 misbehaves: add the line  playstation-pads = off  to game.cfg and use Steam or DS4Windows for
it. logs\game.log has the lines about it ("controllers: ...").
To record a session for a bug report, add the line  record = recordings  to game.cfg (a plain text file beside the game).
If the window closes at the start: start the game again, a few times if needed. It leaves out the graphics interface that
stopped it and tries the next one (logs\game.log says which). Options, Display has "Try all graphics again".
Linux: it needs a Vulkan or OpenGL graphics driver, and PipeWire or PulseAudio for sound (most systems have them).
