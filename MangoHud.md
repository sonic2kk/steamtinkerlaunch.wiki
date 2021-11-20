# [MangoHud](https://github.com/frostworx/steamtinkerlaunch/wiki/MangoHud)

*(Project Page: [MangoHud](https://github.com/flightlessmango/MangoHud))*

*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*
Set `MANGOHUD` to 1 to enable mangohud *(does nothing in steamtinkerlaunch itself, but just exports the upstream variable)*

MangoHud configuration options in **steamtinkerlaunch**:

If enabling `USEMANGOHUDSTLCFG` _("MangoHud config" in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))_
**steamtinkerlaunch** uses `$MHIC` _(`~/.config/steamtinkerlaunch/mangohud/id/$SteamAppId.conf`)_ as MangoHud config.

if `$MHIC` is not found, **steamtinkerlaunch** will use `$MAHUTMPL` _(`~/.config/steamtinkerlaunch/mangohud/mangohud-steamtinkerlaunch-template.conf`)_ as template for `$MHIC`
if the steamtinkerlaunch template can't be found as well, steamtinkerlaunch uses the upstream `/usr/share/doc/mangohud/MangoHud.conf.example` as template

- on initial `$MAHUTMPL` creation, the MangoHud logfile `output_folder` will be automatically set to `/.config/steamtinkerlaunch/logs/mangohud/id/XXX`.
- on initial _(template `$MAHUTMPL` based)_ `$MHIC` creation, the `output_folder` is automatically set to `/.config/steamtinkerlaunch/logs/mangohud/id/$SteamAppId/`

A symlink `~/.config/steamtinkerlaunch/logs/mangohud/title/$GAMENAME` pointing to `/.config/steamtinkerlaunch/logs/mangohud/id/$SteamAppId/` is automatically created.

if `$MHIC` was _(created +)_ found
The upstream variable `MANGOHUD_CONFIGFILE` is exported pointing to `$MHIC`, so mangohud uses it automatically.
A symlink `~/.config/steamtinkerlaunch/mangohud/id/$GAMENAME.conf` pointing to `$MHIC` is automatically created.

Both `$MAHUTMPL` and `$MHIC` will be added automatically to the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu) when found

Both enabling `MANGOHUD` and `USEMANGOHUDSTLCFG` is also possible by simply dragging the game into the corresponding [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
