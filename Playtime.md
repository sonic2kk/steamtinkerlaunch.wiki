With the global config `LOGPLAYTIME` being enabled *(default)* the actual Playtime of every game run is logged in seconds per game.

##### Crash-Guess
If the per-game config `CRASHGUESS` is bigger than `0` and the Playtime after the game has exited is below `CRASHGUESS`,
a Crash-Guess requester opens, where one has the option to directly retry starting game with different settings *(the Settings menu will (re)open)*
before the launch process exits back to steam.
The Gui also offers to permanently skip that requester for the running game *(which simply sets `CRASHGUESS` to `0`)*
or simply to exit for now.

![crash-guess](https://github.com/frostworx/repo-assets/blob/master/pics/crash-guess.jpg)
