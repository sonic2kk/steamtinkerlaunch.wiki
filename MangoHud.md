# [MangoHud](https://github.com/frostworx/steamtinkerlaunch/wiki/MangoHud)

*(Project Page: [MangoHud](https://github.com/flightlessmango/MangoHud))*

*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))*
Set `MANGOHUD` to 1 to enable mangohud *(does nothing in stl itself, but just exports the upstream variable)*

MangoHud configuration options in **stl**:

If enabling `USEMANGOHUDSTLCFG` _("MangoHud config" in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config))_
**stl** uses `$MHIC` _(`~/.config/stl/mangohud/id/$SteamAppId.conf`)_ as MangoHud config.

if `$MHIC` is not found, **stl** will use `$MAHUTMPL` _(`~/.config/stl/mangohud/mangohud-stl-template.conf`)_ as template for `$MHIC`
if the stl template can't be found as well, stl uses the upstream `/usr/share/doc/mangohud/MangoHud.conf.example` as template

- on initial `$MAHUTMPL` creation, the MangoHud logfile `output_folder` will be automatically set to `/.config/stl/logs/mangohud/id/XXX`.
- on initial _(template `$MAHUTMPL` based)_ `$MHIC` creation, the `output_folder` is automatically set to `/.config/stl/logs/mangohud/id/$SteamAppId/`

A symlink `~/.config/stl/logs/mangohud/title/$GAMENAME` pointing to `/.config/stl/logs/mangohud/id/$SteamAppId/` is automatically created.

if `$MHIC` was _(created +)_ found
The upstream variable `MANGOHUD_CONFIGFILE` is exported pointing to `$MHIC`, so mangohud uses it automatically.
A symlink `~/.config/stl/mangohud/id/$GAMENAME.conf` pointing to `$MHIC` is automatically created.

Both `$MAHUTMPL` and `$MHIC` will be added automatically to the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu) when found

Both enabling `MANGOHUD` and `USEMANGOHUDSTLCFG` is also possible by simply dragging the game into the corresponding [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
