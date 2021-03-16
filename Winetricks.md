[Winetricks](https://wiki.winehq.org/Winetricks)
*(in [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#game-menu) and [Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Locations#game-config))*
GUI:
Set `RUN_WINETRICKS` to 1 to start winetricks gui before game launch

Silent winetricks installation:
- `WINETRICKSPAKS`: install all packages in WINETRICKSPAKS silently with winetricks

Set `DLWINETRICKS` to 1 download/and automatically update winetricks instead of using/depending on the system wide installation

dotnet installation might be problematic because of this [wine bug](https://bugs.winehq.org/show_bug.cgi?id=49897)
**stl** opens a *(non-blocking)* warn requester if a incompatible wine version was found until the bug is fixed.
