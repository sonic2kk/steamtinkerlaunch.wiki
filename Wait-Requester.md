# [Wait Requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Wait-Requester)

The initial Wait Requester acts as gate to all **steamtinkerlaunch** configuration options.

If selected within a [timeout](#timeout) the [Start Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Start-Menu) *(by default the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu))* will open,
else the game starts seamlessly with all configurations set.
It also
- shows when and how long the game was last played
- shows if and how many game-related config files were found
- shows if editable *(possible)* game config files are found
- and displays the overall [ProtonDB Rating]((https://github.com/frostworx/steamtinkerlaunch/wiki/ProtonDB-Rating)

![Wait Requester](https://github.com/frostworx/repo-assets/blob/master/pics/Wait-Requester.jpg)

# [timeout](https://github.com/frostworx/steamtinkerlaunch/wiki/Wait-Requester#timeout)

The [Wait requester](#Wait-requester) will wait `WAITEDITOR` seconds for User input *(either Space or press `OK`)*

When `WAITEDITOR` is set to 0 *(in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))* **steamtinkerlaunch** will directly start the game with the current configuration.
If `MAXASK` in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global Menu))* is defined, the requester can be cancelled maximal `MAXASK` times
before `WAITEDITOR` is automatically set to 0 for the selected game.
Letting the requester timeout does not count as cancelled.
The "Cancelled counter" is stored directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config) as `ASKCNT`
and is resetted to 0 when `MAXASK` was reached and `WAITEDITOR` was set to 0.
