# [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime)

Introduced with proton 5.13-1 the Steam Linux Runtime is autostarted and part of the game command line parameters.

When **stl** is used as [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option)
both the Steam Linux Runtime and the [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version show up in the Steam Game launch command and therefore can be read by **stl**.
In that case the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime) and the [Steam Reaper](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Reaper) can be disabled per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)

When starting **stl** as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) there are no Steam Linux Runtime parameters in the Steam Game launch command and therefore cannot be disabled
*(maybe comparable to the [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version, which doesn't show up as command line parameter as well and is used 'under the hood')*.
