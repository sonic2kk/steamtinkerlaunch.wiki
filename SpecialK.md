# [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK)

_("Special K is an extensive game modifying framework allowing for various forms of in-depth tweaking of a game.")_

- [project page](https://wiki.special-k.info/)
- [pcgamingwiki article](https://www.pcgamingwiki.com/wiki/Special_K)


**Using SpecialK can lead to a ban, so make sure to check this [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) before using!**

SpecialK can be enabled in **stl** by enabling `USESPECIALK` either in the  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu), directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game to a `SpecialK` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

**stl** distinguishes between four different SpecialK versions `SPEKVERS`:
- `stable` _(automatically downloadable, but doesn't work via Proton currently - see **DISABLED** below)_
- `test` _(automatically downloadable, but doesn't work via Proton currently - see **DISABLED** below)_
- `old` _(automatically downloadable, pretty ancient, but works via Proton. This version is used by default, but **stl** automatically switches to `discord` if that is available)_
- `discord` _(not automatically downloadable, needs to be manually downloaded from SpecialK discord and placed into `~/.config/stl/downloads/specialk/discord/SpecialK.7z`)_

# discord Version
The newest SpecialK version can only be found on the SpecialK discord channel and therefore needs to be installed manually
to `~/.config/stl/downloads/specialk/discord/SpecialK.7z` when using `discord`
When found there it is used automatically.
This version does work, as it has a `UsingWINE` configuration option, which disables all non-working functions automatically.
This option currently needs to be set manually in the `ini`, but I'll add an automation _(if possible)_.

When SpecialK is enabled for a game, **stl** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` _(!=`discord` - see above)_ if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir
- install `dxsetup` _(and vcrun2019)_ from [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)

**DISABLED**
The default version used by **stl** is _(currently)_ the `old` version, because both `stable` and `test` need _(at least)_ this missing function:
`wine: Call from 7BC321D0 to unimplemented function POWRPROF.dll.PowerSettingRegisterNotification, aborting` _(see @DISABLED below)_
and the _(best/newest)_ `discord` version can't be downloaded automatically.
That's why the copied `stable` and `test` destination dll is disabled by appending DISABLED suffix to the filename _(else the game would crash on start)_
_(for testing `stable` or `test` just comment out the `SPEKDST="${SPEKDST}_DISABLED"` line in **stl**)_


I only tested 4 games, two `64-bit` and 2 `32-bit` games with the `old` version:
both `64-bit` games worked:
- `Witcher 3`
- `Saints Row The Third Remastered`

both `32-bit` games did not work:
- `Alien: Isolation`
- `Bayonetta`

Likely the functional _(only tested Witcher 3)_ `discord` version works much better!
