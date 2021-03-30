The Settings Menu consists of multiple separate submenus, where most can be reached via [Selection Menu](#Selection-Menu).
Tooltips give a basic description for every entry in all submenus.
When **stl** was launched "standalone" via [Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line) the corresponding game will be started using the steam `-applaunch` parameter.

#### Selection Menu
The central menu is the Selection Menu
from where all other submenus can be reached directly or indirectly.
*(Currently)* it has the following options:

- **Exit** - Exit the program. If started from Steam game launch will be canceled as well
- **GUI SETS** - Opens the submenu [Gui Settings Menu](#Gui-Settings-Menu) for several Gui related Settings 
- **CATEGORY** - Opens the dropdown [Category Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#category-menu)
- **GAME MENU** - Opens the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu)
- **DEFAULT** - Opens the [Default Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#default-menu)
- **GLOBAL** - Opens the 1st part of the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu)
- **GLOBAL** - Opens the 2nd part of the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu)
- **FAVORITES** - Opens the [Favorites Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-menu)
- **EDITOR** - Opens the [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog)
- **PLAY** - Starts the current game

![gui selection](https://github.com/frostworx/repo-assets/blob/master/pics/gui-selection.jpg)

#### Gui Settings Menu
 - **BACK** - Go back to previous menu
 - **FAVORITES SELECTION** - Opens the [Favorites Selection](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-selection) where the [Favorites Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-menu) entries can be selected
 - **BLOCK CATEGORIES** - Opens the [Block Categories Selection](#Block-Categories-Selection) where whole Categories can be disabled
 - **SORT CATEGORIES** -see [Sort Categories](#Sort-Categories)
 - **GUI OPTIONS** - Opens the [GUI Options](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#GUI-Options)
 - **EXTRA BUTTONS** - Opens the [Extra Buttons Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#Extra-Buttons)

![gui settings](https://github.com/frostworx/repo-assets/blob/master/pics/gui-settings.jpg)

#### Category Menu
A small dropdown Menu where a Sub Category Menu to open can be selected.
The Menus are all auto-generated from the code.
![category selection](https://github.com/frostworx/repo-assets/blob/master/pics/category-selection.jpg)

The [GUI Options](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#GUI-Options) option from the [Gui Settings Menu](#Gui-Settings-Menu) is simply one of those Menus.

##### GUI Options
An auto-generated Menu which offers all GUI related configuration options.

![gui menu](https://github.com/frostworx/repo-assets/blob/master/pics/gui-menu.jpg)

#### Game Menu
The Game Menu is the Menu for the selected game *(either started from steam or via [Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line)/last started one)*
All options in here are stored in the [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config).

#### Default Menu
In the Default Menu the template [Default Config](#Default-Config) for all newly created gameconfigs
for the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) can be configured.

#### Global Menu
Here are all global configurations which are valid for all games. As these are pretty many Menu is split into two parts.

#### Favorites Menu
This is the user customizable Favorites Menu, which shows only the entries the user is interested in.
It can be opened 
- as [Start Menu](https://github.com/frostworx/steamtinkerlaunch#start-menu) for the wait requester
- via 
- via [Selection Menu](#Selection-Menu)

![favorites menu](https://github.com/frostworx/repo-assets/blob/master/pics/favorites-menu.jpg)

It can be configured with the [Favorites Selection](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-selection), which is opened automatically with a basic preset if nothing was selected yet.
 
##### Favorites Selection
Here the [Favorites Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-menu) entries can be selected.
Every available Menu option can be selected via checkbox and is listed with description, tooltip and variablename.
This Menu optionally also shows up, when the [Favorites Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#favorites-menu) is opened and no custom [Favorites Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#favorites-config) exists (yet).
For a quickstart, when started for the first time some entries are preselected. 

![favorites selection](https://github.com/frostworx/repo-assets/blob/master/pics/favorites-selection.jpg)
 
#### Block Categories Selection
Here categories can be selected via checkbox, which should not show up in the Settings Menus at all.

![block selection](https://github.com/frostworx/repo-assets/blob/master/pics/block-selection.jpg)

#### Sort Categories
An optionally preconfigured "menusort.conf" is opened with the [Editor](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor) where the default category sort order can be configured.
Duplicate entries will be removed automatically.

#### Extra Buttons
A little Menu with some functions behind buttons, which do not find good into other locations.
*(you have to export lots of variables and functions for 'vertical buttons' in yad, therefore this solution)*
Currently only constist of

- **BACK** - Go back to previous menu
- **DOWNLOAD CUSTOM PROTON** - Opens the [Download Custom Proton](https://github.com/frostworx/steamtinkerlaunch/wiki/Proton-Selection#download-custom-proton) Menu
- **DOWNLOAD WINE** - Opens the [Wine Download](https://github.com/frostworx/steamtinkerlaunch/wiki/Wine-Support#wine-download) Menu
- **UPDATE SHADERS** - Opens the [Shader Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management) for the current game

![extra buttons](https://github.com/frostworx/repo-assets/blob/master/pics/extra-buttons.jpg)

#### Editor Dialog
A little file selection requester allowing to choose which config files to open with the [Editor](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor).
The [Editor Dialog](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#editor-dialog) can be opened either via [Settings Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu) or [via Command Line](https://github.com/frostworx/steamtinkerlaunch#command-line).
Alternatively
- the selected files can be hidden from the Editor Dialog *(a hide file is created which is listed then as well)*
- the selected files can be removed (with confirmation requester)
- the directory of the first selected file can be opened with the system file manager using xdg-open
 
#### Gui Window Size
When `SAVESETSIZE` is enabled in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#global-config) *(f.e. via [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu))* *(by default it is)* resolution changes of every **stl** window are automatically saved
when the corresponding window is closed. This function requires xwininfo to work.
The config file is either used globally or per game, depending on the configuration - see [Gui Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#Gui-Config)

If you prefer window decoration to resize windows, you can enable it in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#global-menu) or directly in the [Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#global-config)
*(else hold Left-Alt while resizing the window while holding the right mouse button)*.
