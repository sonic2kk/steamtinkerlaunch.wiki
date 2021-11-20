# [PressureVessel](https://github.com/frostworx/steamtinkerlaunch/wiki/Pressure-Vessel)

Pressure Vessel is *(currently)* only active when not using a [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).
So if you want to use any of the variables via **steamtinkerlaunch**, it must be set as [Steam Launch Option](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Launch-Option) and not as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).

*(Currently)* Only one of the available options can be used *(until there are enough to know which can be combined)* in order of below appearance *(first wins)*

- `PRESSURE_VESSEL_VERBOSE`
  With `STL_PV_VERBOSE` enabled, the PV variable `PRESSURE_VESSEL_VERBOSE` enabled and the output is written to `"$STLPVLOGDIR/pressure-vessel-${AID}.log"`

- `PRESSURE_VESSEL_SHELL`
  With `STL_PV_SHELL` enabled, the PV variable `PRESSURE_VESSEL_SHELL` is set to `STL_PV_SHELL`
  can be
  - none  *(disabled - `PRESSURE_VESSEL_SHELL` won't be even set)*
  - after *(shell starts after the game)*
  - fail  *(shell starts only after the game crashed)*
  - instead *(shell starts and game start is skipped)*

- `PRESSURE_VESSEL_TERMINAL`
  With `STL_PV_TERMINAL` enabled, the PV variable `PRESSURE_VESSEL_TERMINAL` is set to `STL_PV_TERMINAL`

*(I personally don't care about Pressure Vessel (yet?), but feel free to open an issue if you're missing a cool feature)*
