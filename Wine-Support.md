# [Wine-Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine-Support)

With enabling `USEWINE`
* either in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)
* or directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
* or by adding the game to the `Wine` [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections)

a Windows game is started with pure Wine instead of a Proton version.
Both the currently used Wine Version and the Wine version which should be used as default can be comfortably chosen with drop down menus in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu),
where the dropdown menus list all wine directories found in the "Wine extract directory" `WINEEXTDIR`.

When no Wine version for the current game was set or could be determined with above settings, a requester opens automatically where
either an available Wine Version can be picked or the [Download Custom Wine Requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Download-Custom-Wine) can be opened.

The list of available custom proton builds is auto-generated, by parsing all `CW_*` *(Custom Wine)* URLs from the [Url Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Url-Config)

The selected Wine version will not only be used for the game itself, but also for all other wine-related programs like
[winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks),
[winecfg](https://github.com/frostworx/steamtinkerlaunch/wiki/Winecfg),
[custom Programs](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program)
and so on.
 


