# [Add Non Steam Game](https://github.com/frostworx/steamtinkerlaunch/wiki/Add-Non-Steam-Game)

Adding a Non-Steam Game to Steam using SteamTinkerLaunch can be done either completely via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) or via GUI.

## GUI
The GUI can either be started via commandline `steamtinkerlaunch addnonsteamgame` or `steamtinkerlaunch ansg` without any further arguments, or with the additional `-ep=|--exepath=` parameter **plus** a `gui` parameter.

There is also an option on the [Main Menu](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Main-Menu) as an [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) to launch the Add Non-Steam Game GUI.

![image](https://github.com/sonic2kk/steamtinkerlaunch/assets/7917345/a0aeed4d-e03e-487a-9e28-56dedfb75b03)

When setting the game artwork, SteamTinkerLaunch will change the name so that it uses the correct format expected by Steam, including adding the AppID. Therefore, it doesn't really matter what name you give your source artwork files, as they will get renamed and moved into the Steam Grid artwork folder.

The artwork folder is typically located at `~/.local/share/Steam/userdata/<userid>/config/grid`.

## Command Line
Note that all paths passed to this command from the commandline **should be absolute paths**.

For [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) usage, you can use `steamtinkerlaunch addnonsteamgame` or `steamtinkerlaunch ansg`, followed by some of these parameters (EXE path is the only required field):
-	`-an=|--appname=`				(App Name - *optional*)
-	`-ep=|--exepath=`				(Full gamepath **required!**)
-	`-sd=|--startdir=`				(Start Dir - *optional*)
-	`-ip=|--iconpath=`				(Icon Path - *optional*)
-	`-lo=|--launchoptions`			(Game Launch Options - *optional*)
-	`-hd=|--hide=`					(Hide Game - *optional*, default disabled)
-	`-adc=|--allowdesktopconf=`		(Allow Desktop Conf - *optional*,?, default disabled)
-	`-ao=|--allowoverlay=`			(Allow Overlay - *optional*, default disabled)
-	`-vr=|--openvr=`				(OpenVR - *optional*, default disabled)
-	`-t=|--tags=`					(Tags - comma-separated, default empty)
-	`-ct|--compatibilitytool=`              (Compatibility Tool name, default empty, use name 'default' to use Steam default tool)

You can also pass various game artworks to this command with any (or none) of the following. A handy place to get game artwork is from [SteamGridDB](https://www.steamgriddb.com/). This functionality mirrors that of the [Set Game Artwork](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Custom-Game-Artwork) command.
-	`-hr=|--hero=`			(Hero/Banner Artwork Path - Recommended resolution of 3840x1240)
-	`-lg=|--logo=`			(Logo Artwork Path - Recommended 16:9 aspect ratio)
-	`-ba=|--boxart=`		(Boxart/Cover Artwork Path - Recommended resolution of 600x900)
-	`-tf=|--tenfoot=`		("Last Played" Artwork Path - Recommended resolution of 600x350)
-	`--copy`			(Copy files to artwork folder - This is the default if no option is passed)
-	`--link`			(Symlink files to artwork folder)
-	`--move`			(Move files to artwork folder)
-	`--auto-artwork`		(Search for artwork in game EXE directory, to take place of any selected artwork, or fall back to it)
-	`-sgid=|--steamgriddb-game-id=`	(Search SteamGridDB for grid based on its Game ID, requires SteamGridDB API key)

### Example Usage
A working example for a bare minimum command line is:

```bash
steamtinkerlaunch ansg -ep=/media/B4-1/GOG/Pirates\!/start.sh
```

Here, the game will be added with the title "`start.sh`" to the Steam Library, as no `-an` was provided. The Start Directory (`-sd`) will default to the game directory will be used automatically.

A more in-depth example would be the following:

```
steamtinkerlaunch addnonsteamgame --appname="Cake Mania" --exepath="/home/gaben/games/Cake Mania/HorizonXI-Launcher.exe" --startdir="/home/gaben/games/Cake Mania" --iconpath="/home/gaben/games/Cake Mania/icon.png" --compatibilitytool="default" --hero="/home/gaben/games/Cake Mania/hero.png" --logo="/home/gaben/games/Cake Mania/logo.png" --boxart="/home/gaben/games/Cake Mania/boxart.png" --tenfoot="/home/gaben/games/Cake Mania/tenfoot.png" --copy --auto-artwork -sgid="7258"
```

### Compatibility Tools
If no compatibility tool is provided, then no compatibility tool will be selected for the game when it is added to Steam, even if you have added what might be a Windows program that you would expect to use under Wine. The Steam Client does not set a compatibility tool automatically for Non-Steam Games, therefore SteamTinkerLaunch also does not.

If you try to run a Windows program without setting the compatibility tool, it will attempt to launch it with whatever program your system would default to launching it with. In the case of Windows EXEs, it will try to use your system Wine. This may be desirable in some advanced circumstances!

### EXE Directory Artwork
If the checkbox is enabled on the GUI, or if `--auto-artwork` is passed to the command, SteamTinkerLaunch will look for and prioritise artwork found in the same folder as the game executable. The filenames it looks for are `icon`, `hero`, `logo`, `boxart`, and `tenfoot`, which match the names of the selection boxes on the GUI as well as the internal Steam names. This option **will** respect the Game Artwork Copy method.

This artwork, if found, will take priority over the selected/entered artwork. So if you were to select a logo file, but there is a `logo.png` in the game EXE directory already, the selected one will be ignored in favour of the one in the EXE directory. If the artwork is not found, the selected file will be used.

SteamTinkerLaunch will try to ensure that these files are image files, but will not check whether Steam will accept them. If in doubt, make sure you use standard image formats like `png`, `jpg`, or `gif`.

### Game Artwork
When passing game artwork, any existing files will be preserved and will **not** be overwritten.

When displaying artwork, Steam will prefer JPEG image files over PNG image files (including APNG) for hero/logo/banner/artwork, and ICO files over other icon files. If you are not seeing expected artwork you may want to check the Steam grids folder (can be easily done with `steamtinkerlaunch ogf`) and check which image files are there.

It should also be noted that Steam does not display files other than JPEG and PNG files. They will not be read by the Steam Client if put in the grids folder, and Steam will tell you the file type is invalid if you try to set this manually.

This preference is my own observation during tests, and is not documented by Steam as far as I know, so it is subject to change in the future. In general though, it's best to only have one set of artwork in a consistent format.

### SteamGridDB
*(See also [SteamGridDB wiki page](https://github.com/sonic2kk/steamtinkerlaunch/wiki/SteamGridDB))*

This option takes the [SteamGridDB](https://www.steamgriddb.com/) Game ID and searches for artwork using that. It will download the hero (banner), logo, boxart (vertical grid), and tenfoot (horizontal grid). Each game on SteamGridDB has a Game ID, set by SteamGridDB. This is **NOT** equivalent to the Steam AppID or IDs used on any other platforms. To get this ID, you will need to search for your game on SteamGridDB, and click on the page for your game. The URL will look somtehing like `https://www.steamgriddb.com/game/7258`. The last part of the URL is the Game ID.

You can do a search for the SteamGridDB Game ID using `steamtinkerlaunch sgdbid <title>`, which will return the best match for the name provided. This may not be perfect so you can double-check in the log to see which game name SteamGridDB returned the Game Name for. To get the exact name every time you'll have to search for and select the Game ID from [the SteamGridDB website](https://www.steamgriddb.com/).  

The SteamGridDB configuration options on the Global Menu will also apply to this functionality as well. Therefore if you want grids of a certain category, or certain dimensions, you should configure this on the Global Menu first.

Like with the regular SteamGridDB integration, this has a couple of gotchas that also apply to Non-Steam Games:
- As with any service that downloads from SteamGridDB, some animated image files such as APNG files, can be unbelievably huge, and so take a very long time to download. One such file is a popular grid for "NieR:Automata", which is over 70mb and took 40 minutes to download.
- This option requires a SteamGridDB API key. You will need to create one and set it in the SteamTinkerLaunch global config file. See the SteamGridDB wiki page for information on how to get one and how to supply it to SteamTinkerLaunch.

**NOTE: Providing the Steam AppID will NOT work here!!** Make sure you are providing the **SteamGridDB Game ID**.

## Making Games Available
When a Non-Steam Game is added, you must restart Steam to make the newly added shortcut available.

## Non-Steam Game AppIDs
When adding a shortcut, Non-Steam games are stored in a file called `shortcuts.vdf` (typical path is `~/.local/share/Steam/userdata/<userid>/config/shortcuts.vdf`. This is a binary file.

This file contains information about Non-Steam games (or "Steam Shortcuts"). One field that each entry contains is the AppID. This AppID is stored in hexadecimal, and represents a 32bit little endian signed integer. When writing a shortcut out to this file, you can actually write any AppID you want into the `appid` field!

SteamTinkerLaunch takes advantage of this, and generates an AppID to use based on the entered game name and path. This means the AppID is predictable, so if you remove a shortcut and add it again, and the name and path are *EXACTLY the same*, the AppID should also be the same.

This is how SteamTinkerLaunch is able to calculate the AppID before the shortcuts are written out, and how it is able to set the game artwork when adding a Non-Steam Game on-the-fly.

To see the code for installing Non-Steam Games, check `addNonSteamGame` for the core logic, and `addNonSteamGameGui` for the UI portion of the code. There are also various helper utilities for parsing and writing out to VDF files which you can check out too if you'd like.