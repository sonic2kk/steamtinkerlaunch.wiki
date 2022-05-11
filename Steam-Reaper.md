# [Steam Reaper](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Reaper)

Steam recently *(no idea when, [first noticed it in 21.07](https://github.com/frostworx/steamtinkerlaunch/issues/269))* changed their game launch system and also introduced a reaper command.

Same as with the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime), the reaper is only in the [Steam Launch](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option) command,
so it is "disabled/invisible" when using a [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) *(f.e. steamtinkerlaunch itself)*.

When **steamtinkerlaunch** is used as [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option)
the [Steam Reaper](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Reaper) and the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime) can be disabled per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)

When **steamtinkerlaunch** is used as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool), it is possible to forcefully start the game using the reaper,
by using the per-game option `FORCEREAP` option.
This is possible by reusing by reusing the last used reaper command `LASTREAP`, which is always automatically updated in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config)
