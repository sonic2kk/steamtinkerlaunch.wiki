# [Game Screen Resolution](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Screen-Resolution)

Automatically change the Screen Resolution before game starts and switch back to the previous resolution when it ends

By choosing the `Game Screen Resolution` in the dropdownmenu in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)
steamtinkerlaunch automatically changes the resolution to that size before the game starts, and switches back to the previous resolution afterwards.
If the value is none, the function is skipped.
The available resolutions are determined using xrandr, the resolution switch itself is done with xrandr as well.
This function is especially useful for games, which do not work with [GameScope](https://github.com/frostworx/steamtinkerlaunch/wiki/GameScope)
