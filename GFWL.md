# [GFWL/xlive](https://github.com/frostworx/steamtinkerlaunch/wiki/GFWL)

Automatic support for games using GFWL

Some games still depend on GFWL which is discountinued and doesn't work under wine.
With the variable `NOGFWL` set to 1 for a game **steamtinkerlaunch** takes care that
everything is configured automatically to start the game ootb.
*(only in [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*
If the dependant xlive.dll is missing it will be downloaded automatically *(from [Ultimate-ASI-Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases))*
into `$STLDLDIR/xlive/` and installed into the game directory.
There are several [tweak files](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks) for some games (f.e.: "Fable 3 (105400)", "Resident Evil 5 (21690)", "Kane and Lynch Dead Men (8080)", "FlatOut Ultimate Carnage (12360)"
which enable `NOGFWL`
