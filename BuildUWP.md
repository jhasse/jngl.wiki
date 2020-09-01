# Build for the UWP (Windows Store, Xbox)

## ANGLE

See https://chromium.googlesource.com/angle/angle/+/master/doc/DevSetup.md

Use this config:

```
is_debug = false
is_clang = false
target_os = "winuwp"
```

## SDL2

`VisualC-WinRT\UWP_VS2015\SDL-UWP.sln`

## OpenAL Soft

Clone https://github.com/kakashidinho/openal-soft-winphone and build `winrt.vs2015/OpenAL.sln`.

## JNGL

```
cmake -Bbuild-uwp -DCMAKE_SYSTEM_NAME=WindowsStore '-DCMAKE_SYSTEM_VERSION=10.0'
```