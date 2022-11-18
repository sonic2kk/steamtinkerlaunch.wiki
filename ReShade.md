# [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade)

*(Project Page: [ReShade](https://reshade.me))*

*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*
Set `INSTALL_RESHADE` to 1 to automatically install ReShade into the selected game dir.
Set `USERESHADE` to 1 to start the game with ReShade enabled

If `DOWNLOAD_RESHADE` is set to 1, all required files for ReShade are [downloaded](https://github.com/frostworx/steamtinkerlaunch/wiki/Downloads) once into `RESHADESRCDIR`
of course, you can install all files manually as well. make sure to rename all files correctly:

**64bit** `d3dcompiler_47.dll`: -> d3dcompiler_47_64.dll
**32bit** `d3dcompiler_47.dll`: -> d3dcompiler_47_32.dll
`ReShade64.dll`, `ReShade32.dll`: renaming is not required as they will be placed in the game directory under the required name.

The required architecture is autodetected from the game.exe, and the matching files are copied from `RESHADESRCDIR` into the selected game dir
both download files and basic configuration were taken from [r/linux_gaming](https://www.reddit.com/r/linux_gaming/comments/b2hi3g/reshade_working_in_wine_43) 

If `USERESHADE` is disabled and the corresponding game is started, all previously installed ReShade files will be renamed, so ReShade is disabled when the game starts.
When `USERESHADE` is re-enabled, the renamed files will be re-activated.

##### ReShade-Auto-Update
With `RESHADEUPDATE` being enabled *(per game)* in the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu)
- new ReShade Setups are downloaded/extracted automatically *(every Setup is also stored versioned from now on)*
(based on the global ReShade version in the [Global Menu](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Global-Menu), Which can also be auto-updated to the latest release version with the Auto update ReShade checkbox in [Global Menu](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Global-Menu)) 

- ReShade dlls are automatically updated in every game directory

see also:
[Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D)
[Shader-Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management)

##### ReShade-Version-Override
With `RSOVRD`, the global ReShade version can be overwritten on a per-game basis.

-  Any version can be set, and optionally, you can add `_Addon` for the addon support added in 5.0 onwards(**WARNING THIS WILL TRIGGER ANTI-CHEAT IN ONLINE GAMES**) after the version number (ex: `5.4.2_Addon`). 

- It will also automatically pull in the latest three versions (and two hardcoded versions) that you can select via the drop-down upon refresh of the game menu after enabling the per-game version override (`RSOVRD`)


# using [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) and [SpecialK](https://github.com/frostworx/steamtinkerlaunch/wiki/SpecialK) together
SpecialK supports loading ReShade as a plugin, but unfortunately, this leads to a crash _(currently)_.
The functionality is already implemented _(apart from auto-adding ReShade to the SpecialK ini if enabled)_, but commented out because it crashes.
Edit `function setShadDestDir`, `function useReshade`, and `function prepareSpecialKReshade` if you want to play with it.

