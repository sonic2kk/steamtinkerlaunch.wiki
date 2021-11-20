# [Game-Desktop-Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files)

**steamtinkerlaunch** creates/uses two different desktop files:

## Game Launcher Desktop Files:

The [Game Launcher](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launcher) *(yad)* takes a directory containing desktopfiles as argument and lists all of them.
Those Desktop-Files are [auto-generated Game Data](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Data) using the *(big)* [Game Pictures](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Pictures) in the `STLCFGDIR` and therefore are of no use for generic usage.

## real Desktop Files:

When the tool [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo) is available, **steamtinkerlaunch** searches the game icon hashname *(in [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo))*,
extracts/converts the corresponding [game icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons) and creates an internally *(functional, but unused)* desktop file
in `STLIDFD` *(`~/.config/steamtinkerlaunch/games/desktopfiles/` as [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID).desktop)*
- when starting a game
- via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line)

The desktop file can be creates as
* internal, functional, but unused (see above) desktop file *(0)*
* Desktop file *(1)*
* Application Menu Item *(2)*
* 1+2 at once *(3)*

by
- setting `CREATEDESKTOPICON` in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) to the corresponding value
- appending the corresponding value to the createdesktopicon|cdi [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) option
  Example:
  `steamtinkerlaunch cdi 780280 3`
  creates an internal desktop file, if not available and then creates a Desktop file and an Application Menu for "Summer Funland" (780280).
  If the [Metadata Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support) for a game exists and has a valid `GAMENAME`
  the correct game title can be used instead of the [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) as well.
  
  Alternatively `all` can be used instead of the [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID),
  which will create the corresponding [game icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons) and desktopfile for every [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) found`
  with the mode provided as 2nd arg *(not recommended as it is slow!)*
