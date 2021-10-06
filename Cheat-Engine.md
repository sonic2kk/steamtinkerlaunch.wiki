[CheatEngine](https://github.com/cheat-engine/cheat-engine)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

_(there are people linking here, who claim that this function is broken since some time. it is not - it just works -
those people either can't read or stupidly refuse to understand where the actual problem is, or try to put their own "solution" into a better light)_

Set `RUN_CHEATENGINE` to 1 to automatically start CheatEngine when the game starts.
When the game exits CheatEngine will be closed automatically as well.

When the CheatEngine installation can't be found, it will be installed automatically,
using innoextract if available or with wine as fallback.
For the latter an own temporary [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) is created and removed after successful extraction of the CheatEngine directory.
In both cases the productive directory is inside the `STLCEDIR` and is used from there without any active installation into the corresponding game [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix).

If the CheatEngine Installer Setup can't be found, ~~it will be downloaded automatically~~ *(see **INFO 1)** below)*
The CheatEngine Version `CHEATENGINEVERSION` and the corresponding md5sum `CHEATENGINEMD5SUM` can be found in the [global.conf](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config).

Enabling CheatEngine is also possible by simply adding the game to the "CheatEngine" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

Some games *(afaik mostly multiplayer)* are not cheat-safe and could lead to a ban, so **be careful with cheating**!

1) Cheat Engine upstream decided to no longer host a clean, ad-free CheatEngine72.exe installation on github, but hide it on their patreon page instead.
The older 7.1 version is still on github and automatic installation should just work with changing `CHEATENGINEVERSION` and the corresponding md5sum `CHEATENGINEMD5SUM` in the global.conf
I only tested that removed version CheatEngine72.exe *(md5sum 8ce5de1b284bc9f865865902fea09489)*, that's why I leave it set as default.
If someone confirms that 7.1 works as expected *(without ads or similar)* I would downgrade the defaults.

If someone is interested in spending some time in a bigger workaround, you might want to read and reopen [this closed issue](https://github.com/frostworx/steamtinkerlaunch/issues/200)
or directly the issue I created [upstream](https://github.com/cheat-engine/cheat-engine/issues/1523).

Replacing the download/install with the [direct link download from the ce homepage](https://github.com/cheat-engine/cheat-engine/issues/1523#issuecomment-808011383)
should be [very simple](https://github.com/frostworx/steamtinkerlaunch/issues/200#issuecomment-808055625).
Of course this rar could be removed or replaced with a ad version any time, that's why I have no interest in spending any time in this.
I test-downloaded the rar with 1 week between and both times it had
**94be778390423675a61b63c3a5d51196  CheatEngine7.rar**
as md5sum.
