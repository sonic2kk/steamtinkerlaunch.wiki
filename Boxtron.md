# [Boxtron](https://github.com/frostworx/steamtinkerlaunch/wiki/Boxtron)
- *(Project Page: [Boxtron](https://github.com/dreamer/boxtron))*
- *(See Also: [Boxtron Wiki](https://github.com/dreamer/boxtron/wiki/), [Luxtorpeda](https://github.com/frostworx/steamtinkerlaunch/wiki/Luxtorpeda))*

[Boxtron](https://github.com/dreamer/boxtron) is a Steam compatibility tool to run DOS games available on Steam through the native Linux release of [DOSBox-Staging](https://github.com/dosbox-staging/dosbox-staging).

## Enable Boxtron
### SteamTinkerLaunch UI
SteamTinkerLaunch should automatically detect your Boxtron installation path and default to `/usr/share/boxtron/run-dosbox` as the Boxtron command.

However, you can check to make sure it is set correctly or point SteamTinkerLaunch to a different installation by verifying the "Boxtron command" item in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config) points to your Boxtron installation. If it says `(None)` or you want to point it to a different installation, you can do so by clicking on the box and navigating to the Boxtron installation.

SteamTinkerLaunch offers the ability to globally set Boxtron arguments. This should not be necessary, the default `--wait-before-run` should suffice, but if you have a specific option you want to set you can do so.

### Configuration File
You can modify the values for these options in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config) with a text editor.

- To set the path to Boxtron, you can edit the value of `BOXTRONCMD` (e.g. `BOXTRONCMD="/home/gaben/boxtron/run-dosbox"`).
- To set custom arguments to pass to Boxtron, you can edit the value of `BOXTRONARGS`. It's a good idea always have `--wait-before-run` somewhere in your custom argument to Boxtron.

## Using Boxtron
To start a game with Boxtron, enable the "Boxtron" option in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu). This will run your game with Boxtron.

If there are several games you want Boxtron to be enabled for by default, you can create a [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections) with the name `DOSBox` and add your desired games to this collection. Any game in this collection started with SteamTinkerLaunch will have Boxtron enabled by default.

It is also possible to enable Boxtron for your game by setting `USEBOXTRON="1"` in your [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config) using a text editor.