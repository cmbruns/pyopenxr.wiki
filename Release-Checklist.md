* Update and install latest OpenXR-SDK from github
   * On Windows, be sure to set the DYNAMIC_LOADER option in CMake, because we need a shared DLL library.
* Update latest OpenXR-Registry from github
* Build and install libclang
* Run CMake and configure src/generate/CMakeLists.txt with build folder outside of src.
* Run tests
