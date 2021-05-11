# [Custom Yad](https://github.com/frostworx/steamtinkerlaunch/wiki/Custom-Yad)

*(Yad Project Page: [Yad](https://github.com/v1cont/yad))*

All GUI elements in stl use yad _(>=7.2)_

As several distributions don't have a up2date yad packages and/or a yad package maintainer *(f.e. debian/ubuntu/mint flavours)*, 
stl also has an option to directly define a yad binary from command line
which makes a global/system wide yad installation no longer a hard dependency _(won't change the Arch `PKGBUILD` though)_

Valid parameters for `<YAD>` in `stl yad <YAD>` are:
- an absolute path to custom binary _(f.e `stl yad /path/to/custom/yad`)_
- `conty` _(so simply `stl yad conty` - if not found the latest [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty) release will be downloaded automatically and a yad symlink pointing to it will be defined as yad)_  **huge download**
- `ai` or `appimage` _(so simply `stl yad ai` or `stl yad appimage` - if not found @kadogos appimage from [here](https://github.com/frostworx/steamtinkerlaunch/issues/119#issuecomment-717888312) will be downloaded and defined as yad binary automatically)_ **small download**

If you have no own custom yad binary, and not planning to use [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty) as 32bit container, probably simply using `stl yad ai` is the best option, although the used yad version is *(currently)* not up to date _(7.3)_
