# [Mod-Organizer 2](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2)

- [Project Page](https://github.com/ModOrganizer2/modorganizer)
- [Nexusmods Page](https://www.nexusmods.com/skyrimspecialedition/mods/6194)

Mod Organizer 2 _(MO2)_ is a mod manager for multiple games _(mostly for mods from [nexusmods](https://wiki.nexusmods.com))_.

It is the predecessor of the [Vortex Mod Manager](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex)
and is still actively developed by the open source community.

![Mod-Organizer 2](https://github.com/frostworx/repo-assets/blob/master/pics/Mod-Organizer-2-gui.jpg)

**site-note**: **steamtinkerlaunch** also has built-in support for [Vortex Mod Manager](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex)

## Features

MO2 is windows only, but **steamtinkerlaunch** tries to close this gap as good as possible
by seamlessly integrating it using [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)/[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) without any configuration required.

**All processes are zero-config and fully automated:**

- download of the latest version
- installation into an own [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)/[Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata),
  using an automatically picked/downloaded [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) compatible [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)/[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version
- the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)/[Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) path can be configured in [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu)
- find all supported installed games from Steam
  - by autogenerating an own `libraryfolders.vdf` pointing to all real Steam Library Paths
  - by creating registry entries pointing to to game dirs _(if required - most Bethesda games)_
- create and update symlinks for all found game config directories of all found games in the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) directory
- create initial MO2 instances for every found game
- create and update the nxm-protocol mime type for directly opening nxm with MO2 _(renaming that from [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex) when found)_
- every supported game can start MO2 with its own instance directly from steam before starting the game
  - either by starting the MO2 gui
  - _(NOT READY: or by silently load the game with MO2 mods enabled)_**


## Installation

MO2 can be installed via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) by using
- `steamtinkerlaunch mo2 install` or `steamtinkerlaunch mo2 i` _(to only install it)_

When starting MO2 via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) _(`steamtinkerlaunch mo2 start` or `steamtinkerlaunch mo2 s`)_,
[Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) or [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon),
althout it is not installed yet, it is automatically installed and all above automations are applied before it is started._

## Starting

MO2 can be started either in regular [Game Mode](#Game-Mode) or in [Standalone Mode](#Standalone-Mode)

# Quick Start
- [Game Mode](#Game-Mode): Drag a supported game into a _(self created)_ "MO2" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) & start the game _(using **steamtinkerlaunch** of course)_ 
- [Standalone Mode](#Standalone-Mode): `steamtinkerlaunch mo2 start` or `steamtinkerlaunch mo2 s`

# Game Mode
When MO2 is started through a regular game launch via Steam, it is started in "Game Mode", means
- if using the `gui` [MO2 Mode](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes), the game can be started from inside the MO2 gui,
- _(NOT READY: if using the `silent` [MO2 Mode](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes), the game is started automatically with the enabled mods applied silently using MO2)_

The game mode can be enabled by setting the [MO2 Mode](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes) to ~~either~~ `gui` ~~or `silent`~~
per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)/[Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#game-config)

or by simply dragging a supported game into a `MO2` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) _(see [MO2 Modes](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes))_
_(which will set the [MO2 Mode](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes) automatically to `gui`)_

In "Game Mode" MO2 is started inside the game [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)/[Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
using the same [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) like the game 
[DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) is **not** automatically installed into that pfx by **steamtinkerlaunch**, so MO2 likely is started with built-in Mono.


# Standalone Mode

When starting MO2 via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) _(`steamtinkerlaunch mo2 s` )_,
[Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) or [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon),
MO2 is started in standalone mode in its own [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)/[Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
with its own [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions).
[DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) is automatically installed into this pfx when MO2 is installed
using automatically picked/downloaded [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) compatible [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)/[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version.
In standalone mode MO2 is started as `gui` automatically, and starting any game from inside MO2 instance is not possible.
This mode is only meant to configure mods for one or multiple games - not to start one!
It is not recommendable to press the `Start` button in this mode, because the start attempt will use the MO2 [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) **!!**

No matter which mode is used, all MO2 data _(configs, downloads...)_ are stored in the MO2 [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
and just symlinked into the game [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) when using the "Game Mode".

## Options

![Mod-Organizer 2 Options](https://github.com/frostworx/repo-assets/blob/master/pics/Mod-Organizer-2.jpg)

Although being zero-config, **steamtinkerlaunch** has several configuration options for MO2
_(with own MO2 [Category Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Category-Menus))_

- the default standalone [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) path can be configured _(default is regularly `~/.config/steamtinkerlaunch/mo2/compatdata/`)_
- the [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) for the standalone mode can be configured _(default is a [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) compatible Proton.
  Please read the link before changing the Proton version, as it might break dotnet compatibility!)_
- the start mod of MO2 can be enabled per game - see [MO2 Modes](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Modes)
- the timeout `WAITMO2` of the requester asking if and how MO2 shall be started before the game start can be configured per game - see [MO2 Requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2#MO2-Requester)

# MO2 Modes
**steamtinkerlaunch** offers several modes to use MO2 which can be set per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)/[Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#game-config)
the mode _(`MO2MODE`)_ can be either
- `disabled` _(default - MO2 is not used)_
- `gui` _(MO2 is started as a gui)_
- ~~`silent` _(the game starts directly with MO2 applying enabled mods silently - if no mod is enabled `gui` mode is forced)_~~

_(when using the `MO2` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories), the Mode is set to `gui`)_

# MO2 Requester
If the timeout value `WAITMO2` is greater 0 _(default is 2)_ and `MO2MODE` is not `disabled`, a requester will open when starting the game with following options:
- `MO2 GUI` _(set the `MO2MODE` mode to `gui` for this run - so start the MO2 gui before launching the game)_
- ~~`MO2 SILENT` _(set the `MO2MODE` mode to `silent` for this run - so start the game with silently applying enabled mods using MO2)_~~
- `CANCEL` _(set the `MO2MODE` to `disabled` for this run)_

~~**!** If the requester timeouts, the mode is automatically set to `MO2 SILENT` for the following reasons:~~
~~- if starting a game via [VR](https://github.com/frostworx/steamtinkerlaunch/wiki/VR), the user can seamlessly start the game without having to interact with the gui.~~
~~- if using the `MO2` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories), it is still possible to apply mods silently, by letting the requester timeout~~

## Command line options
There are several more `MO2` [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) options besides those mentioned above.

## Files
As there is no _(?)_ official way to list all games supported by MO2 with its name and [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID)
**steamtinkerlaunch** ships and utilizes an own _hardcoded_ list with supported games to make above automations even possible, which includes
two variants of the game name, the [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) and the Nexusmods gamename _(used to categorize the nxm downloads)_
The file can be found in the global misc dir of the **steamtinkerlaunch** installation _(regularly in `/usr/share/steamtinkerlaunch/misc/mo2games.txt`)_
and needs to be updated when MO2 adds support for new games, or when a [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) is missing in the list _(some games have different ids in different countries)_


##### Troubleshooting
MO2 doesn't start? _(maybe dotnet related -see #Notes)_

For troubleshooting/reporting a bug you might want to do the following clean test:
for a clean test do the following:

1) rename `~/.config/steamtinkerlaunch` # to make sure no changed configuration conflict
2) delete `/dev/shm/steamtinkerlaunch` recursively # to make sure temp files do not conflict
3) `steamtinkerlaunch mo2 start`
4) wait, many things happen under the hood, so be patient. the more modable games are installed, the longer it takes.watch the status windows. you might also want to read the steamtinkerlaunch wiki for vortex meanwhile _(again)_
5) either see mo2 start or check/upload at least the just created `steamtinkerlaunch.log` in `/dev/shm/steamtinkerlaunch/` _(`installDotNet.log` might be interesting as well)_


## Notes
MO2 regularly uses dotnet _(4.8)_
Apart from several _(minor/cosmetical?)_ warnings, it seems to work fine though with preinstalled mono.
When MO2 is installed into its own standalone [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata),
**steamtinkerlaunch** automatically/by default uses an own [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) compatible Proton version for the pfx and also installs [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet) automatically.

