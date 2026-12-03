# MonetLoader AML Android ABI Port

## Goal

Maintain a reproducible Android NDK build for MonetLoader as an AndroidModLoader (AML) mod on both supported ARM Android ABIs:

- `armeabi-v7a` (32-bit ARM)
- `arm64-v8a` (64-bit ARM)

The `main` branch is kept unchanged while this work is developed on `port/aml-android-32-64`.

## Audited baseline

The following points were verified from the repository source before adding the CI build:

- `cpp/main.cpp` already exports AML mod metadata through `AML_MYMOD`.
- `cpp/main.cpp` requests the GTA SA package `com.rockstargames.gtasa` through `AML_NEEDGAME`.
- `cpp/main.cpp` exports `OnModLoad` through `AML_ENTRYPOINT`, obtains the JNI environment from AML, and calls the existing initialization path.
- `cpp/aml_stuff.h` contains an embedded AML interface declaration through AML 1.0.4. Runtime compatibility with the AML version installed on a device still needs to be tested.
- `CMakeLists.txt` selects LuaJIT by `ANDROID_ABI`.
- Prebuilt shared LuaJIT binaries are present for both requested ABIs in both Debug and Release directories.
- `cpp/hook/monethook.cpp` selects the ARM32 hook backend with `__arm__` and the ARM64 backend with `__aarch64__`. The backend translation units also contain architecture guards.
- The existing README describes building with Android NDK/CMake, but the repository had no root-level GitHub Actions workflow to verify both ABIs automatically.

These are source-level findings, not proof of a successful build or in-game operation.

## Build verification

The workflow at `.github/workflows/android-abi-build.yml` builds Release variants for both ABIs with Android NDK and packages:

- `libmonetloader.so`
- the matching `libluajit-5.1.so`
- the repository `dist/` directory

It also checks the ELF class and machine type for both shared libraries. This checks architecture/output correctness, not runtime compatibility.

## Status

- [x] Audit AML entrypoint and package declaration.
- [x] Verify both ABI LuaJIT shared-library inputs exist.
- [x] Verify architecture selection in the hook implementation.
- [x] Add a two-ABI Android NDK CI workflow.
- [ ] Obtain successful CI build results for both ABIs.
- [ ] Resolve any compiler or linker failures reported by CI.
- [ ] Test installation and mod loading in AML on a 32-bit GTA SA environment.
- [ ] Test installation and mod loading in AML on a 64-bit GTA SA environment.
- [ ] Verify Lua script loading, ImGui rendering, input handling, hooks, and SAMP-related behavior on device.

## Test policy

Do not mark a build or runtime check as passed unless its corresponding command or device test actually ran. A green compile job does not mean the mod has been validated in-game.
