# [Compatdata Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect)

**might require some more optimizations and improvements - free to submit test results, improvements, suggestions**

When changing the used [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions)
for a game, files in the [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) are changed and renewed.
This does not always work good and since recent [Proton Versions](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions)
it is even possible, that the [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) has to be removed as it got broken.


**steamtinkerlaunch** can circumvent this problem, by allowing to map the currently selected [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions)
to a corresponding [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) directory *(or alternatively [delete the compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Delete))*

This can be configured via two different ways, by selecting either [single-proton](#single-proton) or [global-proton](#global-proton) in the corresponding "Redirect compatdata" [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) option.
*(by default this option is "disabled" - means the regular [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) directory is used)*

When enabling either of the options **steamtinkerlaunch** doesn't migrate any game configuration _(yet?)_ from the current [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) to the new one,
so the user has to take care for migrating any configs.

# single-proton
When using this option the custom [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) directory is stored in the `compatdata/steamtinkerlaunch` subdirectory
as  as [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID)-[Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) *(f.e. 31337-proton-6.3-4)*
besides the regular [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) of the game.

The regular [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) will be replaced with a symlink pointing to the custom [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
If the regular [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) already exists, it will be
- reused, if its [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) matches
- renamed *(with random backup suffix)* if it is a real directory and the [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) does not match
- re-created if it is already a symlink, but points to a [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) using a different [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions)

The single-proton mode also works perfectly fine in combination with the mighty [One Time Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/One-Time-Proton).
**When using this option switching between different proton versions can no longer harm a [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)**


# global-proton

This option works basically almost identical to the [single-proton](#single-proton), but the custom [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)
is stored in $STLPROTCOMPDATDIR/compatdata-[Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) *(f.e. ~/.config/steamtinkerlaunch/proton/compatdata/compatdata-proton-6.3-4)*
The [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) symlink for the game is created accordingly.
**Using this option it is possible to share one single [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) between all games using this option and the same [Proton Version](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions)**


# SteamUser-Redirect

Both `single-proton` and `global-proton` options can be combined with the additional per-game `REDIRSTEAMUSER` option in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu),
which can be used on the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) directory.
The following modes are available:

* disabled *(default, the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) remains unmodified)*
* symlink *(the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) is symlinked to a central location - see [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) for options)*
* restore-backup *(the [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) is restored from the [Backup](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support) - see [Backup](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support) for options)*

When disabling a symlink again, **steamtinkerlaunch** replaces it with a real directory and either recovers the data from the central directory *(only when it is a per-game directory)* or recovers from the per-game backup if available.
