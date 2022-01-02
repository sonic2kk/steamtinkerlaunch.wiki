# [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK)

_("Special K is an extensive game modifying framework allowing for various forms of in-depth tweaking of a game.")_

- [project page](https://wiki.special-k.info/)
- [pcgamingwiki article](https://www.pcgamingwiki.com/wiki/Special_K)

**NOTE:**
SpecialK currently requires a Proton version which ships at least the `api-ms-win-crt-string-l1-1-0.dll`,
only tested with Proton-6.18-GE-2, but latest Experimental, TKG, STL probably work as well.
**steamtinkerlaunch** won't automatically change the Proton version, but warns _(log & notifier)_ that above dll wasn't found.


**Using SpecialK can lead to a ban, so make sure to check this [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) before using!**

SpecialK can be enabled in **steamtinkerlaunch** by enabling `USESPECIALK` either in the  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu), directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game to a `SpecialK` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

# Features
When SpecialK is enabled for a game, **steamtinkerlaunch** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` _(!=`discord` - see below)_ if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir
- install `dxsetup` _(and vcrun2019)_ from [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)

# Sucessfully tested so far _(with the `discord` version)_:
- `Witcher 3`
- `Alien: Isolation`
- `Saints Row The Third Remastered`
- `Bayonetta`
- `Dishonored 2`
- `Fallout 4`
- `Thief`

_(looks like all games from the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) to work)_

# Versions
**steamtinkerlaunch** distinguishes between four different SpecialK versions `SPEKVERS`:
- `stable` _(automatically downloadable, but doesn't work via Proton currently - see **DISABLED** below)_
- `test` _(automatically downloadable, but doesn't work via Proton currently - see **DISABLED** below)_
- `old` _(automatically downloadable, pretty ancient, but works via Proton. This version is used by default, but **steamtinkerlaunch** automatically switches to `discord` if that is available)_
- `discord` _(not automatically downloadable, needs to be manually downloaded from SpecialK discord and placed into `~/.config/steamtinkerlaunch/downloads/specialk/discord/` - either as `SpecialK.7z` or `Special_K.7z`)_

## stable and test Version
**DISABLED**, because both `stable` and `test` need _(at least)_ this missing function:
`wine: Call from 7BC321D0 to unimplemented function POWRPROF.dll.PowerSettingRegisterNotification, aborting` _(see @DISABLED below)_
That's why the copied `stable` and `test` destination dll is disabled by appending DISABLED suffix to the filename _(else the game would crash on start)_
_(for testing `stable` or `test` just comment out the `SPEKDST="${SPEKDST}_DISABLED"` line in **steamtinkerlaunch**)_

## old Version
The default version used by **steamtinkerlaunch**, because it is the only _(partily)_ working version which can be downloaded automatically.
It is recommended to use the [discord-Version](#discord-Version) though.
I only tested 4 games, two `64-bit` and 2 `32-bit` games with the `old` version:
both `64-bit` games worked:
- `Witcher 3`
- `Saints Row The Third Remastered`

both `32-bit` games did not work:
- `Alien: Isolation`
- `Bayonetta`

## discord Version
**recommended version**
The newest SpecialK version can only be found on the SpecialK discord channel and therefore needs to be installed manually
to `~/.config/steamtinkerlaunch/downloads/specialk/discord/SpecialK.7z` when using `discord`.
Upstream calls the archive `Special_K.7z` since mid 2021.11, **steamtinkerlaunch** should find and prefer archives with that name automatically.
When found there it is used automatically, no matter which Version is currently configured for the game.
This version does work, as it has a `UsingWINE` configuration option, which disables all non-working functions automatically.
**steamtinkerlaunch** auto-enables the `UsingWINE` configuration option.

# using [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) and [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK) together
SpecialK supports loading ReShade as a plugin, but unfortunately this leads to a crash _(currently)_.
The functionality is already implemented _(apart from auto-adding ReShade to the SpecialK ini if enabled)_, but commented out because it crashes.
Edit `function setShadDestDir`, `function useReshade` and `function prepareSpecialKReshade` if you want to play with it.

