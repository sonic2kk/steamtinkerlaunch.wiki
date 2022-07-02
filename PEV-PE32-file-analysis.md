# [PEV - PE32 file analysis](https://github.com/frostworx/steamtinkerlaunch/wiki/PEV-PE32-file-analysis)

[pev](https://github.com/merces/pev) is a mighty PE file analysis toolkit, which allows to analyse and/or extract windows exe files easily.

**steamtinkerlaunch** allows to use multiple of its tools to automatically extract data (and files) from the corresponding game exe:
All tools can be enabled per game separately under the [Tools](https://github.com/frostworx/steamtinkerlaunch/wiki/Tools) [category](https://github.com/frostworx/steamtinkerlaunch/wiki/Category-Menus)
of the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu).

Currently supported tools are:
- `peldd` _(shows library dependencies for a given PE file)_
- `pepack` _(search packers in PE files)_
- `peres` _(extract binary data of resources)_
- `pescan` _(search for suspicious things in PE files)_
- `pesec` _(checks for security features in PE files)_
- `pestr` _(search for strings in PE files)_
- `readpe` _(show PE file headers)_

_(see project page for details)_

Every enabled tool will automatically extract its data into its correpsonding subdirectory under `~/.config/steamtinkerlaunch/games/pev/$TOOLNAME/$SteamAppId/`
even before the **steamtinkerlaunch** [Wait Requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Wait-Requester) appears.
The tools are started forked _(so using `&`)_ and therefore do not block the further progress and are skipped automatically, if the destination file already exists.

All supported tools can be used automatically on the game exe, by dropping the game into a "PEV" [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections)
