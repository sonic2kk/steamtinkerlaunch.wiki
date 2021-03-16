Pressure Vessel is *(currently)* only active when not using a [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).
So if you want to use any of the variables via **stl**, it must be set as [Launch Option](https://github.com/frostworx/steamtinkerlaunch#steam-launch-option) and not as [Steam Compatibility Tool](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Compatibility-Tool).

All Pressure Vessel *(PV)* options are in a separate PressureVessel category and therefore available in the [Category Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Settings-Menu#category-menu).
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
