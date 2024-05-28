# [Yad](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad)

*(Yad Project Page: [Yad](https://github.com/v1cont/yad))*

All GUI elements in steamtinkerlaunch use yad _(>=7.2)_

Several distributions don't have an up2date yad package and/or a yad package maintainer *(f.e. debian/ubuntu/mint flavours)*.
If this applies for your distribution you have following options to fix this:
- _(find or be a maintainer for yad for your distribution)_
- [compile](#Compile-Yad) from source
- use a [custom Yad](#Custom-Yad)
- use [exodus](https://github.com/intoli/exodus) to generate a "portable" yad bundle from an other distro which has yad

_(for further yad related information [this old discussion[https://github.com/frostworx/steamtinkerlaunch/issues/98] might be interesting)_

# Compile Yad
Compiling yad from source is not that hard.
Simply follow the upstream instructions oin the [yad project page](https://github.com/v1cont/yad#building-git-version)

# Custom Yad
**steamtinkerlaunch** has an option to directly define a yad binary from command line
which makes a global/system wide yad installation no longer a hard dependency _(won't change the Arch `PKGBUILD` though)_

Valid parameters for `<YAD>` in `steamtinkerlaunch yad <YAD>` are:
- an absolute path to custom binary _(f.e `steamtinkerlaunch yad /path/to/custom/yad`)_
- `conty` _(so simply `steamtinkerlaunch yad conty`_) .If not found the latest [Conty](https://github.com/frostworx/steamtinkerlaunch/wiki/Conty) release will be downloaded automatically and a yad symlink pointing to it will be defined as yad  **huge download**
- `ai` or `appimage` _(so simply `steamtinkerlaunch yad ai` or `steamtinkerlaunch yad appimage`)_ (see [AppImage](#AppImage))

**The yad (10.90 (GTK+ 3.24.30)) appimage was built on Arch Linux using https://github.com/kadogo/easy-builder _(the author initially contributed the first yad appimage used in steamtinkerlaunch)_
The built yad has built-in support for WebKit, so the appimage is pretty big.
I won't be able to support and/or maintain custom appimages, so you're welcome to help here!**
  
## AppImage
The `ai` or `appimage` command line option accepts multiple options:

`steamtinkerlaunch yad ai` 	 								→ **current default AppImage is downloaded/used from [here](https://github.com/sonic2kk/steamtinkerlaunch-tweaks/tags)** (built using GitHub CI)
`steamtinkerlaunch yad ai /path/to/a/local/yad-appimage`  	→ **sets the absolute path as `yad` command**
`steamtinkerlaunch yad ai http/s/url`						→ **multiple options:**
  - valid URL
    - the URL ends with AppImage → the filename will be used from the URL
    - the URL does not end with AppImage → the filename will be created from `Yad-$(date +%Y%m%d)-x86_64.AppImage`
  - invalid URL → **the failed download won't be accepted, leaving currently set `yad` command untouched**

`steamtinkerlaunch yad ai /path/to/an/unusable/file`  		→ **ignored, leaving currently set `yad` command untouched**
`steamtinkerlaunch yad ai /invalid/absolute/path` 			→ **skipped and current default AppImage is downloaded/used**


- the default destination directory for downloads is `~/config/steamtinkerlaunch/downloads/yadappimage/`
- the default AppImage download is sha512sum checked
