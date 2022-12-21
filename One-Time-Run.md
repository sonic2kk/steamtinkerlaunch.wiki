# [One Time Run](https://github.com/frostworx/steamtinkerlaunch/wiki/One-Time-Run)
## Overview
Using the One-Time-Run [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) in the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu) it is possible to select and run a custom executable inside the current game's [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) with a selected version of Proton. There may be a few advantage to running a custom command specifically in the current game's prefix but usually this is not strictly necessary, One-Time Run just provides an easy interface to run an executable once with a pre-defined prefix and Proton version.

A good use-case for One-Time Run would be game patch installers such as [Resident Evil 4 HD](https://www.re4hd.com/) or the [Committee of Zero STEINS;GATE patch](https://github.com/CommitteeOfZero/sghd-patch).

At present, One-Time Run only supports running executables through Proton/Wine. Support for native Linux executables, scripts, AppImages, etc is planned for a future release to match the functionality of the custom command option. It is also planned to allow prepending arguments to a custom command instead of only allowing them to be added to the end of a custom command. In the meantime, contributions would be welcome for this! 

![One-Time Run Example](https://user-images.githubusercontent.com/7917345/209016906-a89c7ba5-4b67-454a-a7e6-7e9a69dc10d2.png)

Note: If you would like to permanently set a custom command to run as opposed to a one-off command, please see the [Custom Command](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Program) option and the [Custom User Start/Stop scripts](https://github.com/frostworx/steamtinkerlaunch/wiki/Start-Stop-Scripts) to start custom scripts when game starts/ends.

## Features
### Menu Options
One-Time run allows you to define a few options for your custom executable:
- **One-Time Proton Version** - A dropdown to select the version of Proton to execute the executable with
- **One-Time Command** - The actual executable to run, this will open a file picker where you can browse to the file (hint: GTK dialogs use Ctrl+L to let you enter a custom path)
- **Arguments** - A list of arguments to *suffix* an executable with
- **Working Directory** - The path for the current working directory for the script. Will be ignored if left blank **or** if Use Custom Executable Directory as Working Directory is checked
- **Use Custom Executable Directory as Working Directory** - Some tools (e.g., Committee of Zero's STEINS;GATE patch) are required to be ran from the same directory as the executable to find various files. Will take priority over the script's Working Directory, and if a working directory is not set the script will be executed from the same folder as the `steamtinkerlaunch` script's execution location.
- **Save** - Remember the configured options for later, useful if a tool or patch is required to be launched regularly

If a custom working directory is selected with either option to modify it, the command will run in a subshell. This should not cause issues but if you know of problems that could be caused with some applications by doing this, feel free to open an issue.

### One-Time Winecfg / Winetricks
One-Time Run also has two extra buttons: **Run Winecfg** and **Run Winetricks**. These will run Winecfg and Winetricks respectively in the current game's prefix.

Winecfg and Winetricks will use the game's Proton version and **not** the version set in the One-Time Proton dropdown due to a limitation of Yad where this version cannot be fetched when the button is pressed. However, this should rarely be an issue, and can be worked around by changing the game's Proton version in the Game Menu.

Winetricks will run either the system-wide Winetricks if installed, or it will fetch Winetricks from source and run that if it is not already installed on your system. This will use "native" Winetricks and show an actual Winetricks menu as opposed to the SteamTinkerLaunch Winetricks menu. 

## Disclaimer
Please note that as with all custom programs you can launch with SteamTinkerLaunch, you are doing so at your own risk. Also, SteamTinkerLaunch **does not guarantee compatibility** with your third-party tools. If a program needs some tweaking to work, SteamTinkerLaunch will not apply it automatically for you.