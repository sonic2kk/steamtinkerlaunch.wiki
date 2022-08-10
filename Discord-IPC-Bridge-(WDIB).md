# Discord IPC Bridge

The [Wine Discord IPC Bridge](https://github.com/0e4ef622/wine-discord-ipc-bridge) (WDIB) is a program that enables other programs which are running under Wine to send its own Rich Presence data to a Linux Discord client.  It works by bridging the gap between Windows named pipes (`\\.\pipe\discord-ipc-0`) and Unix domain sockets (`/run/user/{userid}/discord-ipc-0`).

Steamtinkerlaunch can automate this process using `USE_WDIB` in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu) and [Default Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Default-Menu).

<details><summary>Screenshots</summary><p>

![image](https://user-images.githubusercontent.com/26621899/183982359-f20e78b2-5604-49cf-a8b1-26918443ea6f.png)

![image](https://user-images.githubusercontent.com/26621899/183982439-4a7c64e0-c076-42cd-a141-5fd67a638875.png)

![image](https://user-images.githubusercontent.com/26621899/183981457-d6fe7303-9148-4361-9476-10c9ab28c3e1.png)


</p></details>

## WDIB with Flatpak

The WDIB has an experimental feature to [try connecting to Flatpak Discord's IPC Socket](https://github.com/0e4ef622/wine-discord-ipc-bridge/pull/24).

<details><summary>Instructions</summary><p>

To use it, [you will need](https://github.com/flathub/com.discordapp.Discord/wiki/Rich-Precense-(discord-rpc)) to symlink the native `discord-ipc-0` pipe and Flatpak Discord's pipe using the following command:

```
ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-0
```

You can make this permanent with:

```
mkdir -p ~/.config/user-tmpfiles.d
echo 'L %t/discord-ipc-0 - - - - app/com.discordapp.Discord/discord-ipc-0' > ~/.config/user-tmpfiles.d/discord-rpc.conf
systemctl --user enable --now systemd-tmpfiles-setup.service
```

Flatpak Steam may or may not need [permission](https://flathub.org/apps/details/com.github.tchx84.Flatseal) to access `$XDG_RUNTIME_DIR/app/com.discordapp.Discord/` and a symlink at its own `$XDG_RUNTIME_DIR` in `/run/user/$UID/app/com.valvesoftware.Steam/discord-ipc-0` pointing to `/run/user/$UID/app/com.discordapp.Discord/discord-ipc-0`.

</p></details>

## Caveats to WDIB

The project has noted itself to be a proof-of-concept and is still undergoing some development process, with a goal to eventually support Snap as well. As such, it has a few [caveats](https://github.com/frostworx/steamtinkerlaunch/issues/511) and [issues](https://github.com/0e4ef622/wine-discord-ipc-bridge/issues?q=is%3Aissue).

First of all, it only works with games that officially supports Rich Presence Data through the `\\.\pipe\discord-ipc-0` pipe. It does nothing for games that does not support it.

Second, it has been tested on certain systems (currently mainly affects Arch-based distribution) to sometimes prevent the launching of the game until the pipe terminal window is closed.

Lastly, there may be issues involving mixing and matching of native vs flatpak Steam and Discord.

## Alternative (rpc-wine)

You can also use the older [rpc-wine](https://github.com/mellowagain/rpc-wine) bridge as well, although this isn't supported directly by steamtinkerlaunch. Following [this guide](https://libredd.it/r/linux_gaming/comments/mcy80d/enabling_discord_rpc/), you can use the rpc-wine by:

1. Download the [latest release](https://github.com/mellowagain/rpc-wine/releases) ([direct link](https://github.com/mellowagain/rpc-wine/releases/download/1.0.0/rpc-wine.tar.gz))
2. Extract it to a directory readable by Steam
3. Add the dll path to the game's [environment variable](https://github.com/frostworx/steamtinkerlaunch/wiki/ENV-Variables) (`WINEDLLPATH=$WINEDLLPATH:/path/to/discord-rpc/bin64:/path/to/discord-rpc/bin32`)
4. Add the dll override `discord-rpc=n,b` (can also be added manually using winetricks/protontricks)

<details><summary>Example</summary><p>

![image](https://user-images.githubusercontent.com/26621899/183972310-28cb938d-54e1-4055-994f-2c0d328b2636.png)

![image](https://user-images.githubusercontent.com/26621899/183984315-5bb1bcc1-7f7a-41f8-af55-070906bd7ab0.png)

</p></details>
