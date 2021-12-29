# [SteamUser](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser)

In regular [Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine), the "default windows user" in a [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)
has the same name as the linux user.

[Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) uses a more generic approach and always uses the "windows user" `steamuser`
in the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) / [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)

Like in real Windows, most of all game configurations are stored in the user directory *(in rare cases also directly in the gamedir)*

# backup

By using the [Backup Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support) option it is possible to both backup and restore this directory,
where the restore trigger is customizable.

# symlink

**steamtinkerlaunch** also gives the option in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) to symlink the `steamuser` directory into a central location - either
- per game *(`~/.config/steamtinkerlaunch/proton/steamuser/$SteamAppID` [SteamAppID](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamAppID) - `USESUSYM`)*
- or globally *(`~/.config/steamtinkerlaunch/proton/steamuser/global -`USEGLOBSUSYM` - requires `USESUSYM` to be set as well)*

Using the latter option it is possible to use one single `steamuser` directory for all [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) games together

Both [Compatdata Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect) modes have a specific `REDIRSTEAMUSER` option, which can be either set to
[symlink](#symlink) or [restore-backup](#restore-backup) - see [SteamUser-Redirect](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata-Redirect#SteamUser-Redirect)

For other Symlink Options see [Symlinks](https://github.com/frostworx/steamtinkerlaunch/wiki/Symlinks)
