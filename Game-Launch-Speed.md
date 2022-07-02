# [Game-Launch-Speed](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Launch-Speed)

**steamtinkerlaunch** has pretty much to check, but when everything is configured, several option-checks can be disabled *(per game)*
to speed up the actual game start process.
Here are some examples which improve the start notably *(all settings can be configured in the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu))*
- set `WAITEDITOR` to `0` [Wait requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Wait-Requester)
- set `CHECKCOLLECTIONS` to `0` if the Game has no [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections) Tweak anyway
- set `SAVESETSIZE` to `0` when all windows have their optimal [Gui Window Size](https://github.com/frostworx/steamtinkerlaunch/wiki/Gui-Window-Size)
- *(IMHO)* games start much faster when **steamtinkerlaunch** is configured as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) instead of [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option).
  The reason is simply that the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime) isn't loaded when using a [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).
