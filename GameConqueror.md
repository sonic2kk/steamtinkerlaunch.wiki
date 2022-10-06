# [GameConqueror](https://github.com/frostworx/steamtinkerlaunch/wiki/GameConqueror)

*(Project Page: [GameConqueror](https://github.com/scanmem/scanmem))*

<hr>

# NOTE: GameConqueror is subject to removal in future releases of SteamTinkerLaunch. See [#618](https://github.com/frostworx/steamtinkerlaunch/issues/618)

<hr>


*(in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

Set `RUN_GAMCON` to 1 to automatically start GameConqueror when the game starts.
The game exe will be loaded into GC automatically,
but also can be overridden with `GAMCONWAITEXE` *(f.e. for games starting a launcher)*.
When the game exits GameConqueror will be closed automatically as well.

As the gameconqueror startscript uses pkexec and asks for more permissions, the default
executable is set to `GAMCON=/usr/share/gameconqueror/GameConqueror.py` in the global config.
Enabling GameConqueror is also possible by simply adding the game to the "Cheat" [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections).

Some games *(afaik mostly multiplayer)* are not cheat-safe and could lead to a ban, so **be careful with cheating**!
