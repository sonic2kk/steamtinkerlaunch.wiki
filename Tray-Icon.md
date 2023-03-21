# [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon)
## Overview
SteamTinkerLaunch offers a Tray Icon, which automatically starts when SteamTinkerLaunch does and is available until SteamTinkerLaunch or the game exits.
It is enabled by default on the Linux Desktop, but can be disabled with Tray Icon checkbox in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu), or the `USETRAYICON` value in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config).

Right-clicking the icon in the system tray will open the menu, and middle-clicking will remove the tray icon for that session.

## Tray Icon Options
- **Kill Proton Game** - Kills the currently running Proton game by killing its `wineserver` process via [Proton Kill-Switch](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-KillSwitch)
- **Pause/Unpause active window** - Waits 5 seconds and un-/pauses the process of the window which is currently active
- **Shader Menu** - Opens the [Shader Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management) menu for the currently running Game (shaders can be added/removed on the fly here too)
- **Open running game in VR** - Opens the running game in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR), if available and if the current window name is correctly detected by SteamTinkerLaunch (see below)
- **Pick Window Name** - The name of the picked window will be stored as `GAMEWINDOW` in the [Metadata](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support) file
- **Steam Reset Collections** - Shortcut for the steam command `steam://resetcollections` - mostly for if you run into issues with [adding a Non-Steam Game](https://github.com/frostworx/steamtinkerlaunch/wiki/Add-Non-Steam-Game)
- **Update Window Template** - Template config for the currently open window will be updates with the current size, as soon as the window closes - see [Gui Window Size](https://github.com/frostworx/steamtinkerlaunch/wiki/Gui-Window-Size)
- **Launch custom script** - Start the custom user script at `/dev/shm/steamtinkerlaunch/customscript` - optionally used by [Flat2VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Flat2VR)
- **Game Files** - Opens the [Game Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Files) easily via menu
- **Open an Issue** - Opens the [issue tracker](https://github.com/sonic2kk/steamtinkerlaunch/issues/new/choose) on GitHub in the user's default web browser (requires `xdg-utils`)

## Known Issues
### Wayland
The Tray Icon may not function correctly on Wayland, particularly on the Plasma Wayland session with multi-screen configurations. The Yad tray icon does not work natively on Wayland and relies on Xwayland (by way of setting the `GDK_BACKEND=x11` flag before its creation). 

### Availability
The SteamTinkerLaunch Tray Icon availability may vary based on your desktop environment, as with all application tray icons. If there is no tray/panel for the icon to appear in then you will not have access to the Tray Icon. If you do not see the tray icon for other applications (e.g. Steam), then you won't see the tray icon for SteamTinkerLaunch either.

On Steam Deck, the Tray Icon is disabled in Game Mode and is only available in Desktop Mode. 

### GNOME Tray Icons Reloaded Extension
As of 21/03/2023 there appears to be an issue with the GNOME Tray Icons Reloaded extension that means the SteamTinkerLaunch tray icon conflict with other tray icons. This was reported specifically with Steam's tray icon from [this comment on #765](https://github.com/sonic2kk/steamtinkerlaunch/issues/765#issuecomment-1477090186).