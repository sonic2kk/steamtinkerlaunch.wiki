# [OpenVR-FSR](https://github.com/frostworx/steamtinkerlaunch/wiki/OpenVR-FSR)

[openvr_fs](https://github.com/fholger/openvr_fsr) implements the [FidelityFX SuperResolution (FSR)](https://github.com/frostworx/steamtinkerlaunch/wiki/FSR)
into OpenVR.

It does not have a final release yet, so  **stl** does not support automatic download is not *(yet)*.
So for enabling it in **stl** it needs to be downloaded and extracted manually.
The extracted files

- `openvr_api.dll`
- `openvr_mod.cfg`

are expected in
`~/.config/stl/downloads/openvr_fsr/`

If enabling the config option `USEOPENVRFSR`, **stl** automates the [openvr_fsr installation-instructions](https://github.com/fholger/openvr_fsr#installation-instructions)
in case it finds a `openvr_api.dll` somewhere in the game dir.
If the installation succeeded, the `openvr_mod.cfg` file will be added automatically to the [Editor Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Editor-Menu)
for further [configuration](https://github.com/fholger/openvr_fsr#configuration).
**stl** also creates a `openvr_fsr-stl-enabled.txt` in the game directory, which will be used to revert the openvr_fsr installation and recover the original `openvr_api.dll`

and OpenVR-FSR can also be simply enabled by dragging the corresponding game into the `OpenVR-FSR` [Steam Category](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Categories)
