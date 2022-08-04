# [Steam Deck](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Deck)

**Steam Tinker Launch Steam Deck support is still in early stages _(see incomplete #Issues)_ and might improve later when user reports start**
**For Steam Deck related issues, suggestions, discussions please use this [extra Steam Deck issue](https://github.com/frostworx/steamtinkerlaunch/issues/272) or directly [this](https://github.com/frostworx/steamtinkerlaunch/pulls)**
_(for flatpak [this one](https://github.com/frostworx/steamtinkerlaunch/issues/27))_

_(this wiki assumes steamtinkerlaunch is started directly from Steam. it might behave differently when started from Desktop)_

Installing steamtinkerlaunch and its dependencies _(or in fact anything)_ to the root filesystem is not the best option,
as it will be removed with upcoming "firmware" updates.
One solution to circumvent this would be using flatpak _(if you're interested in contributing, please discuss [in this flatpak issue](https://github.com/frostworx/steamtinkerlaunch/issues/27))_.
The alternative idea is, to use a special Steam Deck detect function, which automatically changes several configuration options required for the Steam Deck
and also installs missing dependencies into a seperate directory within the home directory.
Fortunately most hard-dependencies are already preinstalled in the official steamos installation, so just a few additional packages need to be installed.


# How to install on Steam Deck

Simply download the main `steamtinkerlaunch` [script](https://raw.githubusercontent.com/frostworx/steamtinkerlaunch/master/steamtinkerlaunch) and start it as deck `user` _(ssh is fine, no need to switch to the desktop)_.
_(the downloaded script can be removed afterwards, as it creates a new full installation itself - see below)_

It doesn't matter from which device you download the script, but it needs to be _(copied and)_ started directly from the Steam Deck.
Make sure leave the scriptname untouched (so `steamtinkerlaunch`). Do not rename it or, when downloaded from the toy-os windows make sure to remove any suffix it might have added automatically.

After installation Steam needs to be restarted, because Steam doesn't detect newly added compatibility tools on the fly automatically!
If you want to use steamtinkerlaunch as steam launch option and not as compatibility tool for whatever reason,
be aware that steamtinkerlaunch does not automatically add its installation directory to `$PATH` and therefore the program steamtinkerlaunch in `steamtinkerlaunch %command%`
can't be found. To circumvent this you can either use `/home/deck/stl/prefix/steamtinkerlaunch %command%` as launch option
or append `PATH=$PATH:/home/deck/stl/prefix/` to your `~/.bash_profile`, so the installation directory is automatically added to PATH in the future when the deck user logs in.
It is recommended to simply use steamtinkerlaunch as compatibility tool though (see [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option) and [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool))

# Steam Deck Support Features

`steamtinkerlaunch` will automatically configure everything required to make it a seamless experience on the Steam Deck, by automatically applying the following
configurations when the running system is a Steam Deck _(simple grep for "steamdeck" in "/etc/os-release" for now)_:

- it will create a new full `steamtinkerlaunch` installation into the `/home/deck/stl/prefix/` by cloning the current master from the `steamtinkerlaunch` git project _(the directory is not added to `$PATH` automatically!)_
- _(for now)_ this installation will always be updated to the latest commit automatically on every `steamtinkerlaunch` launch
- missing dependencies _(maybe also some optional)_ will be automatically downloaded and installed and extracted into `/home/deck/stl/deps/` and the `PATH` is expanded using it automatically
  _(in fact this is currently only `wget` and `innoextract`)_
- added `LD_PRELOAD="/usr/lib/libcurl.so.4"` for the curl commands downloading above dependencies, because it is currently _(2022.04.13)_ broken in the steam-runtime:
  `curl: /home/deck/.local/share/Steam/ubuntu12_32/steam-runtime/pinned_libs_64/libcurl.so.4: version `CURL_OPENSSL_4' not found (required by curl)`
- added the same LD_PRELOAD to the gitUpdate function (f.e. to make automatic git update of the steamtinkerlaunch project functional)
- yad, the main missing dependency, will be automatically installed from the default AppImage into `/home/deck/stl/deps/`
- `steamtinkerlaunch` will be automatically added a "Steam Compatibility Tool" by using a symlink to the `steamtinkerlaunch` executable in the `/home/deck/stl/prefix/` directory
- the default resolution for all steamtinkerlaunch windows without a resolution preset will be 1280x800 _(Steam Deck screen resolution)_
- all notifiers are automatically disabled, they seem to conflict with Steam running
- window-resolution functions are completely disabled, because they all have 1280x800
- the `~/.config/gtk-3.0/gtk.css` will be automatically expanded with a bigger scrollbar on start and the change will be reverted on exit
- optionally enabled joypad/controller controls for the steamtinkerlaunch menus _(see ##Controller-Mapping below)_
- some features might not be available at all on the Steam Deck(?)

## Controller Mapping 

`steamtinkerlaunch` optionally uses an unusual, but pretty fine working workaround to enable controller controls for its menus:
By default it generates the config file `/home/deck/.config/steamtinkerlaunch/steamdeck.conf`
with the default _(dummy)_ value `STLCTLID="31337"`

This file is loaded on every game start on Steam Deck.
When the value is default _(so `31337`)_ loading any controller configs is completely skipped and `steamtinkerlaunch` needs to be controlled via touchscreen.

**while testing it was sometimes required to reset the controls manually via ssh. You should know how to do this on your own, in case something goes wrong!**

The command line to load the controller mapping for a specific SteamAppId using steam is
`steam steam://forceinputappid/$SteamAppId`

to reset to the current default value use
`steam steam://forceinputappid/0` _(doesn't seem to be needed here though)_

to load the Steam Deck Interface controller mapping
`steam steam://forceinputappid/769` _("ValveTestApp769")_

To enable controller support, the user needs to replace the `31337` with a SteamAppID of their choice.
The game for that SteamAppID needs to be owned, because it needs to a pseudo user configured controller mapping and ideally should be a game, which the user does not even play _(with joypad)_:

The default local/user created controller mappings are stored under `/home/deck/.local/share/Steam/steamapps/common/Steam Controller Configs/$STEAMUSERID/config/$SteamAppID/controller_neptune.vdf`

`steamtinkerlaunch` replaces that config file with a shipped one `/home/deck/stl/prefix/misc/stl-steamdeck-control.vdf` which has _(currently very basic)_ joypad/controller mappings to make steamtinkerlaunch controllable.
When the revision of the shipped config is greater than the current one, the current one will be updated automatically.

Unfortunately this file actually has to be created by the user, as it is completely ignored otherwise.
So the user needs to create a custom controller mapping for their chosen game `STLCTLID` and configure _(at least)_ one random button _(shouldn't matter which, as it is overwritten anyway)_

From now on `steamtinkerlaunch` checks for `/home/deck/.local/share/Steam/steamapps/common/Steam Controller Configs/$STEAMUSERID/config/$STLCTLID/controller_neptune.vdf` _(creates a backup, if it doesn't contain 'Steam Tinker Launch')_
and loads that controller mapping directly before the [Wait Requester](https://github.com/frostworx/steamtinkerlaunch/wiki/Wait-Requester) appears.
The requester can now be accepted with **A**

# Mappings
Controls for `steamtinkerlaunch` are currently _(currently)_ like this:
**A**   : key_press SPACE
**B**   : key_press ESCAPE
**X**   : key_press TAB
**dpad**: cursor keys

_(PRs, suggestiopns for improved configs are very welcome, I'm no joypad person)_

When done with configuring and starting the game, the controller mappings for the started game are explicitly loaded automatically.
When exiting the game the controller mappings for the Steam Deck interface are automatically loaded as well.


# Issues
_(some are not steamtinkerlaunch related, but it is affected)_

- not every function is working yet, some will be rewritten to be functional, some others might not be available at all _(mostly because of bigger missing dependencies)_
- Steam Deck built-in gamescope seems to have issues sometimes with multiple windows open - a rare jittering can occur then
- steamtinkerlaunch needs to be controlled via touchpad initially _(see ##Controller-Mapping above for optional controller support)_
- the steam touchpad sometimes is not recognized at the screen border (f.e. clicking a button at the bottom right is complicated/impossible)
- sometimes a subwindow is openend behind the main settings window (looks randomly, so I assume it is caused by some double tab on the touchscreen). of course this window can't be accessed until the settings menu is open, because alt+tabing between multiple windows doesn't work
- steamtinkerlaunch usually uses system notifiers for status updates of (install) processes. As those do not work on the Steam Deck, it is currently impossible to know if an installation is still running or of it silently crashed _(ssh is your friend)_
  _(f.e. initially installing all shader repos requires its time (~3GB))_

_(incomplete, not everything tested - to be filled, depending on reports)_

# What works
- most functions/features [wiki](https://github.com/frostworx/steamtinkerlaunch/wiki) should just work

# What does not work
- Wiki _(the yad appimage does not have webkit support)_
- gamescope functions are disabled, because gamescope is started globally together with wayland and can't be modified by the user officially _(yet?)_
- the trayicon is not available
- every optional feature which requires external, not available programs.
  missing external programs:
  - wine
  - scummvm
  - replay-sorcery
  - pev
  - p7zip
  - nyrna
  - imagemagick
  - gameconqueror
  - boxtron
  - more?
  _(see [AUR](https://aur.archlinux.org/packages/steamtinkerlaunch) for more programs and/or the features they are used from)_
