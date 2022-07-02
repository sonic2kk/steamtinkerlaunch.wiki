# [Backup Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support)

## Backup:

With enabling `BACKUPSTEAMUSER` *(either directly in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config) or [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)
or by adding the game to the `Backup` [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections))*
all directories with files from the [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) inside the Proton `pfx` will be backed *(using `rsync`)* when closing the game.
The destination directory is `STLCFGDIR/backup/steamuser/id/$AID`. 
A `backup-timestamp` file with the current epoch time is written in the same directory, which is optionally used to [restore](#Restore) the [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) data.

A `STLCFGDIR/backup/steamuser/title/$GAMETITLE` symlink pointing to it will be created as well.

![Backup-Support](https://github.com/frostworx/repo-assets/blob/master/gifs/Backup-Support.gif)

Files and directories can be excluded from the backup, by either adding them into the per game
`STLCFGDIR/backup/exclude/exclude-$AID.txt`
or into the globally parsed 
`STLCFGDIR/backup/exclude/exclude-global.txt`
exclude file.
For easier editing both files are also available via the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu).

## Restore:

The restoration of the backed up [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) offers multiple modes, which can be configured per game in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu).
The configured mode only has an effect, when a [backup](#Backup) was found and when a [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) is defined.
**This could be dangerous for your [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) files, so be careful what you select and you use it at your own risk!**
*(When removing a proton game from steam, the whole [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) dir *(including the [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) files)*
are automatically removed as well by steam, without any possibility to backup them before, so...)*

The following modes are available
*(`dst` stands for "the currently used `[steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser)` dir in [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)")*:

* "none"									:   Don't try to restore any [steamuser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser) data *(default)*
* "ask-always"								:   Always ask, never restore from the backup to `dst` automatically
                                                 *(probably nobody wants this permanently, as this will pop up on every game start)*                                        
* "ask-if-dst-has-no-backup-timestamp"		:	Ask, if `dst` doesn't have a `backup-timestamp` file
                                                 *(could be useful, but likely barely used. offering it anyways to cover almost every constellation)*
* "ask-if-unsure"							:   Ask if no clear strategy could be determined *(more or less just a fallback)*
* "restore-always"							:   Always restore from the backup to `dst` without asking *(so you blindly trust in the backup being correct)*
* "restore-if-backup-timestamp-is-newer"	:   Automatically restore, if both the backup and `dst`	have a `backup-timestamp` file, and the one from the backup dir is newer
* "restore-if-dst-has-no-backup-timestamp"	:   Automatically restore, if `dst` doesn't have a `backup-timestamp` file
                                                 *(likely nobody wants this, but offering it to cover almost every constellation)*
* "restore-if-dst-is-empty"					:   Automatically restore, if `dst` doesn't have any files
                                                 *(apparently the safest option to auto-recover old configs for a clean [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix))*
												 This mode is automatically used when using the `REDIRSTEAMUSER` mode with [Compatdata Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect)
