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

## AML build and installation:
1. Setup the Android NDK and CMake toolchain.
2. Build one ABI at a time using `ANDROID_ABI=armeabi-v7a` or `ANDROID_ABI=arm64-v8a`, `ANDROID_PLATFORM=android-21`, and `ANDROID_STL=c++_static`.
3. The build links LuaJIT statically into `libmonetloader.so`. Put only `libmonetloader.so` in AML's flat mods directory:
   `/sdcard/Android/data/com.rockstargames.gtasa/mods/`
4. Copy the contents of `dist/` and your Lua scripts into:
   `/sdcard/Android/media/com.rockstargames.gtasa/monetloader/`

Do not put helper `.so` files in the AML mods directory: AML scans the directory's `.so` files as candidate mods. This branch statically links LuaJIT so the MonetLoader package contains one AML-loadable shared library.

The `port/aml-android-32-64` branch includes a GitHub Actions workflow that builds both ABIs and checks the ELF architecture and dynamic dependencies.
