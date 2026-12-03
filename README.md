# MonetLoader 3.8.0
A Lua script loader for GTA: San Andreas (and SAMP) on Android.<br>
Main goal - compatibility with PC MoonLoader (as far as Mobile allows it).

## Source layout:
1. `cpp` - Main MonetLoader code.
   * `game` - GTA and SAMP stuff.
   * `gui` - ImGui, input and script rendering framework.
   * `hook` - MonetHook hooking library.
   * `script` - Main script runtime implementation, `script/modules` contains packaged into MonetLoader modules.
   * `utils` - Various utility.
2. `dist` - Lua redistributable libraries.
3. `example` - Example MonetLoader scripts.
4. `lib` - Third-party code.

## Installation:
1. Setup the Android NDK and CMake toolchain.
2. Build one ABI at a time using `ANDROID_ABI=armeabi-v7a` or `ANDROID_ABI=arm64-v8a`, `ANDROID_PLATFORM=android-21`, and `ANDROID_STL=c++_static`. The static C++ runtime matches AML's documented mod-build configuration.
3. Ship the generated `libmonetloader.so` together with the matching `libluajit-5.1.so` from `lib/lua/bin/<ANDROID_ABI>/shared_release/`.
4. Copy data from `dist` and scripts into `Android/media/<package name>` at external storage.

The `port/aml-android-32-64` branch includes a GitHub Actions workflow that builds and checks both ABIs.
