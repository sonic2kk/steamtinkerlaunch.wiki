Some games still depend on GFWL which is discountinued and doesn't work under wine.
With the variable `NOGFWL` set to 1 for a game **stl** takes care that
everything is configured automatically to start the game ootb.
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config))*
If the dependant xlive.dll is missing it will be downloaded automatically
( [from Ultimate-ASI-Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) )
into `$STLDLDIR/xlive/` and installed into the game directory.
**stl** ships already several tweak files, which enable `NOGFWL` for some games (f.e.: "Fable 3 (105400)", "Resident Evil 5 (21690)", "Kane and Lynch Dead Men (8080)", "FlatOut Ultimate Carnage (12360)"
