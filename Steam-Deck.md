# [Steam Deck](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Deck)

*The implementation is WIP and incomplete. Pretty much already works fine, but expect issues _(see incomplete #Issues)_*

_(this wiki assumes steamtinkerlaunch is started directly from Steam. it might behave differently when started from Desktop)_

**For Steam Deck related issues, suggestions, discussions please use this [extra Steam Deck issue](https://github.com/frostworx/steamtinkerlaunch/issues/272) or directly [this](https://github.com/frostworx/steamtinkerlaunch/pulls)**
_(for flatpak [this one](https://github.com/frostworx/steamtinkerlaunch/issues/27))_


Installing steamtinkerlaunch and its dependencies _(or in fact anything)_ to the root filesystem is not the best option,
as it will be removed with upcoming "firmware" updates.
One solution to circumvent this would be using flatpak _(if you're interested in contributing, please discuss [in this flatpak issue](https://github.com/frostworx/steamtinkerlaunch/issues/27))_.
The alternative idea is, to use a special Steam Deck detect function, which automatically changes several configuration options required for the Steam Deck
and also installs missing dependencies into a seperate directory within the home directory.
Fortunately most hard-dependencies are already preinstalled in the official steamos installation, so just a few additional packages need to be installed.


# How to install on Steam Deck

Simply download the main `steamtinkerlaunch` script and start it as deck `user`.
_(the downloaded script can be removed afterwards, as it creates a new full installation itself - see below)_

# Steam Deck Support Features

`steamtinkerlaunch` will automatically configure everything required to make it a seamless experience on the Steam Deck, by automatically applying the following
configurations when the running system is a Steam Deck _(simple grep for "steamdeck" in "/etc/os-release" for now)_:

- it will create a new full `steamtinkerlaunch` installation into the `/home/deck/stl/prefix/` by cloning the current master from the `steamtinkerlaunch` git project
- _(for now)_ this installation will always be updated to the latest commit automatically on every `steamtinkerlaunch` launch
- missing dependencies _(maybe also some optional)_ will be automatically downloaded and installed and extracted into `/home/deck/stl/deps/` and the `PATH` is expanded using it automatically
  _(in fact this is currently only `wget`)_
- yad, the main missing dependency, will be automatically installed from the default AppImage into `/home/deck/stl/deps/`
- `steamtinkerlaunch` will be automatically added a "Steam Compatibility Tool" by using a symlink to the `steamtinkerlaunch` executable in the `/home/deck/stl/prefix/` directory
- the default resolution for all steamtinkerlaunch windows without a resolution preset will be 1280x800 _(Steam Deck screen resolution)_
- all notifiers are automatically disabled, they seem to conflict with Steam running
- window-resolution functions are completely disabled, because they all have 1280x800
- the `~/.config/gtk-3.0/gtk.css` will be automatically expanded with a bigger scrollbar on start and the change will be reverted on exit
- some features might not be available at all on the Steam Deck(?)
- some I forgot


# Issues
_(some are not steamtinkerlaunch related, but it is affected)_

- not every function is working yet, some will be rewritten to be functional, some others might not be available at all _(mostly because of bigger missing dependencies)_
- gamescope seems to have issues sometimes with multiple windows open - a rare jittering can occur then
- I'm still looking for an option to seamlessly add joypad button controls for steamtinkerlaunch _(and revert those settings when steamtinkerlaunch closes)_
- because of missing joypad functions steamtinkerlaunch needs to be controlled via touchpad currently
- the steam touchpad sometimes is not recognized at the screen border (f.e. clicking a button at the bottom right is complicated/impossible)
- sometimes a subwindow is openend behind the main settings window (looks randomly, so I assume it is caused by some double tab on the touchscreen). of course this window can't be accessed until the settinsg menu is open, because alt+tabing between multiple windows doesn't work
- Vortex installation and start seems to work fine, MO2 installation does not work yet though using the same changes in the installer required(?) to also get the Vortex installation running
- steamtinkerlaunch usually uses system notifiers for status updates of (install) processes. As those do not work on the Steam Deck, it is currently impossible to know if an installation is still running or of it silently crashed _(ssh is your friend)_
  _(f.e. initially installing all shader repos requires its time (~3GB))_


_(incomplete, not everything tested - to be filled, depending on reports)_


# What works
- most functions/features should just work

# What does not work
- Wiki _(the yad appimage does not have webkit support)_
- MO2 installation _(see #Issues)_
- gamescope functions are disabled, because it is already globally running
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
  - innoextract
  - gameconqueror
  - boxtron
  - more?
  _(see [AUR](https://aur.archlinux.org/packages/steamtinkerlaunch) for more programs and/or the features they are used from)_
