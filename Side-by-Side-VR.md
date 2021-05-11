# [Side by Side VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR)

**automatically play regular games in side-by-side mode in VR! *(also via [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories))***

SBS-VR (regular games side-by-side in **VR**):
--------------------------------------------

To play games with **built in** side-by-side you just have to set `RUNSBSVR` to 1 (or greater to delay the VR start for `RUNSBSVR` seconds) in the game specific config,
everything else is done (almost) automatically:

- start SteamVR
- start the game (game settings required to enable sbs are not automatically enabled! added a tweakcmd for **Crysis 2** though )
- start [vr-video-player](https://git.dec05eba.com/vr-video-player)
- when exiting the game, vr-video-player wil be closed as well.

There are also two quickstart options to choose from to directly start regular games in SBS mode without any further configuration
by auto-enabling side-by-side with the shader [Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D):

 - `SBSVRVK`: set to 1 as shortcut to enable all required flags for SBSVR with [vkBasalt](https://github.com/frostworx/steamtinkerlaunch/wiki/vkBasalt)
 - `SBSVRRS`: set to 1 as shortcut to enable all required flags for SBSVR with [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade)

*(where Reshade has more features and apparently is more feature complete)*

Before Starting SteamVR **stl** checks if a HMD is present *(using lsusb)*.
If none was found the SBS VR mode is cancelled and if `SBSVRRS` was supposed to start ReShade is disabled as well.
The game starts regularly in pancake mode subsequently.

**stl** goes through several functions to automatically find the current window id
*(and for later use also the game window name, to make starting SBS VR for the game faster)*
This works mostly very good, but some games start own launchers before the actual game.
Then autodetecting the correct window is almost impossible, and the window name has to be set manually as `GAMEWINDOW`.
If autodetecting failed for whatever reason, it is still possible to pick the game window name again, by using the [Tray Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon)

The vr-video-player author was so kind to accept a little patch, to work better with **stl**.
It is possible to live zoom in and out and the zoom state is written into a temporary file, which **stl** picks up.
The value is stored in the internal [SBS Tweak](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks#sbs-tweaks) config (also when changed) and read from there from now on.

To make switching between game- and vr-video-player window easier (with hmd) there is also the option [Toggle Open Windows](https://github.com/frostworx/steamtinkerlaunch/wiki/Toggle-Open-Windows)
So switching between the windows is easily possible with *Alt+Tab*.
It is also enabled by default in the **SBS-VR** [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories) *(ReShadeVR,SBS-VR,vkVR.conf)*

![Cyberpunk 2077 VR category German](https://github.com/frostworx/repo-assets/blob/master/pics/stl-vr-gui.jpg)

