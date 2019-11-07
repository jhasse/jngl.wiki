* [ ] Migrate from custom Visual Studio files to CMake
  * [x] Make Python bindings work with CMake (pybind11? Or remove them?)
  * [ ] Add Travis CI (or Azure Pipelines?) Windows job which uses CMake
  * [x] Remove AppVeyor CI
  * [ ] 64-bit support for CMake
* [ ] Use spdlog for logging
  * [ ] Wait for CMake's FetchContent becoming available in Android's CMake
  * [ ] Remove repositories from `android/.gitignore`
* [ ] Remove Tup build support
  * [ ] Port Ghostly Intruders to CMake or Meson
* [ ] Migrate from custom Xcode project to CMake
  * [ ] Port jngl-test with CMake on iOS
  * [ ] Port SWS to CMake on iOS