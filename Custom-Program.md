# [Custom Program](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program)

Launch custom programs before, after or instead of the game itself. You can run Windows or Linux executables (including AppImages), even when running as a Steam launch option you can still launch native Linux executables which can allow you to use native game launchers for games on Steam that might only have a Windows build.

*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

When enabled you can start custom programs easily with the following per-game config options:

- `USECUSTOMCMD`: set to 1 to start the custom command `CUSTOMCMD`
- `CUSTOMCMD`: start this custom command
- `CUSTOMCMD_ARGS`: start `CUSTOMCMD` command with those args
- `ONLY_CUSTOMCMD`: set to 1 to only start `CUSTOMCMD` and not the game command itself
- `FORK_CUSTOMCMD`: set to 1 to fork the custom `CUSTOMCMD` into the background and continue with starting `%command%`
- `INJECT_CUSTOMCMD`: set to 1 start the custom `CUSTOMCMD` after the game exe has started *(optionally starting another `INJECTWAIT` seconds)*

`INJECT_CUSTOMCMD` overrides both `ONLY_CUSTOMCMD` and `FORK_CUSTOMCMD`.
For injecting dlls into a game exe the [IGCSInjector](https://github.com/frostworx/steamtinkerlaunch/wiki/IGCSInjector) function can be used instead of `INJECT_CUSTOMCMD`

In the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) above options look like this:
![Install Vortex Gui](https://github.com/frostworx/repo-assets/blob/master/pics/custom-program.jpg)

If only `USECUSTOMCMD` is enabled, but `CUSTOMCMD` is empty, a requester will open where a executable file can be selected.
*(the selected file is automatically written into the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

_(of course this function does not guarantee that the selected program works correctly - it is up to the user to install dependencies and possibly debug this)_

If string `CUSTOMCMD` can't be found as file in either `PATH`, in game dir or as absolute filepath the requester will open as well.

The Steam user Arttu wrote a [nice guide on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2800355160) "how to install & play TruckersMP on linux using Steam Tinker Launch and Proton!"

See also [One Time Run](https://github.com/frostworx/steamtinkerlaunch/wiki/One-Time-Run) for quickly starting a custom exe inside the games [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) once
or [Custom User Start/Stop scripts](https://github.com/frostworx/steamtinkerlaunch/wiki/Start-Stop-Scripts) to start custom scripts when game starts/ends
