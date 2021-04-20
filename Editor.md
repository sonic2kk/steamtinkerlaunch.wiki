Config files can optionally be opened with the texteditor `STLEDITOR` if desired, either by accepting a requester *(for editing Tweakfiles)* or by opening
Configfiles within the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog) started directly or as submenu of the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu).

If xdg-open is configured as `STLEDITOR` or if the configured editor is not found, **stl** tries to autoconfigure an installed texteditor.
*(first trying to find it through 'xdg-mime query', then check binary availability in this order: geany, gedit, leafpad, kwrite)*

If a [Helper-Url](https://github.com/frostworx/steamtinkerlaunch/wiki/Helper-Url) is defined, this Url is opened automatically in the browser for the current SteamGame.
