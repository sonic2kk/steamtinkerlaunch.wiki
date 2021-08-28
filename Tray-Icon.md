# [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon)

**stl** also offers a Tray Icon, which automatically starts and is available until **stl** *(or the started game)* exits.
Can be disabled *(by default enabled)* with disabling `USETRAYICON` in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu))*.
Right Click opens The Menu.
Middle Click Closes The Menu.

#### Tray Icon Buttons
- "Kill Proton Game" *(kills the currently running Proton game by killing its wineserver via [Proton Kill-Switch](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-KillSwitch))*
- "Pause/Unpause active window" *(waits 5 seconds and un-/pauses the process of the window which is currently active)*
- "Shader Menu" *(opens [Shader Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management) for the currently running Game - Shaders can be added/removed on the fly here)*
- "Open running game in VR" *(opens the running game in [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR). If the current game window is unknown it can be picked)*
- "Pick Window Name" *(the name of the picked window will be stored as `GAMEWINDOW` in the [Metadata](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support))*
- "Steam Reset Collections" *(just a shortcut for the steam command `steam://resetcollections` - mostly for [Adding a Non-Steam Game](https://github.com/frostworx/steamtinkerlaunch/wiki/Add-Non-Steam-Game))*
- "Update Window Template" *(the template config for the currently open window will be updates with the current size, as soon as the window closes - see [Gui Window Size](https://github.com/frostworx/steamtinkerlaunch/wiki/Gui-Window-Size))*
- "Launch custom script" *(start the custom user script `/dev/shm/stl/customscript` - optionally used by [Flat2VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Flat2VR))*
- "Depressurizer" *(start [Depressurizer](https://github.com/frostworx/steamtinkerlaunch/wiki/Depressurizer))*
- "Game Files" *(xdg-open [Game Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Files) easily via menu)*
