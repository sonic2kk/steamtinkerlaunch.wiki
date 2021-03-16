*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config))*

When enabled you can start custom programs easily with the following per-game config options:

- `CUSTOMCMDMODE`: set to 1 or 2 *(see below)* to start the custom command `CUSTOMCMD`
- `CUSTOMCMD`: start this custom command
- `CUSTOMCMD_ARGS`: start `CUSTOMCMD` command with those args
- `ONLY_CUSTOMCMD`: set to 1 to only start `CUSTOMCMD` and not the game command itself
- `FORK_CUSTOMCMD`: set to 1 to fork the custom `CUSTOMCMD` into the background and continue with starting `%command%`

If only `CUSTOMCMDMODE` is enabled, but `CUSTOMCMD` is empty, a requester will open where a executable file can be selected.
When `CUSTOMCMDMODE` is `"always"` this selected file is automatically written into the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config).
When `CUSTOMCMDMODE` is `"once"` this selected file is only started this time without saving the exe into the config.
This is especially useful for installers *(see provided [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories) 'Installer')*

If string `CUSTOMCMD` can't be found as file in either `PATH`, in game dir or as absolute filepath the requester will open as well.
