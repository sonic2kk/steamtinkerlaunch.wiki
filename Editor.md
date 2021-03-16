Config files can optionally be opened with the texteditor `STLEDITOR` if desired, either by accepting a requester *(for editing Tweakfiles)* or by opening
Configfiles within the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog) started directly or as submenu of the [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu).

If xdg-open is configured as `STLEDITOR` or if the configured editor is not found, **stl** tries to autoconfigure an installed texteditor.
*(first trying to find it through 'xdg-mime query', then check binary availability in this order: geany, gedit, leafpad, kwrite)*

Set `OPENEDITORURL` to 1 to additionally open the `EDITORURL` url for the game in your `BROWSER` when starting the editor from the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog).
*(by default the url `$OPENEDITORURL/$SteamAppID` is opened, if this doesn't work with the url you want to open just open an issue)*
If `EDITORURL` contains "AID" it will be replaced by the current SteamAppID.
