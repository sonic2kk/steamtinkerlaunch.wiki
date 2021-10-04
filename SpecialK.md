# [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK)

_("Special K is an extensive game modifying framework allowing for various forms of in-depth tweaking of a game.")_

- [project page](https://wiki.special-k.info/)
- [pcgamingwiki article](https://www.pcgamingwiki.com/wiki/Special_K)

**Currently (2021.10) SpecialK `stable` and `testing` _(see below)_ don't seem to work via Proton - so stl uses the `old` version - see end of text @DISABLED**

**Additionally SpecialK `old` does not work with current stable Proton 6.3-7, because it is missing several required dlls - f.e. api-ms-win-crt-string-l1-1-0.dll, api-ms-win-crt-stdio-l1-1-0.dll...**
**Looks like any newer Proton version does have those dlls _(latest official `experimental`, TKG, GE and even STL do)_. Tested successful with Proton-GE-6.18-GE-2!**
**stl won't switch the proton version automatically, but just launch a warning notifier when the first DLL wasn't found in the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)
and skip the SpecialK function, so the game can be started anyway!**

**Using SpecialK can lead to a ban, so make sure to check this [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) before using!**

SpecialK can be enabled in **stl** by enabling `USESPECIALK` either in the  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu), directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game to a `SpecialK` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

Additionally the version `SPEKVERS` used can be configured. SpecialK doesn't have versioned releases _(anymore)_, so the options are
- stable
- test
- old

Where `stable` and `test` are used from [here](https://discourse.differentk.fyi/t/download-special-k/1461)
and the `old` version `0.8.66` from [here](https://github.com/Kaldaien/SpecialK/releases/tag/sk_0_8_50)

The default version used by **stl** is _(currently)_ the `old` version, because both `stable` and `test` need _(at least)_ this missing function:
`wine: Call from 7BC321D0 to unimplemented function POWRPROF.dll.PowerSettingRegisterNotification, aborting` _(see @DISABLED below)_

When SpecialK is enabled for a game, **stl** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir
- install `dxsetup` _(and vcrun2019)_ from [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)

**DISABLED**
`stable` and `test` SpecialK versions don't seem to work via Proton anymore currently _(at least because of the missing function PowerSettingRegisterNotification mentioned above)_,
that's why
- any further automated setup is not implemented _(possible tweaks to the ini file for the copied dll)_
- the copied  `stable` and `test` destination dll is disabled by appending DISABLED suffix to the filename _(else the game would crash on start)_
- for testing just comment out the `SPEKDST="${SPEKDST}_DISABLED"` line in **stl**

If someone finds out something useful feel free to report!
