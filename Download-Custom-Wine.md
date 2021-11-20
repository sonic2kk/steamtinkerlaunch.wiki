# [Download Custom Wine](https://github.com/frostworx/steamtinkerlaunch/wiki/Download-Custom-Wine)

It is possible to automatically [Download](https://github.com/frostworx/steamtinkerlaunch/wiki/Downloads) and extract a Wine Archive with the Wine Download Requester,
where an Archive can easily be picked from an auto-generated Drop-Down Menu.
The selected archive will be downloaded to `WINEDLDIR` and extracted to the productive directory `WINEEXTDIR`.

The menu is auto-generated, by parsing all `CW_*` *(Custom Wine)* URLs from the [Url Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Url-Config)

Currently "only" the [packages provided by Kron4ek](https://github.com/Kron4ek/Wine-Builds) are used, which already should cover basically everything needed as there are [multiple package variations](https://github.com/Kron4ek/Wine-Builds#available-builds)

![Download-Custom-Wine](https://github.com/frostworx/repo-assets/blob/master/pics/Download-Custom-Wine.jpg)

The Requester can either be opened via [Extra Button](https://github.com/frostworx/steamtinkerlaunch/wiki/Extra-Button) from the [Main Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Main-Menu),
automatically when no Wine version could be determined *(see above)*
or via [Command Line](https://github.com/frostworx/wiki/Command-Line): `steamtinkerlaunch dlwine|dw <url>` *(accepting direct download URL as optional argument)*.
