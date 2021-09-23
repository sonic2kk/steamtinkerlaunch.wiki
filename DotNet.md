# [DotNet](https://github.com/frostworx/steamtinkerlaunch/wiki/DotNet)

Many 3rd party tools require dotnet _(mostly dotnet48)_ to be installed _(f.e. [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex), but many others as well)_
wine versions below 6.6 have issues with installing dotnet48 _(see https://bugs.winehq.org/show_bug.cgi?id=49897 (ff) for more info)_

Currently _(2021.09)_ the official proton wine version is 6.3, so not compatible,
Proton-GE *might* work, but f.e. doesn't have "UIAutomationCore.DLL" which is at least needed by [Vortex](https://github.com/frostworx/steamtinkerlaunch/wiki/Vortex)

Proton-TKG works fine _(tested Proton-tkg 6.17.r0.g5f19a815.release)_
