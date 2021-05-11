# [Custom Proton Autoupdate](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Proton-Autoupdate)

Optionally Enable version bumps of Custom Proton version per game

**stl** can optionally check if a newer version of the currently *(per game)* configured custom *(only!)* proton exists
and automatically reacts depending on the user configuration.

The variable `PROTONCHECK` can be set per game to one of the following:
- `disabled`              : the whole check is skipped
- `ask_before_menu`       : call checkProtonBump only when the settings menu is opened and open a [Custom Proton Autoupdate Requester](#Custom-Proton-Autoupdate-Requester)
- `ask_before_game`       : call the function only before the game is launched and open a [Custom Proton Autoupdate Requester](#Custom-Proton-Autoupdate-Requester)
- `auto_download`         : automatically download and extract  but don't replace the currently used custom proton version
- `auto_download_and_use` : automatically download, extract and replace the active custom proton version of the current game
- `only_notify`           : only pop up notifier

##### Custom Proton Autoupdate Requester
If a newer minor version for the currently used custom Proton is available and 
`PROTONCHECK` is either `ask_before_menu` or `ask_before_game` (see [Custom Proton Autoupdate](#Custom-Proton-Autoupdate)
a Requester will pop up, giving the option to either
- skip the update
- only download and extract the new custom proton version
- download, extract and immediately use the new custom proton version for the current game
