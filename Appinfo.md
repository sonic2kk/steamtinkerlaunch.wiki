# [Appinfo](https://github.com/frostworx/steamtinkerlaunch/wiki/Appinfo)

The Steam binary appinfo.vdf (~/.steam/steam/appcache/appinfo.vdf) contains lots of valuable information about games.
Parsing the file without specific tools but just with bash is not very funny,
so the very handy tool [https://github.com/pdfrod/appinfo-vdf](https://github.com/pdfrod/appinfo-vdf) *(also created an [AUR package](https://aur.archlinux.org/packages/appinfo-vdf-git))*
is recommended for all functions making use of appinfo *(bash functions are weak and incomplete, feel free to improve/fix them)*

Currently the file is used in
- the [Game Icons](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons) function, used for creating [Game-Desktop-Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files)


