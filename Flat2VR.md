# [Flat2VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Flat2VR)

By using the [UniversalUE4Unlocker](https://github.com/frostworx/steamtinkerlaunch/wiki/UniversalUE4Unlocker) in combination with [IGCSInjector](https://github.com/frostworx/steamtinkerlaunch/wiki/IGCSInjector)
it is possible to **inject [VR](https://github.com/frostworx/steamtinkerlaunch/wiki/VR) compatibility into several `regular UE4 games`!**

The function can simply be enabled per game with the option `UUUSEVR` in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)

What it does:

- Automatically enable [UniversalUE4Unlocker](https://github.com/frostworx/steamtinkerlaunch/wiki/UniversalUE4Unlocker) and [IGCSInjector](https://github.com/frostworx/steamtinkerlaunch/wiki/IGCSInjector)
- Prepare the [UE4-VR-console-script](https://github.com/frostworx/steamtinkerlaunch/wiki/Flat2VR#UE4-VR-console-script)
- Add the [UE4-VR-console-script](https://github.com/frostworx/steamtinkerlaunch/wiki/Flat2VR#UE4-VR-console-script) to the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu) automatically
- Automatically prepare and execute the [UE4 patch script](https://github.com/frostworx/steamtinkerlaunch/wiki/UniversalUE4Unlocker#UE4-patch-script) 

# UE4-VR-console-script
A VR specific [UE4 console script](https://github.com/frostworx/steamtinkerlaunch/wiki/UniversalUE4Unlocker#UE4-console-script)
to inject VR mode into a game.
A generic template is shipped in `GLOBALMISCDIR` *(a possible game specific template in the same directory would be preferred)*.

`
vr.bEnableHMD 1
vr.bEnableStereo 1
vr.HeadTracking.ResetPosition
`

*(incomplete)* list of *(possibly)* compatible games *(not all games were tested, see game specific notes)*:

- [Astray](https://store.steampowered.com/app/329200/Astray/)
- [Pool_Nation_FX_Lite](https://store.steampowered.com/app/314000/Pool_Nation_FX_Lite/)
- [Mists_of_Aiden](https://store.steampowered.com/app/1239050/Mists_of_Aiden/)
- [The_Sinking_City](https://store.steampowered.com/app/750130/The_Sinking_City/) *(the game accepts the '-vr' command line parameter on its own. Using the injection is helpful anyway for configuring the VR view!)*
- [Spyro_Reignited_Trilogy](https://store.steampowered.com/app/996580/Spyro_Reignited_Trilogy/)
- [ATV_Drift__Tricks](https://store.steampowered.com/app/622020/ATV_Drift__Tricks/)
- [Moto_Racer__4](https://store.steampowered.com/app/417430/Moto_Racer__4/)
- [Gravel](https://store.steampowered.com/app/558260/Gravel/)
- [BIOMUTANT](https://store.steampowered.com/app/597820/BIOMUTANT/) *(the injection can't open the UE4 console in the current version, a different injection I found somewhere can, but doesn't react to UE4 console VR commands - so this might be possible later(?))*
- more?

There are also some games, which shipped `"Engine/Binaries/ThirdParty/OpenVR"`
before and can be reactivated by using an older steam depot using DepotDownloader:

- [observer](https://store.steampowered.com/app/514900/observer/)  *(see [here](https://www.reddit.com/r/virtualreality_linux/comments/ob1ip9/observer_514900_in_vr/))*
- [Dark_Home](https://store.steampowered.com/app/1678090/Dark_Home/) *([old depot](https://steamdb.info/patchnotes/7047777/))*
- [Hatchpunk](https://store.steampowered.com/app/1506640/Hatchpunk/)
  *(`dotnet DepotDownloader.dll -app 1506640 -depot 1506641 -manifest  2972482185570779622 -username XXX -password YYY`)*
  *(injection works and in game vr view is correct - keyboard input didn't react anymore after enabling VR - probably can be resetted with an other ue4 command?)*
- more?

_(as of lack of feedback, I probably won't update above list, but if you read this, you might be interested in the [steam curator 'Can I VR it'](https://store.steampowered.com/curator/34439254-Can-I-VR-it/))_
