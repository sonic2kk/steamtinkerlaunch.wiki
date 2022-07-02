# [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK)

_("Special K is an extensive game modifying framework allowing for various forms of in-depth tweaking of a game.")_

- [project page](https://wiki.special-k.info/)
- [github project page](https://github.com/SpecialKO/SpecialK)
- [pcgamingwiki article](https://www.pcgamingwiki.com/wiki/Special_K)

**NOTE:**
SpecialK currently requires a Proton version which ships at least the `api-ms-win-crt-string-l1-1-0.dll`,
only tested with Proton GE, but latest Experimental, TKG, probably work as well.
**steamtinkerlaunch** won't automatically change the Proton version, but warns _(log & notifier)_ that above dll wasn't found.

**Using SpecialK can lead to a ban, so make sure to check this [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) before using!**

SpecialK can be enabled in **steamtinkerlaunch** by enabling `USESPECIALK` either in the  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu), directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game to a `SpecialK` [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections).

# Features
When SpecialK is enabled for a game, **steamtinkerlaunch** will
- download and extract _(requires 7zip)_ the corresponding version `SPEKVERS` if not available yet _(download also available via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line))_
- determine the architecture of the game exe
- download/update the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) if required
- read the Render Api used by the game from above List
- copy the matching _(32 or 64 bit)_ SpecialK dll under the correct name _(depending on the render api `dxgi.dll`, `d3d9.dll` or `opengl32.dll`)_ into the gamedir
- install `dxsetup` _(and vcrun2019)_ from [Steamworks-Shared](https://github.com/frostworx/steamtinkerlaunch/wiki/Steamworks-Shared)
- auto-enable the SpecialK `UsingWINE` configuration option.
- option to automatically download and use the latest SpecialK version when version "default" or "latest" is used

# Sucessfully tested so far _(with the `discord` version)_:
- `Witcher 3`
- `Alien: Isolation`
- `Saints Row The Third Remastered`
- `Bayonetta`
- `Dishonored 2`
- `Fallout 4`
- `Thief`

_(looks like all games from the [Compatibility List](https://www.pcgamingwiki.com/wiki/List_of_games_compatible_with_Special_K) do work)_

# Versions
**steamtinkerlaunch** distinguishes between four different SpecialK versions `SPEKVERS`:
- `default` # the default version available from the [project page](https://wiki.special-k.info/)
- `latest` # the latest version from the [github project page](https://github.com/SpecialKO/SpecialK/releases)
- any version available on the [github project page](https://github.com/SpecialKO/SpecialK/releases)

_(the list of versions available for the menu dropdown is only automatically downloaded if `USESPECIALK` is enabled, else only "default" and "latest" are available)_

# using [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) and [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK) together
SpecialK supports loading ReShade as a plugin, but unfortunately this leads to a crash _(currently)_.
The functionality is already implemented _(apart from auto-adding ReShade to the SpecialK ini if enabled)_, but commented out because it crashes.
Edit `function setShadDestDir`, `function useReshade` and `function prepareSpecialKReshade` if you want to play with it.

# issues?
maybe user/configuration problem, but seems like toggling the OSD window freezes the gfx (no longer responsive, closed the game via KillSwitch)

