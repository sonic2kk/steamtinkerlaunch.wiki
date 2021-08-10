# [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool)

**stl** can be added as Steam Compatibility Tool, simply by using the **stl** built-in [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) options:

- `stl compat add` *(adds stl under compatibilitytools.d/SteamTinkerLaunch)*
- `stl compat del` *(deletes compatibilitytools.d/SteamTinkerLaunch)*
- `stl compat (get)` *(checks the state of compatibilitytools.d/SteamTinkerLaunch)*

If `add` is selected and stl is started from a different path than before, the symlink will be automatically updated.

*(as usual, when a Steam Compatibility Tool was added, Steam needs to be restarted to make the added Tool available)*

![Steam-Compatibility-Tool](https://github.com/frostworx/repo-assets/blob/master/gifs/Steam-Compatibility-Tool.gif)

**All programs used as custom Compatibility Tool *(of course including stl)* are started without the [Steam Linux Runtime](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Linux-Runtime)!**

**For every game using any Compatibility Tool, Steam downloads the Windows version, so if you want to use stl with a linux game, use the [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option)!**

**Proton versions for a game can only be changed from inside stl when using it as Steam Compatibility Tool - the function is disabled when using stl as  [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option) **

**I've been using stl globally for all games *(by selecting it in Steam under "Settings/SteamPlay/Use for all other titles")* for a while now and haven't recognized any problems.
although it works, it is not visible in above Setting though after having saved it...)**

*(It doesn't make any sense, but a game also works, when stl is set both as Launch Option and as Steam Compatibility Tool)*

