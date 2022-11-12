# [Hedge Mod Manager](https://github.com/sonic2kk/steamtinkerlaunch/wiki/Hedge-Mod-Manager)

*(Project Page: [Hedge Mod Manager](https://github.com/thesupersonic16/HedgeModManager))*

Hedge Mod Manager is an open-source Modern Sonic mod manager. While it only officially supports Windows, it does have partial support and fixes in place for Linux users, and upstream is friendly to Linux users. There are some hurdles that a user would normally have to jump through to get it running on Linux however. Not only does it normally require several Winetricks, but the 64bit games it supports require `dotnet48` to run correctly with mods.

## Features
To help mitigate this and make a seamless installation process, SteamTinkerLaunch has **comprehensive built-in support for Hedge Mod Manager** with the following features:
- Automatic downloading and installation of Hedge Mod Manager into a dedicated Wine prefix, including all the needed Winetricks for it to run (`dotnet48 d3dx9 vcrun2019 d3dcompiler_47`)
- Automatic installation of `dotnet48` for each detected 64bit game that Hedge Mod Manager supports
- Automatic removal of Steam registry keys that can prevent Hedge Mod Manager from finding games
- Option to choose the latest stable or nightly release of Hedge Mod Manager in the Global Menu
- Automatic updates for both the latest stable and nightly builds of Hedge Mod Manager
- Automatic installation of any Winetricks needed to improve game compatibility, currently:
  - **Sonic Generations**
    - `d3dcompiler_47` to support the [Direct3D 11 mod](https://gamebanana.com/mods/407367)
- Option to choose the Wine prefix and Proton version to run Hedge Mod Manager with, should you want to use a different version

If there are other mods for Hedge Mod Manager games that require specific Winetricks to work, please open an issue with some details and it may be added if it does not conflict with any other mods!

## Installation
To install Hedge Mod Manager with SteamTinkerLaunch, ensure you are using SteamTinkerLaunch `v11.12.20221112-5` or later. Then from the command line, run `steamtinkerlaunch hmm start`. This will automatically download, install and configure the latest stable Hedge Mod Manager and any currently installed games that require Winetricks. Once installed, Hedge Mod Manager will open up and you will be ready to mod your games.

The installation process should be fully automatic or close to it. Some users may encounter a situation where they get a run32dll dialog box saying something along the lines of "The program could not be started. Would you like to view more information?" - This warning can be safely ignored by pressing "No" or pressing the close button on the window. However, if you encounter these dialogs, they **will** pause installation until they are closed, so be mindful of that. In testing, this does not happen on Steam Deck, but may happen on other systems.

If you want to use a nightly release of Hedge Mod Manager, open the SteamTinkerLaunch Global menu and select the nightly release channel from the dropdown under the Hedge Mod Manager options.

## Usage
When you want to use Hedge Mod Manager, you can simply run `steamtinkerlaunch hmm start`. This will 

## Caveats
There are a few very minor caveats that you may want to be aware of when using Hedge Mod Manager with SteamTinkerLaunch.
- On KDE Plasma 5.23.5 and older (including SteamOS 3.3 and older), Hedge Mod Manager will crash if opened on or dragged onto a display that is not the Primary display. This should be fixed in Plasma 5.24 and newer.
- When starting a 64bit Hedge Mod Manager game after running Hedge Mod Manager, a "run32dll" dialog box may appear claiming "the application could not be started because of an error." This message is safe to ignore and you can press the "No" or the "X" button, and your game will start as normal.
  - This may not affect all users on all systems, but it's harmless if you do encounter it.
  - If there is a way to fix this, please either open an issue or submit a pull request!
- On Steam Deck, sometimes the mod loader has to be uninstalled and reinstalled. Hedge Mod Manager has a built-in button for this is under the Settings tab.
- On some systems, the font may not look as smooth as it does on Windows or other Linux installs. No known workarounds yet and it seems to happen inconsistently.
- Due to the way SteamTinkerLaunch works, automatic configuration of non-Steam releases of Sonic games are **not** supported. You should still be able to configure these games manually with the same Hedge Mod Manager installation and SteamTinkerLaunch by manually adding it as a Non-Steam Game and by installing any needed Winetricks with SteamTinkerLaunch, and by manually setting up the path to let Hedge Mod Manager find your game.
  - Please note that you will get very little support with Non-Steam releases of supported Hedge Mod Manager games as they are up to the user to configure themselves.
  - SteamTinkerLaunch and upstream Hedge Mod Manager will **only support legal copies of games**.

## Special Thanks
Huge thanks to the Hedge Mod Manager team for their support during the development of this feature, and for permission to include Hedge Mod Manager support in SteamTinkerLaunch.