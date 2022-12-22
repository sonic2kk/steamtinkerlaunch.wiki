# [F1-Hotkey](https://github.com/frostworx/steamtinkerlaunch/wiki/F1-Hotkey)

Starting with version 10.0 yad has the option to trigger a command using the **F1** hotkey.
Currently **steamtinkerlaunch** uses it for
- a few windows to open a requester where the number of columns for that window can be configured and stored *(see [Gui-Columns](https://github.com/frostworx/steamtinkerlaunch/wiki/Gui-Columns)!)*
- to open the corresponding [Wiki](https://github.com/frostworx/steamtinkerlaunch/wiki/Wiki) page of the current window

In cases where WebKit is not available (e.g. the Yad AppImage on Steam Deck), SteamTinkerLaunch will use `xdg-open` to open the wiki URL in your default browser. Though `xdg-open` is not available, nothing will happen.