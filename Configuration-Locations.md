
#### User Configuration

The main user configuration directory `STLCFGDIR` can be found under
`$HOME/.config/stl` (or `XDG_CONFIG_HOME/stl` if `XDG_CONFIG_HOME` is set).

When started for the first time **stl** will initially create a default configuration structure in its configdir `STLCFGDIR`

#### Systemwide Configuration
The system wide configuration directory `SYSTEMSTLCFGDIR` can be found under `/usr/share/$PROGCMD` *(/usr/share/stl/)*

All configs used here are read first, so user configs override them if required.
System-wide configs help to keep configuration easy and get things to work ootb.
f.e. there are preconfigured [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories),
custom per-game [registry](https://github.com/frostworx/steamtinkerlaunch/wiki/Registry) files, which are autodetected and applied *(when `REGEDIT` is 1)*,
*community contributed* [tweaks](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks) which make sure specific games work ootb using the provided configuration options,
*community contributed* [sbs tweaks](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks#sbs-tweaks) which make sure specific games work ootb in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR) mode using the provided configuration options

##### self maintaining configs
With the variable `DLGLOBAL` being set to 1 *(it is by default)* **stl**
uses system wide configurations from the directory `STLDLDIR/stl` and also git pulls this repo there (max once per day).
This **only** is used when the system wide configuration directory `SYSTEMSTLCFGDIR` does not exist at all!
As almost no distro provides a stl package, the idea is that the user only has to copy stl into `$PATH`
and still can make use of the bundled config files without having to install them manually.
No executable files will be used from here!

Auto-generated [auto tweaks](#Auto Tweaks) imported from other platform will be loaded before global configs, so global configs override them by default.

### Global Config
`STLDEFGLOBALCFG` *(`$STLCFGDIR/global.conf`)*

Contains universal configuration options used all games, f.e.
file paths, command line options for supported 3rd party programs, but also general "behavior" settings
*(f.e. [Logs](https://github.com/frostworx/steamtinkerlaunch#logs) mode or timeout for the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu) and [Editor](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor)WAITEDITOR)*
All available options can be configured in the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu) with [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu) being the central location.


### Gui Config
`STLGUICFG` *(`$STLCFGDIR/gui.conf`)*
All [window sizes](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#gui-window-size) will be stored in this config when `SAVESETSIZE` *(by default enabled)* and `USEGENGUICFG` *(by default disabled)* is enabled  - see [Gui Window Size](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#gui-window-size).
The initial resolution of all windows is calculated based on the screen-resolution.
If `USEGENGUICFG` is disabled, the [window sizes](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#gui-window-size) are stored per game into `$STLGUIDIR/${AID}.conf` using `STLGUICFG` as template

### Url Config
`STLURLCFG` *(`$STLCFGDIR/url.conf`)*
For a transparent and easy overview all URLs available in **stl** are stored in here.
The file can always be selected in the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog), but Url is also a usable Category available in the [Category Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#category-menu)

### Game Configurations

#### Game Config
`STLGAMECFG` *(`$STLCFGDIR/gamecfgs/$SteamAppId.conf`)*

When starting a game using **stl** the game specific config file `STLGAMECFG` is searched in `STLGAMEDIR`
and created if not available from the [Default config](#Default-Config) file *(which in turn is automatically created as well if not found)*.
All available options can be configured in the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu) with [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) being the central location.

#### Default Config
`STLDEFGAMECFG` *(`$STLCFGDIR/default_template.conf`)*

Contains the default configurations options used as template for every new [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config).
Most options are disabled by default. To deploy appropriate global options early this file should be adjusted early.
All available options can be configured in the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu) with [Default Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#default-menu) being the central location.

#### Favorites Config
`STLFAVMENUCFG` *(`$STLCFGDIR/favorites.conf`)*
Basically a plain list with all user selected configuration options variables which should be available in the
[Favorites Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-menu). The config can be configured with the [Favorites Selection](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-selection).


### Steam Categories
**stl** parses the Steam categories of the started game and examines if a associated **stl** configuration file exists
under the same name (case-sensitive, but written uppercase in Steam **!**)

If a configuration file is found it is initialized as additional config file.

This makes it easy to create "Configuration categories" by
- simply creating a Steam Category
- creating a categories configfile under the same name and defining settings in it
- adding a game to the category to use those settings automatically

Category Configuration Files are searched in the [User Configurations](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#user-configuration) `STLCATEGORYDIR` *(`STLCFGDIR`/categories)*
or in the [system-wide](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#systemwide-configuration) dir `GLOBALCATEGORYDIR` *(`SYSTEMSTLCFGDIR/categories)`*
where some category files are already preconfigured:

a game in the corresponding category
- **CheatEngine.conf** [Cheat Engine](https://github.com/frostworx/steamtinkerlaunch/wiki/Cheat-Engine) is automatically started with the game.
- **Conty.conf** [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty) container is used to start a 32bit game
- **DOSBox.conf** is started automatically with linux native dosbox provided by [Boxtron](https://github.com/frostworx/steamtinkerlaunch/wiki/Boxtron)
- **GameConqueror.conf** [GameConqueror](https://github.com/frostworx/steamtinkerlaunch/wiki/GameConqueror) is automatically started with the game.
- **Luxtorpeda.conf** is started automatically with linux native binary provided by [Luxtorpeda](https://github.com/frostworx/steamtinkerlaunch/wiki/Luxtorpeda)
- **ReShadeVR.conf** is started automatically in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR) mode using [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade)
- **SBS-VR.conf** is started automatically in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR) mode without Shader (for games with built-in Stereoscopic3D support)
- **ScummVM.conf** is started automatically with linux native scummvm provided by [Roberta](https://github.com/frostworx/steamtinkerlaunch/wiki/Roberta)
- **Vortex.conf** is started automatically with the [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex) Mod Manager
- **vkVR.conf** is started automatically in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR) mode using [vkBasalt](https://github.com/frostworx/steamtinkerlaunch/wiki/vkBasalt) and 

Multiple Category Configuration Files are possible, they are loaded one after another, with the last one overriding settings also found in the previous files.
All settings which are also configured in `$STLGAMECFG` are overridden (but not overwritten).

The function can be diabled per game with the option `CHECKCATEGORIES` 

The same function also checks if a script with the same name  *(".sh" suffix expected)* as the Steam category is in the global `GLOBALTWEAKCMDDIR` and in the user `TWEAKCMDDIR`.
When found it is executed before the game with the following 3 commandline parameters
 1) SteamAppID
 2) Game directory
 3) Game `WINEPREFIX`

*(of course the script should not block the actual game start, and it is up to the user what is actually executed in the script)*
