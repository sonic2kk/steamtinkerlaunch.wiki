# [Compatdata Delete](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Delete)

**WARNING, Please be careful as this includes save data for the game, and deleting the compatdata folder will cause Steam to sync an empty game save to Steam cloud; however, by default, steamtinkerlaunch will create a backup in ```PATHTOSTEAMTINKERLAUNCHCONFIG/Backup/```** See [Backup-Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support) for more info
Sometimes Steam/[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) requires that a [compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
dir of a game needs to be manually removed after a proton update.

The **steamtinkerlaunch** function [Recreate Proton compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix)
Technically does this as well but is too bloated for a simple deletion.

To make things easier, the option `Delete pfx` _(`DELPFX`)_ can be used *(via [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))*

to automatically remove everything in the [compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) of the game
_(so usually the whole [pfx](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) and its corresponding proton config files)_
directly before the game is started. **Steam will create a fresh one automatically then.**

It is always a good idea to have [Backup Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support) enabled, but when `DELPFX` is enabled, **steamtinkerlaunch** also creates a backup of the current [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) directory, if no backup was found.

This function is also available as [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections)
