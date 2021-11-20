# [Symlinks](https://github.com/frostworx/steamtinkerlaunch/wiki/Symlinks)

Since some time [Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton) uses symlinks for its system files in the [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix),
which saves a lot of space, probably also is faster to generate, but also leads to some customizing problems, f.e. using [Winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks).

Also, switching between [Proton Versions](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Versions) sometimes is problematic and the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata) needs to be removed
to be recreated correctly.

Therefore **steamtinkerlaunch** offers the following options, which could help
*(depending on the symlink count both might needs some time to finish, also there is no guarantee that this can't break the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix))*:

# Fix Symlinks

- When enabling `FIXSYMLINKS` *(in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))* **steamtinkerlaunch** searches for outdated symlinks in the current [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)/[Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)
directory, which point to a system file of a different Proton version than the currently used and tries to fix them. If the system file is not available in the current Proton version, the symlink will remain untouched.

# Unsymlink

- When enabling `UNSYMLINK` *(in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))* **steamtinkerlaunch** searches for all symlinks in the current [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)/[Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix)
directory, which point to a system file of a Proton directory and replaced them with the real file. If copying over the original file fails for whatever reason, the original symlink is restored.
This should help with several [Winetricks](https://github.com/frostworx/steamtinkerlaunch/wiki/Winetricks) problems.


Both options can be combined, where `FIXSYMLINKS` will be called first, so when using `UNSYMLINK` the system file for the currently used proton will be copied if it is available.

For symlinking the `steamuser` directory in a [Compatdata](https://github.com/frostworx/steamtinkerlaunch/wiki/Compatdata)/[Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) see [here](https://github.com/frostworx/steamtinkerlaunch/wiki/SteamUser)
