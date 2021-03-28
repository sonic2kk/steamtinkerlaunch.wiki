[Conty](https://github.com/Kron4ek/Conty)

It is possible to start x86 games using the container Conty.
This can be enabled by either enabling `AUTOCONTY` *(in this case Conty will always be used automatically when a 32bit game exe was found)*
or by enabling `USECONTY` *(in which case Conty will be used, no matter which architecture the game exe has - for example useful for games using start scripts)*
Both options can be found in the corresponding [game-menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu)

Alternatively `AUTOCONTY` can also be enabled, by simply dropping a game into the [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories) `Conty`

If Conty is enabled either way, the `conty.sh` executable will be searched in this order:
- `CUSTCONTY` - A variable pointing to an absolute path to a `conty.sh` executable *(can be set in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu) or in the 'requester' described below)*
- `$CONTYDLDIR/$CONTY` (usually resolves to `~/.config/stl/downloads/conty/conty.sh`) *(this is the place where stl autodownloads the executable - see 'requester' below)*
- in `$PATH` *(`conty.sh` in `$PATH` will be used)*

requester:

![ask-conty](https://github.com/frostworx/repo-assets/blob/master/pics/ask-conty.jpg)

If all above attempts fail, a requester will open where one can choose between:
- DOWNLOAD CONTY *(automatically downloads `conty.sh` to `$CONTYDLDIR/$CONTY`)*
- SELECT LOCAL CONTY *(opens a requester for `conty.sh` - the selected executable is saved as `CUSTCONTY` into the global config)*
- SKIP CONTY *(Conty will be skipped this time)*
