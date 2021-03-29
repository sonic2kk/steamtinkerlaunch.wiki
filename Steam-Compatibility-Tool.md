**stl** can also be used as Steam Compatibility Tool, simply by using the **stl** built-in [Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line) options:

- `stl compat add` *(adds stl under compatibilitytools.d/SteamTinkerLaunch)*
- `stl compat del` *(deletes compatibilitytools.d/SteamTinkerLaunch)*
- `stl compat (get)` *(checks the state of compatibilitytools.d/SteamTinkerLaunch)*

If `add` is selected and stl is started from a different path than before, the symlink will be automatically updated.

*(as usual, when a Steam Compatibility Tool was added, Steam needs to be restarted to make the added Tool available)*

**All programs used as custom Compatibility Tool *(of course including stl)* are started without the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime)!**

**For every game using any Compatibility Tool, Steam downloads the Windows version, so if you want to use stl with a linux game, use the [Launch Option](https://github.com/frostworx/steamtinkerlaunch#steam-launch-option)!**

**It should also work to use stl globally for all games, by selecting it in Steam under "Settings/SteamPlay/Use for all other titles" - I use it for all games, but configure it per game**

![stl steam compat](https://github.com/frostworx/repo-assets/blob/master/gifs/stl-steam-compat.gif)

*(It doesn't make any sense, but a game also works, when stl is set both as Launch Option and as Steam Compatibility Tool)*

