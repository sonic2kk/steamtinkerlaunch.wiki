# [Depressurizer](https://github.com/frostworx/steamtinkerlaunch/wiki/Depressurizer)

Depressurizer is a windows "Steam library categorizing tool" *(see [Project Page](https://github.com/Depressurizer/Depressurizer) for details)*

**stl** automates the whole *(download/install/configuration/start)* processes
required to use the program under linux via [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton)/[Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)

**The program generally works, but due to the "light version" of the `Steamworks Shared` dotnet package, some functions are limited or non-functional
  When the newest [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton)-[Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine) version
  doesn't have dotnet [Winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks) problems anymore, the installer might switch to the full dotnet installation**

Features/Options:

- auto-download the latest [release](https://github.com/Depressurizer/Depressurizer/releases/latest) if not found locally or if auto-update *(`DPRSPAUTOUP`)* is enabled in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu)
- the newest exe version found in the download dir *( `~/.config/stl/downloads/depressurizer/`)* is always used automatically
- configurable *([Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu))* own [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) *(default in `~/.config/stl/depressurizer`)*
- automatic installation of dotnet 4.8 via [Steam First Time Setup packages](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup) using an own *(bundled)* `iscriptevaluator` set
- individually configurable [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu)
- option to symlink all required vdfs from the linux steam installation into the Depressurizer [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) directory
  *(default is working with copies, in which case the original vdf files remain untouched - use symlinks at your own risk!)*
- can be started directly from [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) or from [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon)
- an initial setup launch needs below 30 seconds from scratch until the first program window


The Steam files copied/symlinked from the Steam installation are:

`
- appcache/appinfo.vdf
- appcache/packageinfo.vdf
- userdata/$STEAMUSERID/7/remote/sharedconfig.vdf
- userdata/$STEAMUSERID/760/screenshots.vdf
- userdata/$STEAMUSERID/config/localconfig.vdf
- userdata/$STEAMUSERID/config/shortcuts.vdf
`
