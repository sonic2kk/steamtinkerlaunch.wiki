[CheatEngine](https://github.com/cheat-engine/cheat-engine)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*

<hr>

# NOTE: Cheat Engine is subject to removal in future releases of SteamTinkerLaunch. See [#618](https://github.com/frostworx/steamtinkerlaunch/issues/618)

<hr>

Set `RUN_CHEATENGINE` to 1 to automatically start CheatEngine when the game begins.
When the game exits, CheatEngine will be closed automatically as well.

When the CheatEngine installation can't be found, it will be installed automatically (requires 7zip to be installed).
The resulting directory is inside `STLCEDIR.`It is then used without any active installation into the corresponding game [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix).

You can even manually install your own cheat engine version by moving the files into a folder named after the version (`Cheat Engine 7.4` for example).

so the final path may look like `STLCFGDIR/cheatengine/Cheat Engine 7.4/`
where `STLCEDIR is the location of steamtinkerlaunch config directory (by default it's /home/USERNAME/.config/steamtinkerlaunch`)

If the CheatEngine archive can't be found, it will be downloaded automatically *(see #Notes)** below)*
The CheatEngine Version `CHEATENGINEVERSION` and the corresponding md5sum `CHEATENGINEMD5SUM` can be found in the [global.conf](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config).

Enabling CheatEngine is also possible by simply adding the game to the "CheatEngine" [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections).

Some games *(afaik primarily multiplayer)* are not cheat-safe and could lead to a ban, so **cheat responsibly **!

***
### Notes

* Cheat Engine upstream decided to no longer host a clean, ad-free CheatEngine72.exe installation on GitHub, hiding it on their Patreon page.
  Starting with [this commit](https://github.com/frostworx/steamtinkerlaunch/commit/27f3f1e4c31b71eaec6311d22963eb3ced8d3907)
  steamtinkerlaunch uses the [ScoopInstaller project](https://github.com/ScoopInstaller/Binary) as downlod source.
* [fearlessrevolution](https://fearlessrevolution.com), the main source of cheat tables for cheat engine, has also started locking there cheat tables behind an additional app [FearLessRevolution APP](https://fearlessrevolution.com/viewtopic.php?t=13270) to "protect" cheat developers from having their work stolen. I have not been able to get this to work on Linux, and there are reports of possible malware. You also have to pay a few to be able to use the entire app (the free version limits you to using hotkeys to toggle cheats instead of checkboxes)
