[CheatEngine](https://github.com/cheat-engine/cheat-engine)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

Set `RUN_CHEATENGINE` to 1 to automatically start CheatEngine when the game begins.
When the game exits, CheatEngine will be closed automatically as well.

When the CheatEngine installation can't be found, it will be installed automatically,
using innoextract if available or with wine as a fallback,
For the latter, its own temporary [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) is created and removed after successful extraction of the CheatEngine directory.
In both cases, the resulting directory is inside `STLCEDIR.`It is then used without any active installation into the corresponding game [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix).

You can even manually install your own cheat engine version by moving the files into a folder named after the version (`Cheat Engine 7.4` for example).

so the final path may look like `STLCFGDIR/cheatengine/Cheat Engine 7.4/`
where `STLCEDIR is the location of steamtinkerlaunch config directory (by default it's /home/USERNAME/.config/steamtinkerlaunch`)

If the CheatEngine Installer Setup can't be found, it will be downloaded automatically *(see **INFO 1)** below)*
The CheatEngine Version `CHEATENGINEVERSION` and the corresponding md5sum `CHEATENGINEMD5SUM` can be found in the [global.conf](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config).

Enabling CheatEngine is also possible by simply adding the game to the "CheatEngine" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories).

Some games *(afaik primarily multiplayer)* are not cheat-safe and could lead to a ban, so **cheat responsibly **!

***
### Notes

* Cheat Engine upstream decided to no longer host a clean, ad-free CheatEngine72.exe installation on GitHub, hiding it on their Patreon page.
The older 7.1 version is still on GitHub
Starting with [this commit](https://github.com/frostworx/steamtinkerlaunch/commit/9897a9bd6907b5b7454862dd8e2e86504c14eace) _(by @SaifRushdHadad)_
steamtinkerlaunch pulls the removed version 7.2 from the wayback machine.

* [fearlessrevolution](https://fearlessrevolution.com), the main source of cheat tables for cheat engine, has also started locking there cheat tables behind an additional app [FearLessRevolution APP](https://fearlessrevolution.com/viewtopic.php?t=13270) to "protect" cheat developers from having their work stolen. I have not been able to get this to work on Linux, and there are reports of possible malware. You also have to pay a few to be able to use the entire app (the free version limits you to using hotkeys to toggle cheats instead of checkboxes)
