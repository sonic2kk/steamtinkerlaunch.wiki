# [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime)

Introduced with proton 5.13-1 the Steam Linux Runtime is autostarted and part of the game command line parameters.

When **steamtinkerlaunch** is used as [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option)
both the Steam Linux Runtime and the [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version show up in the Steam Game launch command and therefore can be read by **steamtinkerlaunch**.
In that case the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime) and the [Steam Reaper](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Reaper) can be disabled per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)

When starting **steamtinkerlaunch** as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) there are no Steam Linux Runtime parameters in the Steam Game launch command and therefore cannot be disabled
*(maybe comparable to the [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) version, which doesn't show up as command line parameter as well and is used 'under the hood')*.

See also [here](https://github.com/frostworx/steamtinkerlaunch/issues/324) for the following chapter:

`steamtinkerlaunch` uses an old "v1" `toolmanifest.vdf` when used as Steam Compatibility Tool.
With this old `toolmanifest.vdf` the Steam Linux Runtime is not even started and `steamtinkerlaunch` works until game requirements/dependencies are covered with globally installed packages _(I'm looking at you, gstreamer)_.

When using `steamtinkerlaunch` as [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option), the Steam Linux Runtime is loaded directly on game launch (comes from game launch parameters in this case),
which in turn also triggers the currently in-Steam-selected Proton _(before `steamtinkerlaunch` is even touched)_.
Then the game starts regularly _(likely it is not even using SLR here, but SLR just closed after its Proton launch attempt exited and steamtinkerlaunch starts the game afterwards - just guessing)_

With an updated v2 `toolmanifest.vdf` _(back in Steam Compatibility Tool mode)_, SLR autostarts as well, but any system access to system files is rejected from the SLR container, so `steamtinkerlaunch` can't be used _(not only `/usr/share/steamtinkerlaunch/ is inaccessible, but also all _(optional)_ 3rd party tools)_.
Files in `$HOME` are accessible in theory, but copying _(or symlinking if even possible)_ all `/usr/share/steamtinkerlaunch/` and 3rd party tools f.e. to `~/.config/steamtinkerlaunch/global/` is no sane option, because it can be restricted anytime as well.

By using the per-game option `FORCESLR` it is possible to forcefully start the game with the SLR, although it was not provided as game command line parameter, by reusing the last used SLR command `LASTSLR`, which is always automatically updated in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config)

Both the v1 `toolmanifest.vdf` and the Steam Launch Option can be closed down upstream any time _(assuming this is a goal when using a container)_,
which _(probably)_ would kill Steam Tinker Launch _(and of course every other tool which works similar)_ forever.
I hope this won't happen, but IMHO it is not that unlikely.
