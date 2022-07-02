# [Gdb](https://github.com/frostworx/steamtinkerlaunch/wiki/Gdb-Support)

**The current gdb implementation is mainly untested and might be even incomplete.
Basically it seems to work correctly, but no idea how stable using gdb with wine/proton should be generally.
During basic testing I got access violations f.e. with specific games.
Can't tell if this could be fixed from steamtinkerlaunch side, it might be as well a problem with a specific proton version, which also happens with [X64dbg](https://github.com/frostworx/steamtinkerlaunch/wiki/X64dbg-Support)
Any contributions welcome as usual _(I should stop mentioning this everywhere)_**

# Configuration
The terminal used for gdb _(`USETERM`)_ and its default command line option to directly start a command _(`TERMARGS`)_
need to be set by the user in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu)/[Global Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Global-Config)

The default values are 
- USETERM="xterm" _(likely the terminal emulator which is available on most systems)_
- TERMARGS="-e" _(should be valid for most terminal emulators)_


# Usage

A game can automatically be started using the debugger gdb [gdb](https://www.sourceware.org/gdb/)
either by enabling "Debug with gdb" in the [Game Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Game-Menu)/[Game Config](https://github.com/frostworx/steamtinkerlaunch/wiki/Configuration-Files#Game-Config) or by simply putting the game into the "GDB" [Steam Collection](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Collections).

# Functions
When enabled gdb is activated like this:
- Required files, including a start script _(`/dev/shm/steamtinkerlaunch/gdbgamerun.sh`)_ for the selected game are created/prepared
- a loop is waiting for the game pid while the game is started via above start script and a minimal gdb launch script _(`/dev/shm/steamtinkerlaunch/gdbrun.sh`)_ using that pip is created and started when ready

If everything went well, gdb is opened in the selected terminal and is attached to the running game process.
When something goes wrong it might be worth to check if the game can be started correctly with the auto created start script `/dev/shm/steamtinkerlaunch/gdbgamerun.sh` manually
_(to find out if the problem lies in the gdb hook or in launching the game directly)_


## Special thanks
The [initial feature request](https://github.com/frostworx/steamtinkerlaunch/issues/378) was support for [protongdb](https://github.com/Joshua-Ashton/protongdb) by [Joshua-Ashton](https://github.com/Joshua-Ashton).
I [decided](https://github.com/frostworx/steamtinkerlaunch/issues/378#issuecomment-995914993) to not use it directly, but it helped a lot to get all bits and pieces together.
The [helper function](https://gist.githubusercontent.com/rbernon/cdbdc1b0e892f91e7449fcf3dda80bb7/raw/d8cf549bf751d99ed0fe515e36f99ff5c01b7287/WineReload.py) by [rbernon](https://github.com/rbernon)
used in protongdb is used in **steamtinkerlaunch** as well, so thanks to both authors here!

