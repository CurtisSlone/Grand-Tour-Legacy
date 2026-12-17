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

To add a game later, put its disc image into ROMS and open Library again. To install one again, from the same or another
file, choose a file for it: the installed files are replaced only when the new ones are complete.

Windows may warn about a program it does not know: More info, then Run anyway.

Folders
-------
ROMS       your disc images (only read; not needed after the install)
content    what the install made, and content\game: the game's own menu and pictures (do not delete that one)
saves      your careers and ghosts, and Gran Turismo 2 memory cards to import
logs       what the game writes about each start (made by the game)

Controls
--------
Controller: D-pad or left stick, Cross to select, Circle to go back.
Keyboard: arrows, Enter to select, Esc to go back. In a race: W / S throttle and brake, A / D steer, E / Q shift up and
down, Space handbrake, R reverse, V view, C look back, Esc pause.
F11: full screen. Options changes the buttons and keys. The game keeps what you change there in game.cfg, which it makes
at the first change; delete it for the first settings.

If something goes wrong
-----------------------
The logs folder has game.log, and game-error.txt when the game had to close. The install writes content\install-gt1.log to
gt4. The log of the last session that installed something is kept as logs\game-install.log.
To record a session for a bug report, add the line  record = recordings  to game.cfg (a plain text file beside the game).
Linux: it needs a Vulkan graphics driver.
