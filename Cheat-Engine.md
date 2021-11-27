[CheatEngine](https://github.com/cheat-engine/cheat-engine)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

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
The older 7.1 version is still on github-
Starting with [this commit](https://github.com/frostworx/steamtinkerlaunch/commit/9897a9bd6907b5b7454862dd8e2e86504c14eace) _(by @SaifRushdHadad)_
steamtinkerlaunch pulls the removed version 7.2 from the wayback machine.
