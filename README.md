# Dark Cloud Modded Co-op

**[Join the Discord](https://discord.gg/QbbnSPR5p)** for help, news and people to play with.

[Dark Cloud Co-op](https://github.com/Jepjr/Dark-Cloud-Co-op) (online co-op for the Chronicle PC port of
Dark Cloud, by Jepjr) built with mods from [dark-cloud-mods](https://github.com/rebell0w/dark-cloud-mods):
Modern Grass & Relief, HD and Remastered Textures, Shader Packs, Seasons, Weather, Distant Hills, Game Fixes,
Modern Movement, Modern Camera, First Person Combat, Modern Sky, Companions of Terra, Fishing Overhaul, Georama Plus,
Norune Farmyard, Remastered World Map, Waving Cloth, Jiggle Physics, Water Remaster, Holstered Weapons, Green Cloud, More Options, Instruments, More Dungeons, Beyond the Walls, Open World, Ride Dran, Celestial Terra, Character Overhaul, Weapon Remaster, 3D Trees and the Dev Tools
console (`tp` / `tpa` between players). Each release lists its mods in `VERSION.txt`.

## Play (no Mod Manager)

1. You need Chronicle set up with your own Dark Cloud disc (the co-op README explains it).
2. Download the zip from **Releases** and unzip it into your `Chronicle` folder, so you get
   `Chronicle\mods\Dark Cloud Co-op Graphics`. Delete the old folder's `game` first if you are updating
   (keep `save`).
3. Run `Play Dark Cloud Co-op.exe`. The first time, and after every update, it first makes the HD data
   (`port\run\data_gfx`: your game data, the texture packs and the mods' own models and maps) in a window of its own;
   close any other Dark Cloud that is running first.

Both players need the **same release**: the game only links when the builds match. If they don't, the joining player's
title screen says which mods and versions are missing (**MULTIPLAYER > MODS** has the whole list, and the mods in your own
game) and offers to download the host's version: press Cross twice, and the game closes, gets it from **Releases**, keeps
your `save` and starts again. That works for versions posted there; for a host's own build, ask them for their zip.

**Crash reports** (you choose, asked once): if the game crashes, a report zip is saved in `save\crash-reports` (both
players' logs, the version and where it crashed; IP addresses and your Windows user name taken out) and its folder
opened. Nothing is sent by itself: send the zip to rebel. Change the answer in `save\crash-reports.txt` (yes / no).

The HD textures come from each player's own `mods\HD Textures` and `mods\Remastered Textures` folders (they are
too big for the zip). Both players should have the same copies: a different texture pack can draw the town clock
or the dungeon mini-map from the wrong part of its picture. To check, close the game and rename
`Chronicle\port\run\data_gfx\textures\gedit\system` and `...\textures\dun\mpd_pack` (they are links: the
originals stay as they are); if the clock and map look right then, swap texture packs with the other player.

## Build it yourself (Mod Manager)

With the [Dark Cloud Mod Manager](https://github.com/rebell0w/dark-cloud-mod-manager): turn the mods on and
press **Co-op Build & Play**. It builds co-op from every enabled mod made for co-op, leaves the rest out
(it lists them), and writes `Modded Co-op.zip` to send to a friend.

In co-op: only player 1 plays an instrument (from the controller; a PC or MIDI keyboard only makes sound), a
dungeon floor keeps running while you fish it, Georama Plus has no mouse building, undo, zoom or grid, and Beyond the
Walls plays without its own music.
