<img align="left" width="64" height="64" src="https://github.com/frostworx/repo-assets/blob/master/pics/steamtinkerlaunch-logo_64px.png" alt="**SteamTinkerLaunch** (short **stl**) is a Linux wrapper tool for use with the Steam client">

**Steam Tinker Launch** (short **stl**) is a Linux wrapper tool for use with the Steam client
which allows customizing and start tools and options for games quickly on the fly *(see [Detailed Features](#Detailed-Feature-List) below)*

By using a versatile configuration structure it is both easy to set up and flexible.

Please see the [Readme](https://github.com/frostworx/steamtinkerlaunch/blob/master/README.md) for general information, installation, and basic usage.

# Detailed Feature List
Here is the full list of features of stl with corresponding documentation in the wiki. All pages can also be found on the sidebar. Please feel free to open an issue for any corrections or additions to the wiki.

### External Tools
All external 3rd party programs which can be enabled for game launch can be found here, including their corresponding options.

* [Boxtron](https://github.com/frostworx/steamtinkerlaunch/wiki/Boxtron): support via `DOSBox` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
* [Cheat Engine](https://github.com/frostworx/steamtinkerlaunch/wiki/Cheat-Engine): automatic CheatEngine download, install, autostart per game and autostop on game exit *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*
* [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty): automatically start 32bit Games using the container Conty *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*
* [GameConqueror](https://github.com/frostworx/steamtinkerlaunch/wiki/GameConqueror): automatically open gameconqueror (scanmem gui) with the game exe on game launch *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*
* [GameMode](https://github.com/frostworx/steamtinkerlaunch/wiki/GameMode): start/stop gamemode per game
* [GameScope](https://github.com/frostworx/steamtinkerlaunch/wiki/GameScope): start/stop gamescope per game
* [Luxtorpeda](https://github.com/frostworx/steamtinkerlaunch/wiki/Luxtorpeda): support via `Luxtorpeda` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
* [MangoHud](https://github.com/frostworx/steamtinkerlaunch/wiki/MangoHud)
* [Nyrna](https://github.com/frostworx/steamtinkerlaunch/wiki/Nyrna): start/stop Nyrna per game
* [ReplaySorcery](https://github.com/frostworx/steamtinkerlaunch/wiki/ReplaySorcery): start/stop ReplaySorcery per game
* [Roberta](https://github.com/frostworx/steamtinkerlaunch/wiki/Roberta): support via `ScummVM` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
* [vkBasalt](https://github.com/frostworx/steamtinkerlaunch/wiki/vkBasalt): basic vkBasalt configuration

### Gui
* [GUI Options](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#GUI-Options)
* [Gui Window Size](https://github.com/frostworx/steamtinkerlaunch/wiki/Gui-Window-Size)

### Misc
All configuration options which can't be put into a generic category usually can be found here.
* [Custom Yad](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Yad): options to easily define a custom yad binary via command line
* [Desktop Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launcher#desktop-files): automatic creation of *(stl-internal)* desktop files
* [Game Launcher](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launcher): built in game launcher mode
* [Game Pictures](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launcher#game-pictures): uses Game Pictures
* [GFWL/xlive](https://github.com/frostworx/steamtinkerlaunch/wiki/GFWL): automatic support for games using GFWL
* [Metadata Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support): Collect as much as possible gamedata to make further automations easier and faster
* [Multi Language](https://github.com/frostworx/steamtinkerlaunch/wiki/Multi-Language-Support): Multi-Language Support
* [native Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Native-Games): support native Linux games
* [NetMon](https://github.com/frostworx/steamtinkerlaunch/wiki/Network-Monitoring): basic network monitoring
* [Notifier](https://github.com/frostworx/steamtinkerlaunch/wiki/Notifier): start/stop notify message per game
* [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime): the Steam Linux Runtime can be disabled optionally
* [SteamGridDB Support](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamGridDB): Add custom grids from SteamGridDB manually or automatically for one or all installed games
* [Strace](https://github.com/frostworx/steamtinkerlaunch/wiki/Strace): for easily debugging a game
* [WMP10](https://github.com/frostworx/steamtinkerlaunch/wiki/WMP10): automatic support for WMP10 installation
* [X64dbg](https://github.com/frostworx/steamtinkerlaunch/wiki/X64dbg-Support): optionally start the selected game automatically with the *(auto-installed)* debugger x64dbg *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*
* [PlayTime](https://github.com/frostworx/steamtinkerlaunch/wiki/Playtime): optional logging of the netto PlayTime in seconds.
* [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess)*: optional open a requester when the game possibly crashed, to retry with different settings, optionally with using the [Helper-Url](https://github.com/frostworx/steamtinkerlaunch/wiki/Helper-Url)
* [Helper-Url](https://github.com/frostworx/steamtinkerlaunch/wiki/Helper-Url): choose from a list of helpful urls, to open automatically as Helper-Url when opening the [Game Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu), the editor from the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog) or when choosing retry in the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess)

### [PressureVessel](https://github.com/frostworx/steamtinkerlaunch/wiki/Pressure-Vessel)
Some Pressure Vessel options

### [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton)
* [Custom Proton Autoupdate](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Proton-Autoupdate): optionally Download/Install/Enable version bumps of Custom Proton version per game
* [Proton Selection](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Selection): switch between Proton-Versions, automatically download custom Proton builds...
* [(Re-)Create Proton compdata and WINEPREFIX](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup#Re-Create Compdata and Wineprefix): easily (re-)create a Proton `compdata` and `WINEPREFIX`
* [Steam First Time Setup packages](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup): install [Regular](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup#Regular-First-Time-Setup) or [Custom](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup#Custom-First-Time-Setup) First-Time-Setups on the fly

### [Shader Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management)
Download/Update/Install/Enable/Disable Shaders with support for [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) and [Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D)

* [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade): automatic installation and configuration
* [ReShade Presets](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade#reshade-presets): Select ReShade Presets
* [Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D): automatic shader installation

### Stl
Stl has multiple [configuration](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations) options.

* [Add Non Steam Game](https://github.com/frostworx/steamtinkerlaunch/wiki/Add-Non-Steam-Game): Add Non-Steam games either via command line or via Gui
* [Backup Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support): optionally automatic backup of 'steamuser' files of the 'steamuser' files per Proton game *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*
* [Custom Program](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program): launch custom programs before or instead of the game itself (also windows exes)
* [Editor Hotkey](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor): for editing the gameconfig
* [Editor URL](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor): automatically open a defined URL for the launched game with the editor
* [ENV Variables](https://github.com/frostworx/steamtinkerlaunch/wiki/ENV-Variables): can be easily set for every single game (e.g. `PROTON`* , `DXVK`* , `MANGOHUD`, `RADV_PERFTEST`, `WINE`...)
* [Custom User Start/Stop scripts](https://github.com/frostworx/steamtinkerlaunch/wiki/Start-Stop-Scripts): optional start custom scripts when game starts/ends
* [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu): easy configuration for almost all settings with the built-in modular Settings Menu
* [Steam Categories](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) simply enable different features by simply dragging the game into the corresponding Steam Category
* [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool): can be used as [Steam Launch Option](#Steam-Launch-Option) and as [Steam Compatibility Tool](#Steam-Compatibility-Tool)
* [Steam First Time Setup](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup): advanced support for 'Steam First Time Setup'
* [Game Screen Resolution](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Screen-Resolution): automatically change the Screen Resolution before game starts and switch back to the previous resolution when it ends


### [Tweaks](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks)
community mini configfiles (so-called [Tweakfiles](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks#Tweakfiles)) to automatically start problematic games OOTB - can also start custom [Tweak Commands](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks#Tweak-Commands).

* [Auto Tweaks](https://github.com/frostworx/steamtinkerlaunch/wiki/Auto-Tweaks): support for automatic import of game configs from several other platforms

### [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex)
* [Vortex Mod Manager](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex)** via `Vortex` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) see [Video of usage](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex#stl-vortex-gif)

### VR
[Side by Side VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR): automatically play regular games in side-by-side mode in VR! *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))*

### [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine-Support)
Download and use custom Wine archives instead of Proton

* [winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks): start winetricks before game launch *(gui or silent)*
* [winecfg](https://github.com/frostworx/steamtinkerlaunch/wiki/Winecfg): start winecfg before game launch

