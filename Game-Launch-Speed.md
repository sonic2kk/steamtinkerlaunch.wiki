**stl** has pretty much to check, but when everything is configured, several option-checks can be disabled *(per game)*
to speed up the actual game start process.
Here are some examples which improve the start notably *(all settings can be configured in the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu))*
- set `WAITEDITOR` to `0` [Wait requester](https://github.com/frostworx/steamtinkerlaunch#wait-requester)
- set `CHECKCATEGORIES` to `0` if the Game has no [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories) Tweak anyway
- set `SAVESETSIZE` to `0` when all windows have their optimal [size](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#gui-window-size)
- *(IMHO)* games start much faster when **stl** is configured as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) instead of [Launch Option](https://github.com/frostworx/steamtinkerlaunch#steam-launch-option).
  The reason is simply that the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime) isn't loaded when using a [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).
