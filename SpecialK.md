# [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK)

_("Special K is an extensive game modifying framework allowing for various forms of in-depth tweaking of a game.")_

- [project page](https://wiki.special-k.info/)
- [pcgamingwiki article](https://www.pcgamingwiki.com/wiki/Special_K)

**Currently (2021.10) SpecialK doesn't seem to work via Proton - so the minimal stl implementation is disarmed - see end of text @DISARMED**

**Using SpecialK can lead to a ban, so make sure to check this [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) before using!**

SpecialK can be enabled in **stl** by enabling `USESPECIALK` either in the  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu), directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game to a `SpecialK` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

Additionally the version `SPEKVERS` used can be configured. SpecialK doesn't have versioned releases _(anymore)_, so the options are
- stable
- test
- old

Where `stable` and `test` are used from [here](https://discourse.differentk.fyi/t/download-special-k/1461)
and the `old` version `0.8.66` _(which is said to have been working once via proton)_ from [here](https://github.com/Kaldaien/SpecialK/releases/tag/sk_0_8_50)

When SpecialK is enabled for a game, **stl** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir

**DISARMED**
SpecialK doesn't seem to work via Proton anymore currently, that's why
- any further automated setup is not implemented _(a ini file for the copied dll needs to be created/modified)_
- the copied destination dll is disabled by appending a_DISARMED suffix to the filename _(else the game would crash on start)_
- for testing just comment out the `SPEKDST="${SPEKDST}_DISARMED"` line in **stl**

With enabled SpecialK but without curresponding ini file, the game will close immediately, and will create a template ini in the game dir.

The reason for currentt stable/testing not working might be
`wine: Call from 7BC321D0 to unimplemented function POWRPROF.dll.PowerSettingRegisterNotification, aborting`,
the old version doesn't use that dll/function.

If someone finds out something useful feel free to report!
