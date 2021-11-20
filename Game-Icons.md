# [Game Icons](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons)

**steamtinkerlaunch** tries to get the game icon hash from the [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo)
*(f.e. on game start or when creating a [Game-Desktop-File](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files))*
And stores the found file *(Steam stores them in `~/.steam/steam/steam/games/`)* under `~/.config/steamtinkerlaunch/games/icons/`
either in the `ico` or `zip` subdirectory.
Depending on the source, the biggest icon in the *(multipart)* `ico` is identified and converted to a png *(into the `png` subdirectory)* using the imagemagick tools `identify` and `convert`
or directly extraced from the `zip`.
The destination filename is [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID).png

Those generated png files are used with absolute path in the [Game-Desktop-File](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files)

Notes:
- not every game seems to have the corresponding file available.
- some "zip" files are in fact "icos" - filtering/redirecting those is not implemented
