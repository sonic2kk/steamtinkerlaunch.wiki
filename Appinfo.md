# [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo)

The Steam binary appinfo.vdf (~/.steam/steam/appcache/appinfo.vdf) contains lots of valuable information about games.
**stl** is able to extract all raw data for a game *(on demand or also via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))*,
stores it into `~/.config/stl/games/appinfo/$SteamAppId` *(see [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID))*
and extracts required data from it.

Currently the file is used in
- the [Game Icons](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons) function, used for creating [Game-Desktop-Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files)
- the getGameName function *(optionally)*

