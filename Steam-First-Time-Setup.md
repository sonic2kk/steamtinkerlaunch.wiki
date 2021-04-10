**stl** is able to start the `first time setup` *(aka `Steamworks Shared` or `CommonRedist`)* game dependency installation using `iscriptevaluator`,
which usually is triggered by steam "magically" without any obvious traces.

Being able to control `iscriptevaluator` programatically not only opens the door to many new useful features,
but also offers the possibility to enhance the steam-default install-mechanism of Steamworks Shared/CommonRedist dependencies.

The regular default steam mechanism works basically as follows:

The `iscriptevaluator` tool *(~/.local/share/Steam/legacycompat/iscriptevaluatorexe)* usually is started automatically with proton
before the game itself is started with two different command line parameters *(coming from steam)*:

- `legacycompat\evaluatorscript_$GAMESTEAMAPPID.vdf` *(hereinafter `EVALSC`)*:
This vdf file contains all packages which are supposed to be installed on the first run of the game *(so on proton `WINEPREFIX` (re-)creation)*
The file does not exist though but is temporarily autocreated and removed directly after it was used for the installation.

- `--get-current-step $GAMESTEAMAPPID` *(hereinafter `GECUST`)*:
This command is called as long the first command is not finished yet and its only function is to
update the current installation state for the Steam status requester.


The functionality in **stl** requires some modifications *(but also offers additional options - coming later)*:

# The regular `first time setup` process using stl:

1) **Find and use a Proton version**

Before the `iscriptevaluator` installation can even be started **stl** needs to find a usable proton version and is searching in the following order:

- in the current gameconfig *(see [Configuration-Locations](https://github.com/frostworx/steamtinkerlaunch#Configuration-Locations))* *(allow minor proton version mismatch)*
- in the default game template *(see [Configuration-Locations](https://github.com/frostworx/steamtinkerlaunch#Configuration-Locations))* *(allow minor proton version mismatch)*
- check for variable `$EARLYPROT` which contains the absolute path to a proton binary
- read the file `STLEARLYPROTCONF` *(~/.config/stl/protonearlyproton.conf)* which defines the variable `$EARLYPROT`

When a proton executable was found it is used to launch above `iscriptevaluator` commands.
Initially only the `EVALSC` command is important as it triggers the creation of the required `EVALSC` file:

2) **Capture the `EVALSC` vdf config**

As the `EVALSC` is not available, **stl** starts a capture function, which saved the file as soon as it is available.
The storage directory used is described under [Metadata-Support](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support).
If the file is already found there it is directly used and the capture is skipped.

3) **Start the First Time Setup**

The captured `EVALSC` can't be used directly with `iscriptevaluator`,
as the path to the directory which holds the corresponding installer file is unknown.
It can be either in the gamedir or in the `Steamworks Shared` path.
Fortunately the gamedir is inside a variable and the latter is hardcoded and can't be changed by the user, and therefore always is `"$STEAM_COMPAT_CLIENT_INSTALL_PATH/steamapps/common/Steamworks Shared"`
*(which should resolve to `~/.local/share/Steam/steamapps/common/Steamworks Shared` on most systems)*
**stl** does some magic to find and set the correct winepath for each of the install packages and inserts it as `foreign_install_path` variable in `EVALSC` *(which is empty by default)*
(found the `foreign_install_path` string hint in [this excellent wiki](https://steamcommunity.com/sharedfiles/filedetails/?id=2386287653) - **Read it!**)

A windows variant of the path *(autocreated with some bash expansions)* is `seded` into a copy of `EVALSC`
and finally the `iscriptevaluator` install process is started using the modified `EVALSC`.

4) **Updating the Steam Status Requester `GECUST`**
While `EVALSC` is running Steam repeatedly triggers the `GECUST` command to fetch the Installation Status for the Steam Requester.
This works the same way in **stl** with the additional feature, that the currently running Installation exe is shown inside the same Steam Requester as well.

![first-time-setup](https://github.com/frostworx/repo-assets/blob/master/pics/first-time-setup.jpg)

5) **When the installation is finished the start process continues as usual**


# Skipping the `first time setup`:
The whole `iscriptevaluator` process can be skipped by simply creating the [Metadata](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support) file
`$EVMETAID/SKIP-${EVALSC}_${STEAM_COMPAT_APP_ID}.vdf` *(so usually ~/.config/stl/meta/eval/id/SKIP-evaluatorscript_${STEAM_COMPAT_APP_ID}.vdf)*

# Triggering the `first time setup`:
The `first time setup` process is automatically triggered when
- the WINEPREFIX does not yet exist for the game
- the `EVALSC` file does not exist in [Metadata](https://github.com/frostworx/steamtinkerlaunch/wiki/Metadata-Support)
- the variable `$RUNEVAL` is set to `1` *(which can be done f.e. by creating the file `$STLSHM/runeval.txt` (`/dev/shm/stl/runeval.txt`))*


# Possible future additions:

- (re-)create the whole `WINEPREFIX` *(including First Time Setup)* for the game on the fly with one click *(optionally also with recovering `steamuser` from the [backup](https://github.com/frostworx/steamtinkerlaunch/wiki/Backup-Support))*
- Checkbox Gui, to easily create a custom install vdf
  - as template for future use
  - for instant installation of the picked redist files
- Install vdfs automatically by putting the game into the corresponding [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#steam-categories)
- Automatically use `EVALSC` with "ADDON-" prefix additional to the regular `EVALSC` when found
- Automatically use `EVALSC` with "CUSTOM-" prefix in place of the regular `EVALSC` when found
- more
