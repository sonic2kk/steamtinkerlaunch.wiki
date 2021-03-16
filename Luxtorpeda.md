[Luxtorpeda-dev](https://github.com/luxtorpeda-dev/luxtorpeda) or *(untested)* the [main branch](https://github.com/dreamer/luxtorpeda)

The global configs `LUXTORPEDACMD` and `LUXTORPEDAARGS` in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#global-config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu))*  need to be set correctly initially.
It should not be necessary to change the default `LUXTORPEDAARGS`.

Defaults are:
**
LUXTORPEDACMD=$HOME/.local/share/Steam/compatibilitytools.d/luxtorpeda/luxtorpeda
LUXTORPEDAARGS=wait-before-run
**
which is at least valid if you installed roberta manually.

To start a game with luxtorpeda either set `USELUXTORPEDA` in the [Game Config](#Menu-Config) *(f.e. via [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu))* or put the game into the [steam category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories) **"Luxtorpeda"**
Alternatively duplicate the file to a different name which you want to use as category name, ideally into [`STLCATEGORYDIR`.](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories).
The luxtorpeda-dev dev was so kind to add a manual-download option in v20, so if native game files are missing they are downloaded before the actual game launch now.
Therefore it is recommended to use the lastest luxtorpeda-dev version.
