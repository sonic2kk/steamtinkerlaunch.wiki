# [Download Custom Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Download-Custom-Wine)

## Overview
SteamTinkerLaunch provides basic functionality to download custom Wine builds. These are downloaded and extracted into the SteamTinkerLaunch configuration folder. You can find the paths on the [Paths wiki page](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Paths), and they can be updated by modifying the `WINEDLDIR`.

The Custom Wine download option can be found on the Main Menu, or accessed via the command line. Refer to `steamtinkerlaunch help` for command line usage details.

These Wine builds are used internally by SteamTinkerLaunch, so are stored in its internal folder structure, much like [custom Proton downloads](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Download-Custom-Proton).

The list of available Wine builds is auto-generated, by parsing all `CW_*` (Custom Wine) URLs from the [Url Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Url-Config) file. It goes to these URLs and fetches a list of releases.

**NOTE**: `jq` is required for this functionality to work. On Steam Deck, `jq` should be present, but on Linux Desktop you may need to install this package separately.

## Available Builds
Currently the following Wine builds are available:
- [Wine-GE](https://github.com/GloriousEggroll/wine-ge-custom)
- [Kron4ek Wine](https://github.com/Kron4ek/Wine-Builds)
- [Lutris Wine](https://github.com/lutris/wine)

![Download-Custom-Wine](https://github.com/frostworx/repo-assets/blob/master/pics/Download-Custom-Wine.jpg)

Once downloaded, Wine builds can be used with games. You can choose to use Wine instead of Proton on the Game Menu by selecting enabling the Wine checkbox under the Wine options. From here you can choose your Wine build that you want to use. By default, SteamTinkerLaunch will attempt to use the Steam Linux Runtime with your game, but you can disable this by toggling the "Use Steam Linux Runtime" checkbox, the same as for Proton games.

Game compatibility with Wine may be more limited than with Proton, so it is recommended to only use Wine with Non-Steam Games or custom programs that may require it. Note that SteamTinkerLaunch does **not** currently install DXVK or vkd3d-proton for custom Wine versions that may not come with these already.

## Advanced
### Adding Custom URLs
You can add your own Wine URL to the URL configuration file, following the same variable naming scheme (prefixing it with `CW_`) and ensuring that the archive format matches Kron4ek, Wine-GE or Lutris Wine archive formats, so that it can be extracted successfully. SteamTinkerLaunch will then attempt to fetch the release archives.

An example entry might be something like `CW_MYCUSTOMWINE="https://github.com/CoolUser/AwesomeWineFunTimes/releases"`.

### Adding Custom Wine Builds
It is also possible to manually add your own extracted Wine archive to SteamTinkerLaunch. Your archive should go into the `WINEEXTDIR` (see [Paths wiki](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Paths#downloads-paths)) and have a top-level folder with the name of the Wine build. Inside that folder should be the Wine folder structure, with `bin`, `lib`, etc. You can use an existing extracted Wine version from SteamTinkerLaunch as a reference if you need to.

This option may be useful if you have existing Wine downloads (e.g. from Lutris) that you want to be made available within SteamTinkerLaunch. It is also useful if SteamTinkerLaunch cannot download/extract the Wine release archive you want to use, or if you're using a custom build. 

If your Wine version cannot use the same directory structure for some reason, it may be possible to create symlinks that mimic the directory structure. Likewise, symlinking builds of Wine that you have already downloaded for something like Lutris may also work.

### ProtonUp-Qt
ProtonUp-Qt offers the ability to select custom directories for compatibility tools. You can set a custom Steam directory to the `WINEEXTDIR` (see [Paths wiki](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Paths#downloads-paths)) and then use ProtonUp-Qt to manage downloading and extracting the Wine versions for you.