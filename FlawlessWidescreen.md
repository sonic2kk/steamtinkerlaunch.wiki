# [FlawlessWidescreen](https://github.com/frostworx/steamtinkerlaunch/wiki/FlawlessWidescreen)

**steamtinkerlaunch** has automatic support for [FlawlessWidescreen](https://www.flawlesswidescreen.org) _(fws)_, a tool 
"to craft fixes and patches to get games functioning correctly in UltraWide/Surround/Eyefinity gaming resolutions"

Support for `fws` can be enabled per game in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by adding the game into a `FWS` [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections)

When enabled, **steamtinkerlaunch** will

- automatically  download and extract `fws` _(into `~.config/steamtinkerlaunch/downloads/flawlesswidescreen`)_
- automatically install vcrun2010 into the game `WINEPREFIX` _(required by `fws`)_
- game architecture determination to launch the correct `fws` exe 
- start `fws` together with the game _(directly from the download directory above - no installation required)_

