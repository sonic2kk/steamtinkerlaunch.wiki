# [Help-Url](https://github.com/frostworx/steamtinkerlaunch/wiki/Help-Url)

Open automatically a Help-Url when opening 
the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)
the editor from the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu)
or when choosing retry in the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess)
or via `Help-Url` [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button)


When a Help-Url *(`HELPURL`)* is selected *(per game, so in the [Game Settings](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))*
this Url will be automatically opened in various situations, which are _(currently)_:
- a file is opened with a text editor from the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu)
- retry was selected in the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess)

The sourcelist for the available urls for the dropdown menu comes from the `[helpurls.txt](https://github.com/frostworx/steamtinkerlaunch/blob/master/misc/helpurls.txt)` file in `$GLOBALMISCDIR` *(usually `/usr/share/steamtinkerlaunch/misc`)*_,
but it can be overridden with an own `helpurls.txt` in `$STLCFGDIR` *(~/.config/steamtinkerlaunch/)*.
Additionally both the metacritic page and the game manual are available if they were found in the [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo)
and stored in the general  [Metadata](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support).

If opening the Url opens a new browser session, steamtinkerlaunch tries to detect this using a `KillBrowser file` *(`$STLSHM/KillBrowser-$AID.txt`)*
and kills the browser when 'exit' is selected and a `KillBrowser file` is found to close the game session properly.
The `KillBrowser file` is removed on exit.

The default Help-Url is `none`.

In the [CrashGuess](https://github.com/frostworx/steamtinkerlaunch/wiki/Crash-Guess) the `HELPURL` can also be temporarily overridden with a dropdown menu:

![crash-guess](https://github.com/frostworx/repo-assets/blob/master/pics/crash-guess.jpg)

As it may be possible that opening the Help-Url is called multiple times from different places, but it is not possible to check if the user closed it in between,
opening is at least rejected if a `KillBrowser` *(`$STLSHM/KillBrowser-$AID.txt`)* already exists.

It is also possible to simply choose and open one of the available help urls using the `Help-Url` [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) from the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu)

![Help-Url](https://github.com/frostworx/repo-assets/blob/master/pics/Help-Url.jpg)

