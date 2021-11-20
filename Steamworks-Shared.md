# [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)

Steam uses the Steamworks Common Redistributables (228980) *(aka `Steamworks Shared` or `CommonRedist`)* package to
collect several packages, which are often a dependency for games and install those automatically if required.
Those are for example multiple dotnet, vcredist or physx versions _(see [here](https://steamdb.info/app/228980/depots/))_
The automatic installation is regularly done via the [Steam First Time Setup](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup), which is triggered on every game launch.

**steamtinkerlaunch** offers the option to manually trigger and also modify the [Steam First Time Setup](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-First-Time-Setup),
but also is able to install the Steamworks Shared packages easily into any
[Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) using any [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine) version via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line).

**steamtinkerlaunch steamworksshared l** _(or short steamtinkerlaunch sws l)_
lists all available packages _(shipped with the static list regularly in /usr/share/steamtinkerlaunch/misc/steamworks-shared.txt`)_

**steamtinkerlaunch steamworksshared i** _(or short steamtinkerlaunch sws i)_
installs a package using the following additional parameters:
- <packagename> _(a valid packagename from `steamtinkerlaunch sws l`)_
- <SteamAppID or pfx>x _(either a [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) of an installed game
                       or any absolute path to a writable directory to be used as[Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) )_
- optional <wine> _(optionally an absolute path to any wine binary to be used for the installation)_


If a [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) was used as parameter **steamtinkerlaunch** tries to autodetect both
the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) 
and the configured [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) -> [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)
version and uses them.

If the wine version was not provided as optional argument and could not be determined as well,
the currently set default from the [Game Default Template Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Default-Config) is used.

_example:_
`steamtinkerlaunch sws i openal /tmp/blah`
will install openal into the _(empty)_ directory `/tmp/blah` using the default [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) -> [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine)
