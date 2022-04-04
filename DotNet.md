# [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet)

Many 3rd party tools require dotnet _(mostly dotnet48)_ to be installed _(f.e. [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex), but many others as well)_.

wine versions below 6.6 have issues with installing dotnet48 _(see https://bugs.winehq.org/show_bug.cgi?id=49897 (ff) for more info)_

Currently _(2021.09)_ the official proton wine version is 6.3, so not compatible,
and all custom Proton versions (Proton-GE, Proton-tkg) with a new enough wine version aren't compatible as well,
as they all do use wine staging which doesn't install dotnet48 correctly as well.

Using vanilla wine 6.16 and 6.17 _(6.18 had a [blocking bug](https://github.com/frostworx/steamtinkerlaunch/issues/312)_ f.e. from [Kron4ek](https://github.com/Kron4ek/Wine-Builds)
do install dotnet48 correctly, but don't use the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser), but the regular linux user and therefore is at least no solution for **steamtinkerlaunch**.

The only options I currently see are
- wait for official proton wine version >=6.6
- roll a custom proton with an up2date vanilla wine

There doesn't seem to be any pre-compiled custom proton with vanilla wine.
I uploaded a self-rolled _(using TKG)_ proton without staging `wine-6.17.r0.ga8583acae95 ( TkG Plain Esync )` [here](https://github.com/frostworx/steamtinkerlaunch-tweaks/releases/tag/Proton-6.17-STL-1)
which installs dotnet48 correctly _(no changes were made to the original source code)_.
Using this as default dotnet proton version for [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex) and possibly also [Mod-Organizer 2](https://github.com/frostworx/steamtinkerlaunch/wiki/Mod-Organizer-2)
until official proton doesn't work.
[This upstream warning](https://github.com/Frogging-Family/wine-tkg-git/releases/tag/6.17.r0.g5f19a815) also applies for this custom build,
so if it doesn't work on your system, you need to compile it yourself.

Update 2022.02:
Installation seemed to work fine using Proton-7.2-GE-2, the dotnet installation _(mscorsvw.exe)_ caused a coredump though.
Anyway the installed dotnet/vortex combo seems to work, all [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex) compatible installed games were added as expected as well. haven't started any game or mod.
Default USEVORTEXPROTON will remain Proton-6.17-STL-1 anyway for now _(see #393)_

Update 2022.04:
Installation seems to work fine using GE-Proton7-13 and Vortex using it seems to work as well.
MO2 no longer seems to require DotNet at all.
I'll leave this wiki for a while here, and either remove it completely later or cross it out for the future.
