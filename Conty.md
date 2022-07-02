# [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty)

Automatically start 32bit Games using the container Conty
*(Project Page: [Conty](https://github.com/Kron4ek/Conty))*

It is possible to start x86 games using the container Conty.
This can be enabled by either enabling `AUTOCONTY` *(in this case Conty will always be used automatically when a 32bit game exe was found)*
or by enabling `USECONTY` *(in which case Conty will be used, no matter which architecture the game exe has - for example useful for games using start scripts)*
Both options can be found in the corresponding [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)

Alternatively `AUTOCONTY` can also be enabled, by simply dropping a game into the [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections) `Conty`

If Conty is enabled either way, the `conty.sh` executable will be searched in this order:
- `CUSTCONTY` - A variable pointing to an absolute path to a `conty.sh` executable *(can be set in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu) or in the 'requester' described below)*
- `$CONTYDLDIR/$CONTY` (usually resolves to `~/.config/steamtinkerlaunch/downloads/conty/conty.sh`) *(this is the place where steamtinkerlaunch autodownloads the executable - see 'requester' below)*
- in `$PATH` *(`conty.sh` in `$PATH` will be used)*

requester:

![ask-conty](https://github.com/frostworx/repo-assets/blob/master/pics/ask-conty.jpg)

If all above attempts fail, a requester will open where one can choose between:
- DOWNLOAD CONTY *(automatically downloads `conty.sh` to `$CONTYDLDIR/$CONTY` - see below)*
- SELECT LOCAL CONTY *(opens a requester for `conty.sh` - the selected executable is saved as `CUSTCONTY` into the global config)*
- SKIP CONTY *(Conty will be skipped this time)*

download:

When selecting download the latest version of Conty is automatically downloaded from the projectpage.
If the sha256 checksum of the downloaded file doesn't match, the download will be removed.
If `UPDATECONTY` is enabled *(in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu), it is enabled by default)*
a function will automatically check for an available update and fetch it if available.
The previous `conty.sh` file won't be backed up, as they are too big to automate this.
A `version.txt` besides `$CONTYDLDIR/$CONTY` will be written/updated when a download was successful.
