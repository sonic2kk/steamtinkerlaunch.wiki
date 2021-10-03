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

**I'm using stl globally for all games *(by selecting it in Steam under "Settings/SteamPlay/Use for all other titles")* and haven't recognized any problems.
although it works, it is not visible in above Setting though after having saved it...)**
**Someone reported [here](https://github.com/frostworx/steamtinkerlaunch/issues/278#issuecomment-932826852), that it didn't work globally:**
Their fix was to manually set the name manually under `"0"`-> `"CompatToolMapping"` -> `"name"` in `~/.local/share/Steam/config/config.vdf`:

```
"CompatToolMapping"
{
	"0"
	{
		"name"		"Proton-stl"
		"config"		""
		"Priority"		"75"
	}
}
```

_(this manual step was not necessary previously)_

