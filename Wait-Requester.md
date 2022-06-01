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

The Wait Requester can also be altered via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) using the waitrequester|wr command line option with an additional argument:

`waitrequester|wr <option>`
where `<option>`
can be one of:
- `e` : <e>nable the waitrequester for the launched game.
        _(only useful for games where it has been permanently via `WAITEDITOR` set to 0 (see above))_
- `s` : <s>kip the Wait Requester temporarily _(*1)_ for all upcoming games
- `u` : <u>nskip the temporary(*1) waitrequester skip
        _(only useful if it temporary sip was activated before)_


*1: The Wait Requester is automatically skipped if the file `/dev/shm/steamtinkerlaunch/SWR.txt` does exist.
This file is created via `steamtinkerlaunch wr s`
and removed via `steamtinkerlaunch wr u`
