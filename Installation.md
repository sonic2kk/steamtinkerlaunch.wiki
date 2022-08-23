# [Installation](https://github.com/frostworx/steamtinkerlaunch/wiki/Installation)

There are a number of ways to install SteamTinkerLaunch.

## Package Manager
The preferred method is to use the package provided by your package manager, though they may not always be available or up-to-date. Some distributions offer either official or community maintained SteamTinkerLaunch packages. Several are listed below, but you might find other community packages in the wild as well.

[![Packaging status](https://repology.org/badge/vertical-allrepos/steamtinkerlaunch.svg)](https://repology.org/project/steamtinkerlaunch/versions)

Don't forget to add SteamTinkerLaunch as a [Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool), as this is the preferred way of using SteamTinkerLaunch with Proton.

## Manual Installation
If SteamTinkerLaunch is not available via your package manager yet, you can install it manually. Please note that a manual installation has no easy uninstallation unlike other methods such as using a package manager. Therefore it is not a preferred way of installing, see [#483](https://github.com/frostworx/steamtinkerlaunch/issues/483).

There are several [Hard Dependencies](#Hard-Dependencies) which are required to use SteamTinkerLaunch. When installing manually you will need to manage and install these yourself. There are some [Optional Dependencies](#Optional-Dependencies) (e.g., *Feral GameMode*) which are needed for extra functionality, but not required for SteamTinkerLaunch to build and install.

### Dependencies
#### Hard Dependencies
The following packages are required to build and install SteamTinkerLaunch:

| Package    | Notes                                            |
| ---------- | ------------------------------------------------ |
| `awk`      | `gawk` fully tested, `mawk` should work as well. |
| `bash`     | Only shell tested.                               |
| `git`      |                                                  |
| `pgrep`    |                                                  |
| `unzip`    |                                                  |
| `wget`     |                                                  |
| `xdotool`  |                                                  |
| `xprop`    |                                                  |
| `xrandr`   |                                                  |
| `xxd`      | Part of `vim`.                                   |
| `xwininfo` |                                                  |
| `yad`      | GUI toolkit. Version 7.2 or higher required (see [#98](https://github.com/frostworx/steamtinkerlaunch/issues/98)). <br /> As well as system-wide installs, SteamTinkerLaunch also supports [Custom Yad installs](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#custom-yad) and the [Yad AppImage](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#appimage). |

Most distributions should have the required hard dependencies, however not all distributions package an up-to-date Yad version. Check the [Yad wiki page](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad) for information on resolving this.

#### Optional Dependencies
As SteamTinkerLaunch offers a lot of third-party functionality, there are a number of optional dependencies which may be installed. These are not strictly needed for SteamTinkerLaunch to run but may be needed to use various functionality. Flatpak variations of these dependencies may be available but may not work with SteamTinkerLaunch. 

**NOTE**: You do not require ***all*** of these dependencies, but if there is any functionality of SteamTinkerLaunch you would like you will need to install any required dependencies before it will be available. **These can be installed after SteamTinkerLaunch is installed**, so you can expand/remove SteamTinkerLaunch dependencies as you desire them.

| Package/Program | Description | SteamTinkerLaunch Wiki Page |
| --------------  | ----------- | --------------------------- |
| [Boxtron](https://github.com/dreamer/boxtron) | Steam Compatibility Tool for running DOSBox games natively. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Boxtron). |
| [GameConqueror/scanmem](https://github.com/scanmem/scanmem) | Cheat/Debugging Utility (scanmem) with optional frontend (GameConqueror). | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/GameConqueror). |
| [GameMode](https://github.com/FeralInteractive/gamemode) | Configurable game optimization tool from Feral Interactive. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/GameMode). |
| [GameScope](https://github.com/Plagman/gamescope) | Tool from Valve for running games in an isolated Xwayland instance. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/GameScope). |
| [GDB](https://www.gnu.org/software/gdb/) | Debugging utility for programs from GNU. | N/A |
| [ImageMagick](https://imagemagick.org/) | Command line image editing suite.<br />Used for [Game Icons](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Icons) for [Game Desktop Files](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Desktop-Files). | N/A|
| [innoextract](https://github.com/dscharrer/innoextract) | Extracts setup executables.<br />Currently only required for SteamTinkerLaunch to install [Cheat Engine](https://github.com/frostworx/steamtinkerlaunch/wiki/Cheat-Engine). | N/A |
| [jq](https://stedolan.github.io/jq/) | JSON Parser utility.<br />Used to extract game names from the Steam API. | N/A |
| [libnotify](https://gitlab.gnome.org/GNOME/libnotify) | Used to send desktop notifications<br />A custom notifier may be defined. See [Notifier](https://github.com/frostworx/steamtinkerlaunch/wiki/Notifier) wiki page. | N/A |
| [MangoHud](https://github.com/flightlessmango/MangoHud) | Vulkan and OpenGL overlay for monitoring performance metrics such as FPS, temperatures, CPU/GPU load and more. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/MangoHud). |
| [net-tools](https://net-tools.sourceforge.io/) | Allows for game network activity monitoring | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Network-Monitoring). |
| [Nyrna](https://github.com/Merrit/nyrna) | Utility for putting games and applications to sleep to free up resources. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Nyrna). |
| [p7zip](http://p7zip.sourceforge.net/) | Command line port of 7-Zip to Unix-like systems.<br />Required for extracting [SpecialK](https://wiki.special-k.info/) archives. | N/A |
| [pev](https://pev.sourceforge.io/) | Extracts data from game executables. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/PEV-PE32-file-analysis). |
| [ReplaySorcery](https://github.com/matanui159/ReplaySorcery) | Low-overhead instant-replay solution for Linux, similar to AMD ReLive/Nvidia ShadowPlay/OBS Replay Buffer. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/ReplaySorcery.) |
| [rsync](https://rsync.samba.org/) | Versatile file copying and backup utility.<br />Used for backing up and restoring the [`steamuser`](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) folder of a Proton prefix. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support).  |
| [ScummVM](https://www.scummvm.org/) | Runs classic graphical adventure games and RPGs.<br />Required for starting ScummVM games natively via [Roberta](https://github.com/dreamer/roberta). | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Roberta). |
| [strace](https://strace.io/) | Diagnostic and debugging utility used for writing game logs.  | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Strace). |
| [usbutils](https://github.com/gregkh/usbutils) | USB utilities library (including `lsusb`).<br />Used for checking if a VR headset presence check. | N/A |
| [vkBasalt](https://github.com/DadSchoorse/vkBasalt) | Vulkan post-processing (shader) layer similar and mostly compatible with ReShade shaders. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/vkBasalt). |
| [vr-video-player](https://git.dec05eba.com/vr-video-player) | Virtual reality video player for playing stereoscopic videos, regular videos and games. | N/A. |
| [Wine](https://winehq.org/) | Runs Windows applications on Unix systems.<br />Used for running applications with system wine and performaing associated Wine configurations. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine). |
| [Winetricks](https://github.com/Winetricks/winetricks) | Provides workarounds for various problems with Wine.<br />Used for installing Winetricks workarounds/verbs on Wine/Proton prefixes. | [Available](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks). |
| [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils/) | Desktop environment application integration, such as for opening default browsers or text editors. | N/A |

### Build and Install
Once all of the **Hard Dependencies** and all of the **desired Optional Dependencies** are satisfied, you can install SteamTinkerLaunch manually by running the following command:

```sh
$ sudo make install
```

This will install SteamTinkerLaunch system-wide, usually in `/usr/bin/steamtinkerlaunch`.

After installation, be sure to add SteamTinkerLaunch as a [Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool), as this is the preferred way of using SteamTinkerLaunch with Proton.
