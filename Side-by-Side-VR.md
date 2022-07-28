# [Side by Side VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR)

**automatically play regular games in side-by-side mode in VR! *(also via [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections))***

SBS-VR (regular games side-by-side in **VR**):
--------------------------------------------

To play games with **built in** side-by-side you just have to set `RUNSBSVR` to 1 (or greater to delay the VR start for `RUNSBSVR` seconds) in the game specific config,
everything else is done (almost) automatically:

- start SteamVR
- start the game (game settings required to enable sbs are not automatically enabled! added a tweakcmd for **Crysis 2** though )
- start [vr-video-player](https://git.dec05eba.com/vr-video-player)
- when exiting the game, vr-video-player wil be closed as well.

# Games with built-in Stereo3D support

The following games *(SteamAppid order)* with **built in** side-by-side mode are tested and working great in Stereoscopic3D under Linux *(using the steamtinkerlaunch tweaks)*:

* [Trine Enchanted Edition](https://store.steampowered.com/app/35700)
* [Trine 2: Complete Story](https://store.steampowered.com/app/35720)
* [Sonic Generations Collection](https://store.steampowered.com/app/71340)
* [Crysis 2 - Maximum Edition](https://store.steampowered.com/app/108800)
* [Doom 3: BFG Edition](https://store.steampowered.com/app/208200)
* [Trine 3: The Artifacts of Power](https://store.steampowered.com/app/319910)
* [Deus Ex Mankind Divided](https://store.steampowered.com/app/337000) *(iirc this kind of worked as well with built-in Stereo§d, but was distorted, might be worth a re-check)*
* [Rise of the Tomb Raider](https://store.steampowered.com/app/391220)
* [Shadwen](https://store.steampowered.com/app/425210)
* [Super Night Riders](https://store.steampowered.com/app/444000)	**(game has native linux binary with Stereo3D support!)**
* [Light Fairytale Episode 1](https://store.steampowered.com/app/539330)	**(game has native linux binary with Stereo3D support!)**
* [Shadow of the Tomb Raider: Definitive Edition](https://store.steampowered.com/app/750920)
* [Crysis 3](https://store.steampowered.com/app/1282690)

Those games have **built in** side-by-side mode as well, but I didn't test them under Linux _(thanks @bo3b for suggesting them)_
* [Avatar](https://steamdb.info/app/33280/) _(removed from steam, so url points to steamdb.info )_
* [Elite Dangerous](https://store.steampowered.com/app/359320) _(also has native VR mode)_


Tweaks for above games are stored in the [system-wide](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Systemwide-Configuration) *(`GLOBALSBSTWEAKS`)*
own ones are storeds in the [User Configurations](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#User-Configuration) *(`SBSTWEAKDIR`)*


# Playing games in Stereo3D using [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) and [Depth3D shader](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D)

There are also a quickstart option `SBSVRRS` to directly start regular games in SBS mode without any further configuration
by auto-enabling side-by-side with the shader [Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D):
set to 1 as shortcut to enable all required flags for SBSVR with [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade)

# Playing games in Stereo3D using [Geo11](https://github.com/frostworx/steamtinkerlaunch/wiki/Geo11)

Alternatively it is possible to enable `SBSVRGEOELF` _(also in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu))_,
which automatically enables `USEGEOELF` and directly starts it in [Side by Side VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR)
`SBSVRGEOELF` can also be enabled by dropping the game into the `Geo11-VR` [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections)

Before Starting SteamVR **steamtinkerlaunch** checks if a HMD is present *(using lsusb)*.
If none was found the SBS VR mode is cancelled and if `SBSVRRS` was supposed to start ReShade is disabled as well.
The game starts regularly in pancake mode subsequently.

**steamtinkerlaunch** goes through several functions to automatically find the current window id
*(and for later use also the game window name, to make starting SBS VR for the game faster)*
This works mostly very good, but some games start own launchers before the actual game.
Then autodetecting the correct window is almost impossible, and the window name has to be set manually as `GAMEWINDOW`.
If autodetecting failed for whatever reason, it is still possible to pick the game window name again, by using the [Tray Icon](https://github.com/frostworx/steamtinkerlaunch/wiki/Tray-Icon)

The vr-video-player author was so kind to accept a little patch, to work better with **steamtinkerlaunch**.
It is possible to live zoom in and out and the zoom state is written into a temporary file, which **steamtinkerlaunch** picks up.
The value is stored in the internal [SBS Tweak](https://github.com/frostworx/steamtinkerlaunch/wiki/Tweaks#sbs-tweaks) config (also when changed) and read from there from now on.

To make switching between game- and vr-video-player window easier (with hmd) there is also the option [Toggle Open Windows](https://github.com/frostworx/steamtinkerlaunch/wiki/Toggle-Open-Windows)
So switching between the windows is easily possible with *Alt+Tab*.
It is also enabled by default in the **SBS-VR** [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections) *(ReShadeVR,SBS-VR,vkVR.conf)*

![Cyberpunk 2077 VR category German](https://github.com/frostworx/repo-assets/blob/master/pics/stl-vr-gui.jpg)

# other implementations which hopefully do work one day using Linux/Proton:
* [Helix Vision](https://steamcommunity.com/app/1127310) **[current problem](https://steamcommunity.com/app/1127310/discussions/0/3106889614412452696/?ctp=3#c3105766884434054003)**
* [Vk3DVision](http://3dsurroundgaming.com/Vk3DVision.html), [Vk3DVision github](https://github.com/helifax/Vk3DVision-Public) *(no sourcecode yet)*, [main support thread](https://www.mtbs3d.com/phpbb/viewtopic.php?f=105&t=25068):
In my latest attempts, it was at least possible to start Vk3DVision via steamtinkerlaunch before the game (Detroit) and the game started as well. this didn't work [before](https://www.mtbs3d.com/phpbb/viewtopic.php?p=173623#p173623)
When creating the directory "ProgramData/Vk3DVision" in the [Wineprefix](https://github.com/frostworx/steamtinkerlaunch/wiki/Wineprefix) manually, Vk3DVision also extract all its self-containing data correctly into it and applies required registry entries.
Haven't tried any further so far, but maybe it is possible to inject the dlls or the vulkan Implicit Layer Vk3DVision64.json on a different way(?)





