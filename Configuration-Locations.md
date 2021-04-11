
#### User Configuration

The main user configuration directory `STLCFGDIR` can be found under
`$HOME/.config/stl` (or `XDG_CONFIG_HOME/stl` if `XDG_CONFIG_HOME` is set).

When started for the first time **stl** will initially create a default configuration structure in its configdir `STLCFGDIR`

#### Systemwide Configuration
The system wide configuration directory `SYSTEMSTLCFGDIR` can be found under `/usr/share/$PROGCMD` *(/usr/share/stl/)*

All configs used here are read first, so user configs override them if required.
System-wide configs help to keep configuration easy and get things to work ootb.
f.e. there are preconfigured [Steam Categories](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories),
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

#### Steam Categories
[Steam Categories](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
