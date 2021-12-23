# [DLSS](https://github.com/frostworx/steamtinkerlaunch/wiki/DLSS)

By enabling `USEDLSS` in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)/[Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config)
or by simply putting the game into the "DLSS" [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
all options required for DLSS are enabled automatically.

- the bundled `/usr/share/steamtinkerlaunch/misc/dxvk-no-nvapiHack.conf`, which sets `dxgi.nvapiHack = False`
  is loaded automatically by DXVK, by pointing the `DXVK_CONFIG_FILE` to it
- sets `PROTON_ENABLE_NVAPI=1`
- sets `PROTON_HIDE_NVIDIA_GPU=0`

Also check [Raytracing](https://github.com/frostworx/steamtinkerlaunch/wiki/Raytracing) _(works on Nvidia and AMD)_

