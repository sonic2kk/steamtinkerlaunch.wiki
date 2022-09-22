# [Ubuntu](https://github.com/frostworx/steamtinkerlaunch/wiki/Ubuntu)

# IMPORTANT NOTICE
*(Big thank you to [ShneekyTheLost](https://github.com/ShneekeyTheLost) for reporting this problem in [#595](https://github.com/frostworx/steamtinkerlaunch/issues/595))*

Due to a dependency change upstream, **SteamTinkerLaunch requires Ubuntu 21.04 or later**. Ensure your distribution is up to date, and if your distribution is based on Ubuntu ensure that it is based on Ubuntu 21.04 or later.

SteamTinkerLaunch's GUI is written with the [Yad](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad) toolkit. This toolkit now depends on `glibc` version 2.34 (or later if you're reading this in the future). Unfortunately Ubuntu 20.04 and below do not package an up-to-date version of this dependency, and so SteamTinkerLaunch will only work on Ubuntu 21.04 or later. Distributions based on Ubuntu must be based on Ubuntu 21.04 or later (such as Mint 21).

Please make sure you are using an up-to-date version of Ubuntu or an Ubuntu-based distribution before reporting issues, as we cannot do anything about this newer `glibc` version dependency for Yad.

<hr>

There are numerous ways to install SteamTinkerLaunch on Ubuntu and its derivatives (Pop!_OS, Linux Mint, etc).

## ProtonUp-Qt
As of v2.7.3, [ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt) has support for installing SteamTinkerLaunch. See our [ProtonUp-Qt wiki page](https://github.com/frostworx/steamtinkerlaunch/wiki/ProtonUp-Qt) for details. Keep in mind that you will still have to meet [SteamTinkerLaunch's Hard Dependencies](https://github.com/frostworx/steamtinkerlaunch/wiki/Installation#hard-dependencies)!

## Package Manager
(_[Thanks to /u/RandoMcGuvins for the information](https://www.reddit.com/r/SteamTinkerLaunch/comments/wkyqv1/comment/ijtp15f/?utm_source=reddit&utm_medium=web2x&context=3)_)

SteamTinkerLaunch is available via the [Pacstall](https://github.com/pacstall/pacstall) package manager for [Ubuntu](https://pacstall.dev/packages/steamtinkerlaunch-git). It will install all of SteamTinkerLaunch's [Hard Dependencies](https://github.com/frostworx/steamtinkerlaunch/wiki/Installation#hard-dependencies) including an up-to-date Yad version as well.

## Manual Install instructions for Ubuntu and Ubuntu-based distros (Pop!_OS, Linux Mint, etc):
Installing SteamTinkerLaunch manually can be quite an involved process. It is recommend to use one of the above methods of installation to follow for cleaner installation, updating and uninstallation!

1. Install dependencies: `sudo apt install -y git make gawk xdotool` (see [Hard Dependencies section](https://github.com/frostworx/steamtinkerlaunch/wiki/Installation#hard-dependencies) of the Installation wiki for a full list of required dependencies) 
2. Install yad systemwide(as described [here](https://github.com/v1cont/yad/issues/180)):  
**Optionally** steamtinkerlaunch can use a [custom binary](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#custom-yad) or an [appimage](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#appimage), refer to the linked wiki pages for install instructions(and skip step 2).  
2.1: Clone yad repo: `git clone https://github.com/v1cont/yad.git yad-dialog-code`  
2.2: `cd yad-dialog-code`  
2.3: Generate build scripts: `autoreconf -ivf && intltoolize`  
2.4: Compile and install yad: `sudo ./configure && sudo make && sudo make install`    
3. Clone steamtinkerlaunch repo: `git clone https://github.com/frostworx/steamtinkerlaunch.git`
4. `cd steamtinkerlaunch`  
5. Compile and install steamtinkerlaunch: `sudo make install`
6. Run `mkdir ~/.config/steamtinkerlaunch ~/.config/steamtinkerlaunch/lang` 
7. From inside the `steamtinkerlaunch` directory in the command line, run `cd lang` 
8. From here, run `ls -l` to list all the files in this directory. This will list all the languages that SteamTinkerLaunch is available in.
9. Look for the name of the language you want to use SteamTinkerLaunch in, or English if your language is not available.
10. Run `cp your_lang_file.txt ~/.config/steamtinkerlaunch/lang`, replacing `your_lang_file.txt` with the name of the actual file.
12. Run `./steamtinkerlaunch` to configure SteamTinkerLaunch for the first time. This will properly create all of the configuration files at `~/.config/steamtinkerlaunch`.
13. Run `steamtinkerlaunch compat add` to add SteamTinkerLaunch as a compatibility tool
14. Restart Steam if it is open for SteamTinkerLaunch to be made available within Steam. 
15. Update icons: `gtk-update-icon-cache`

last updated 17.September.2022
