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
- discord

Where `stable` and `test` are used from [here](https://discourse.differentk.fyi/t/download-special-k/1461)
and the `old` version `0.8.66` from [here](https://github.com/Kaldaien/SpecialK/releases/tag/sk_0_8_50)

# discord Version
The newest SpecialK version can only be found on the SpecialK discord channel and therefore needs to be installed manually
to `~/.config/stl/downloads/specialk/discord/SpecialK.7z` when using `discord`
This version is does work, as it has a `UsingWINE` configuration option, which disables all non-working functions automatically.


When SpecialK is enabled for a game, **stl** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir
- install `dxsetup` _(and vcrun2019)_ from [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)

**DISABLED**
The default version used by **stl** is _(currently)_ the `old` version, because both `stable` and `test` need _(at least)_ this missing function:
`wine: Call from 7BC321D0 to unimplemented function POWRPROF.dll.PowerSettingRegisterNotification, aborting` _(see @DISABLED below)_
That's why the copied `stable` and `test` destination dll is disabled by appending DISABLED suffix to the filename _(else the game would crash on start)_
_(for testing `stable` or `test` just comment out the `SPEKDST="${SPEKDST}_DISABLED"` line in **stl**)_

I'm not interested in spending more time in enhancing the current implementation for obvious reasons, so
I only tested 4 games, two `64-bit` and 2 `32-bit` games:
both `64-bit` games worked:
- `Witcher 3`
- `Saints Row The Third Remastered`

both `32-bit` games did not work:
- `Alien: Isolation`
- `Bayonetta`

