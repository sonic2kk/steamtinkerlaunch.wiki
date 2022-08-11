# [Ubuntu](https://github.com/frostworx/steamtinkerlaunch/wiki/Ubuntu)

/u/RandoMcGuvins:

**Available via [pacstall](https://github.com/pacstall/pacstall) for [ubuntu](https://pacstall.dev/packages/steamtinkerlaunch-git). It does the latest yad as well.**

_([via reddit](https://www.reddit.com/r/SteamTinkerLaunch/comments/wkyqv1/comment/ijtp15f/?utm_source=reddit&utm_medium=web2x&context=3))_


### manual Install instructions for Ubuntu and Ubuntu-based distros(Pop!_OS, Linux Mint...):  
1. Install dependencies: `sudo apt install -y git make gawk xdotool`
2. Install yad systemwide(as described [here](https://github.com/v1cont/yad/issues/180)):  
**Optionally** steamtinkerlaunch can use a [custom binary](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#custom-yad) or an [appimage](https://github.com/frostworx/steamtinkerlaunch/wiki/Yad#appimage), refer to the linked wiki pages for install instructions(and skip step 2).  
2.1: Clone yad repo: `git clone https://github.com/v1cont/yad.git yad-dialog-code`  
2.2: `cd yad-dialog-code`  
2.3: Generate build scripts: `autoreconf -ivf && intltoolize`  
2.4: Compile and install yad: `sudo ./configure && sudo make && sudo make install`    
3. Clone steamtinkerlaunch repo: `git clone https://github.com/frostworx/steamtinkerlaunch.git`
4. `cd steamtinkerlaunch`  
5. Compile and install steamtinkerlaunch: `sudo make install`  
6. Update icons: `gtk-update-icon-cache`

last updated 07.June.2022
