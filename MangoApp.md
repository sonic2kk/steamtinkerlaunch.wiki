# [MangoApp](https://github.com/frostworx/steamtinkerlaunch/wiki/MangoApp)

*(Project Page: [MangoHud](https://github.com/flightlessmango/MangoHud))*
According to flightlessmango [here](https://github.com/flightlessmango/MangoHud/issues/625#issuecomment-961378077)

"Mangoapp is a transparent background opengl application with a built in mangohud. It's designed to be run inside a gamescope instance which will display mangoapp ontop of gamescopes output. It also takes frame information from gamescope. The purpose of this is to "easily" make mangohud compatible with any application, or at least any application that gamescope can run. This solves issues with some OpenGL games and certain ports that have stdc++ issues as it's no longer directly injected into the game..."
__________________________
Some neat things it can currently that couldn't be done with mangohud are
* Display the current gamescope upscale method (For now only FSR)
* Display the current gamescope sharpen level


There are a few undocumented parameters that you can use with mangoapp here are some of them (taken from [here](https://github.com/flightlessmango/MangoHud/blob/32cd4855689b1e908186a93471f1ce8c2f023528/src/hud_elements.h#L36=))

* `fsr` to show fsr status and sharpness
* `hide_fsr_sharpness` to hide sharpness

__________________
**NOTE**:

steamtinkerlaunch will automatically enable gamescope and disable mangohud behind the scenes when toggling this.

Also some options that work on mangohud may not work here as it may no longer be possible/needed as mangohud is no longer injected into the game 
