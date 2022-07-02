# [Roberta](https://github.com/frostworx/steamtinkerlaunch/wiki/Roberta)

*(Project Page: [Roberta](https://github.com/dreamer/roberta))*

**Steam Play compatibility tool to run adventure games using native Linux ScummVM**

The global configs `ROBERTACMD` and `ROBERTAARGS` in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu))* need to be set correcty initially.
It should not be necessary to change the default `ROBERTAARGS`.
Defaults are:
**
ROBERTACMD=$HOME/.local/share/Steam/compatibilitytools.d/roberta/run-vm
ROBERTAARGS=--wait-before-run
**
which is at least valid if you installed roberta manually.

To start a game with roberta either set `USEROBERTA` in the [Game Config](#Menu-Config) *(f.e. via [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))* or put the game into the [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections) "ScummVM"
Alternatively duplicate the file to a different name which you want to use as collection name, ideally into `STLCOLLECTIONDIR` *(see [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections))*.
