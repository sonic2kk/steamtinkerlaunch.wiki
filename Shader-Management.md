# [Shader-Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management)

**steamtinkerlaunch** has a built in shader management with the following features:
- [Shader Repos](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Repositories): (De-)select Shader repositories

- Shader Selection Menu
  - all available Shaders , which are not inside a blocked repo *(see [Shader Repos](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Repositories))* are automatically listed
  - all Shaders already installed in the current game directory are checked
  - all checked Shaders will be installed into the current game directory
  - all unchecked Shaders will be removed from the current game directory
  - all installed Shaders which belong to a blocked repo *(see [Shader Repos](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Repositories))* are removed automatically
  - The Shader Selection Menu can be started
    - via [Command Line](https://github.com/frostworx/steamtinkerlaunch/wiki/Command-Line) _(with any directory as destination path)_
    - directly from the [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) from the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu)
    - automatically before game start
    - via [Tray-Icon](https://github.com/frostworx/steamtinkerlaunch#Tray-Icon) _(so Shaders could be installed while the game is already running)_
- for games with launchers not being in the same path as the actual game exe the destination path can be overridden _(used for both Shaders and [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade))_
- added ShaderMenu Steam Category which installs [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) into the game directory and opens the Shader Selection Menu
- additional files required by installed Shaders (f.e. textures) are automatically installed as well into the game directory

![shader dialog](https://github.com/frostworx/repo-assets/blob/master/pics/shader-dialog.jpg)
