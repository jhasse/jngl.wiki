* [x] Migrate from custom Visual Studio files to CMake
  * [x] Make Python bindings work with CMake (pybind11? Or remove them?)
  * [x] Add Travis CI (or Azure Pipelines?) Windows job which uses CMake
  * [x] Remove AppVeyor CI
  * [x] 64-bit support for CMake
* [ ] Use spdlog for logging
  * [ ] Wait for CMake's FetchContent becoming available in Android's CMake
  * [ ] Remove repositories from `android/.gitignore`
* [x] Remove Tup build support
  * [x] Port Ghostly Intruders to CMake or Meson
* [ ] Migrate from custom Xcode project to CMake
  * [ ] Port jngl-test with CMake on iOS
  * [ ] Port SWS to CMake on iOS