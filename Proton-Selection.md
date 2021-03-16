**stl** provides the option to easily choose a specific Proton Version per game, by simply selecting one from an auto-generated dropdown Menu in
the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu).

The function can also be en-/disabled in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) *(by default disabled!)*, but if **stl** is used as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool) with a Proton game,
a force override flag disables the set flag, as it obviously requires any Proton version to start. In this case the latest official Proton Version is set by default.

The List of available Proton Versions is generated on the first **stl** launch *(in `/dev/shm`)* and recreated when a new Proton Version was added on the fly.

**stl** searches in the following sources for Proton Versions to generate the list:
- user installed compatibility tools *(~/.steam/steam/compatibilitytools.d/)*
- system-wide compatibility tools *(/usr/share/steam/compatibilitytools.d)*
- official proton versions installed via Steam in default SteamLibrary *(~/.steam/steam/steamapps/common/)*
- official proton versions installed via Steam in additional SteamLibrary Paths *(the additional Paths are extraced from ~/.steam/steam/config/config.vdf)*
- a [custom Proton List](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Selection#custom-proton-list)

##### Custom Proton List
The optional custom Proton List `CUSTOMPROTONLIST` in [`STLCFGDIR`](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#user-configuration)
is used as additional source for custom Proton Versions for inclusion into the auto-generated Proton Version (dropdown) List.

###### Adding Entries to the Custom Proton List

There are several methods to add new entries to the list
*(besides editing it manually / via [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog))*:

###### Adding local Custom Proton
a locally installed Custom Proton can be added
- via [Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line): `stl addcustomproton` or just `stl acp` 
  *(accepting an absolute path to a proton executable as optional argument)*

A `proton` file can be selected via file-requester
and an optional "proton version name" can be entered in a separate field.

###### Download Custom Proton
Custom Proton packages can also be downloaded and added by
- using the button `Download Custom Proton` in the [Extra Buttons Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#Extra-Buttons)
- via [Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line): `stl dlcustomproton|dcp <url>`
  *(accepting direct download URL  as optional argument)*

With either method a download requester with a dropdown menu is opened.

![stl download custom proton gui with german translation](https://github.com/frostworx/repo-assets/blob/master/pics/stl-dcp.jpg)

The menu is auto-generated, by parsing all `CP_*` *(Custom Proton)* URLs from the [Url Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#url-config)
for proton packages. Currently, the following Custom builds are parsed *(feel free to recommend one if you think something is missing)*

- [GloriousEggroll](/https://github.com/GloriousEggroll/proton-ge-custom)
- [Proton TKG](https://github.com/Frogging-Family/wine-tkg-git)
- [Protola](https://github.com/Patola/wine)

Packages *(`tar.*`, `zip`)* containing a `proton` file will be extracted and added to the List of available Proton Builds.

###### Automatic Proton version
Using the variable `WANTPROTON` in configs and tweaks it is possible to automatically request a specific proton version to be used with the corresponding game.
If `AUTOPULLPROTON` is enabled *(it is by default)* **stl** will automatically download the specific proton version and install it.
