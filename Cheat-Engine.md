[CheatEngine](https://github.com/cheat-engine/cheat-engine)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config))*
Set `RUN_CHEATENGINE` to 1 to automatically start CheatEngine when the game starts.
When the game exits CheatEngine will be closed automatically as well.

When the CheatEngine installation can't be found, it will be installed automatically,
using innoextract if available or with wine as fallback.
For the latter an own temporary `WINEPREFIX` is created and removed after succesful extraction of the CheatEngine directory.
In both cases the productive directory is inside the `STLCEDIR` and is used from there without any active installation into the corresponding game `WINEPREFIX`.

If the CheatEngine Installer Setup can't be found, it will be downloaded automatically.
The CheatEngine Version `CHEATENGINEVERSION` can be found in the [global.conf](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#global-config).

Enabling CheatEngine is also possible by simply adding the game to the "CheatEngine" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories).

Some games *(afaik mostly multiplayer)* are not cheat-safe and could lead to a ban, so **be careful with cheating**!
