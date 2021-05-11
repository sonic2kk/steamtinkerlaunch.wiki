# [Depth3D](https://github.com/frostworx/steamtinkerlaunch/wiki/Depth3D)

*(Project Page: [Depth3D](https://github.com/BlueSkyDefender/Depth3D))*

Mostly useful in combination with [SBS-VR](https://github.com/frostworx/steamtinkerlaunch/wiki/Side-by-Side-VR).
Set `RESHADE_DEPTH3D` to 1 to install [ReShade](https://github.com/frostworx/steamtinkerlaunch/wiki/ReShade) Depth3D Shader into game directory
If `CLONE_DEPTH3D` is set to 1 the git repository will be automatically cloned/pulled (only when `RESHADE_DEPTH3D=1`) to `DEPTH3DSRCDIR` in [Downloads](https://github.com/frostworx/steamtinkerlaunch/wiki/Downloads)

With `RESHADE_DEPTH3D` enabled `Overwatch.fxh`, `SuperDepth3D.fx`, `SuperDepth3D_VR+.fx` from Depth3D are copied to the game directory.
When the game started just create an initial profile by selecting the autodetected `SuperDepth3D_VR+.fx`
The Depth3D Shader is automatically deactivated if HMD wasn't detected or VR mode was stopped otherwise and re-enabled on success.

see also [Shader Management](https://github.com/frostworx/steamtinkerlaunch/wiki/Shader-Management)
