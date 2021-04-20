When a Helper-Url *(`HELPURL`)* is selected *(per game, so in the [Game Settings](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu))*
this Url will be automatically opened in various situations, which are _(currently)_:
- a file is opened with a text editor from the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog)
- the [Game Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) is opened
- retry was selected in the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess)

The sourcelist for the available urls for the dropdown menu comes from the `[helpurls.txt](https://github.com/frostworx/steamtinkerlaunch/blob/master/misc/helpurls.txt)` file in `$GLOBALMISCDIR` _(usually `/usr/share/stl/misc`)_,
but it can be overridden with an own `helpurls.txt` in `$STLCFGDIR` _(~/.config/stl/)_.
If opening the Url opens a new browser session, stl tries to detect this using a `KillBrowser file` *(`$STLSHM/KillBrowser-$AID.txt`)*
and kills the browser when 'exit' is selected and a `KillBrowser file` is found to close the game session properly.
The `KillBrowser file` is removed on exit.

The default is Helper-Url `none`, so the url should be set early in the Default Config if it should open for all games.

In the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess) the `HELPURL` can also be temporarily overridden with a dropdown menu:

![crash-guess](https://github.com/frostworx/repo-assets/blob/master/pics/crash-guess.jpg)

As it may be possible that opening the Helper-Url is called multiple times from different places, but it is not possible to check if the user closed it in between,
opening is at least rejected if a `KillBrowser` *(`$STLSHM/KillBrowser-$AID.txt`)* already exists.
