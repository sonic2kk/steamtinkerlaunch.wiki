# [ENV Variables](https://github.com/frostworx/steamtinkerlaunch/wiki/ENV-Variables)

Any user defined custom variable can be easily added either [per-game](#per-game) or [globally](#global) for every game.

## per-game

The variable simply needs to be added to the corresponding configfile in `~/.config/steamtinkerlaunch/gamecfgs/customvars/${SteamAppid}.conf`
The config is automatically created on game launch and is available at once for configuration within the  [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu)
The config is automatically sourced before the actual game launch _(in fact already before a possible [Custom Program](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program) launch)_

## global

The variable simply needs to be added to the corresponding configfile in `~/.config/steamtinkerlaunch/gamecfgs/customvars/global-custom-vars.conf`
The config is automatically created on game launch and is available at once for configuration within the  [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu)
The config is automatically sourced before the actual game launch _(in fact already before a possible [Custom Program](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program) launch)_
The [per-game](#per-game) is loaded after the global one, allowing to override global variables per-game.
