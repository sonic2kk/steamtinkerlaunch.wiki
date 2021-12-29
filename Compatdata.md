# [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)

A compatdata directory is a directory, which is used by [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton)
to store the the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) and some other proton related files for a game.
It can be found in the "compatdata" directory in the steam library besides the "common/game-directory".

Proton uses the variable `STEAM_COMPAT_DATA_PATH` for this directory.

Possible breakage of a compatdata directory can be circumvented by using a [Compatdata Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect) option
With a 2nd [Compatdata Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect) option it s also possible to use one compatdata for multiple games.

**steamtinkerlaunch** also offers an easy option to [Recreate Proton compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup#re-create-compatdata-and-wineprefix)
or simply [delete it](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Delete)
