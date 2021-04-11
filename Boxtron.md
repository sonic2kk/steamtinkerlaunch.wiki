[Boxtron](https://github.com/dreamer/boxtron):

The global configs `BOXTRONCMD` and `BOXTRONARGS` in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#global-config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu))*  need to be set correcty initially.
It should not be necessary to change the default `ROBERTAARGS`.
Defaults are:
**
BOXTRONCMD=/usr/share/boxtron/run-dosbox
BOXTRONARGS=--wait-before-run
**
which is at least valid if you are on Arch Linux and installed boxtron from AUR.

To start a game with boxtron either set `USEBOXTRON` in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config) *(f.e. via [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu))* or put the game into the [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) "DOSBox"
Alternatively duplicate the file to a different name which you want to use as category name, ideally into `STLCATEGORYDIR` *(see [Steam Categories](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)*.
