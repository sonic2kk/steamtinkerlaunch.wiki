# [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID)

The `SteamAppId` is the unique ID Steam uses to represent a specific game.
[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) uses the variable `$SteamAppId` for it.
**stl** used `$AID` instead.

When **stl** was started from steam *(by starting a game via **stl**)* `$SteamAppId` is always set.

When **stl** was started from [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) though,
it tries to
- get it from the last played game
- from [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) arguments
