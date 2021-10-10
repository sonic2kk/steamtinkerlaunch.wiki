# [Winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks)

*(Project Page: [Winetricks](https://wiki.winehq.org/Winetricks))*

*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*
GUI:
Set `RUN_WINETRICKS` to 1 to start winetricks gui before game launch

Silent winetricks installation:
- `WINETRICKSPAKS`: install all packages in WINETRICKSPAKS silently with winetricks

Set `DLWINETRICKS` to 1 download/and automatically update winetricks instead of using/depending on the system wide installation

For dotnet installation problems see [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet)

## Category and Proton selection
A nice winetricks configuration gui where packages and proton version can be selected can also be directly opened from the main settings menu:

![winetricks configuration gui](https://github.com/frostworx/repo-assets/blob/master/pics/winetricks-gui1.jpg)

Following options ar eavailable:
By default the [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton)/[Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine) used for installing packages into the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) is the same which the game currently uses.
The gui offers the option to override the "winetricks" version via dropdown menu.
If the optional "Save winetricks proton" box is checked, the selected override will be used automatically by default _(in this gui)_ to `INSTALL` additional packages later
_(so the user doesn't have to remember which version was used before and doesn't have to set it again)_

Choose from the "Winetricks category" dropdown menu which _(winetricks internal category)_ packages should be opened in the [Package selection](#Package-selection) by clicking the `SELECT` button
All packages selected for Installation will be listed under "Currently selected packages".

The menu can be exited by using the `DONE` button. If any selected packages were not isntalled yet, they will be installed before the next game launch.
Using the `INSTALL` button it is possible to install all selected packages at once, so they won't be installed before the next game launch but just right now.

## Package selection
The package selection gui looks more or less like the original winetricks counterpart.

![winetricks configuration gui](https://github.com/frostworx/repo-assets/blob/master/pics/winetricks-gui2.jpg)

