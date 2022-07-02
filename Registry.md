# [Registry](https://github.com/frostworx/steamtinkerlaunch/wiki/Registry)

**auto apply registry files**

If `REGEDIT` is
- set to 0 it will be skipped completely
- set to 1 either
  - an existing registry file `$STLREGDIR/$SteamAppId.reg` _(usually ~/.config/steamtinkerlaunch/regs/$SteamAppId.reg`)__ will be applied 
  - the registry opens for manual configuration

When `$SteamAppId.reg` was applied, `REGEDIT` will be set to "0" in the game config, to skip regedit on the following game starts.
`REGEDIT` can be enabled either via  [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) or via [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections).
