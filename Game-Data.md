# [Game Data](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Data)

Both [Game Pictures](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Pictures) and [Game-Desktop-Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files)
*(for the [Game Launcher](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launcher))* are auto-generated/downloaded
per game start by default, but also can be batch created via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line):

- `stl update gamedata` *(updates missing desktopfiles and pictures of installed games and exits - depending on the missing files this might need some time)*
- `stl update gamedata $APPID` *(updates missing desktopfiles and picture for game `$APPID`)*
- `stl update allgamedata` *(updates missing desktopfiles and pictures of **all** games in 'sharedconfig.vdf' and exit - depending on the missing files this might need some time)*

