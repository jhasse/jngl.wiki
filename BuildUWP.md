# Build for the UWP (Windows Store, Xbox)

First prepare some directories: Create `include\uwp` and `lib\uwp\x86_64` in JNGL.

## ANGLE

See https://chromium.googlesource.com/angle/angle/+/master/doc/DevSetup.md

Use this config:

```
is_debug = false
is_clang = false
target_os = "winuwp"
```

Copy
 * the folders `include/GLES3` and `include/KHR` to `include/uwp` in JNGL,
 * `out/Release/libEGL.dll` and `out/Release/libGLESv2.*` to `lib/uwp/x86_64`.

## SDL2

Download the latest [SDL2 source snapshot](http://libsdl.org/hg.php) and build `VisualC-WinRT\UWP_VS2015\SDL-UWP.sln` in x64+Release. Make sure to retarget the project before doing this:

[[/images/retarget-sdl.png|Rightclick and Retarget Projects]]

Copy all files from the `include` folder to `include/uwp` in JNGL and `VisualC-WinRT\UWP_VS2015\x64\Release\SDL-UWP\SDL2.*` to `lib/uwp/x86_64`.

## OpenAL Soft

Clone https://github.com/kakashidinho/openal-soft-winphone and build `winrt.vs2015/OpenAL.sln` in x64+Release.

Copy the folder `include/AL` into `include/uwp` in JNGL and `winrt.vs2015\x64\Release\OpenAL\OpenAL.*` to `lib/uwp/x86_64`.

## JNGL

```
cmake -Bbuild-uwp -DCMAKE_SYSTEM_NAME=WindowsStore "-DCMAKE_SYSTEM_VERSION=10.0"
```