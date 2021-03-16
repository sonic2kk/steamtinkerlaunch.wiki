A selected game can automatically be started within the debugger [x64dbg](https://github.com/x64dbg/x64dbg)
either by enabling "x64dbg Debug mode" in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config) or by simply putting the game into the "x64dbg" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories).

If the debugger is not found *(in the [downloads](https://github.com/frostworx/steamtinkerlaunch#downloads) directory)*, the latest snapshot will be automatically downloaded and extracted first.
Depending on the game exe architecture the corresponding debugger version *(x32 or x64)* will be used to open the game exe.
A required [registry](https://github.com/frostworx/steamtinkerlaunch/wiki/Registry) entry will be applied automatically before the actual start of the debugger.

Be aware that the debugger can have problems with [custom Proton builds](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Selection#custom-proton-list)
*(at least it hung when testing with Proton-GE)*!
