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
- `cpp/aml_stuff.h` contains an embedded AML interface declaration through AML 1.0.4. Its 49 virtual method declarations were compared with the first 49 virtual methods in the official AML 1.5.0 `IAML` header; their order and signatures match. Runtime compatibility with the AML version installed on a device still needs to be tested.
- `CMakeLists.txt` selects LuaJIT by `ANDROID_ABI`.
- Prebuilt shared LuaJIT binaries are present for both requested ABIs in both Debug and Release directories.
- `cpp/hook/monethook.cpp` selects the ARM32 hook backend with `__arm__` and the ARM64 backend with `__aarch64__`. The backend translation units also contain architecture guards.
- The existing README describes building with Android NDK/CMake, but the repository had no root-level GitHub Actions workflow to verify both ABIs automatically.

These are source-level findings, not proof of a successful build or in-game operation.

## CI failure and targeted fix

The first two-ABI build attempt failed before compilation because the old Android SDK setup action requested the discontinued SDK package `tools`. The workflow was updated to use the current setup action without requesting additional SDK packages.

The next run successfully installed the NDK and configured CMake for both ABIs, then both compilers failed while instantiating Sol2's `readonly_wrapper` for member-variable pointers in `script::lua_info`. The failing implementation took the address of a templated `call` function in `lib/sol/sol.hpp`. The nine field bindings were changed to explicit `sol::readonly_property` getter lambdas. Lua-visible property names and read-only behavior are preserved. The subsequent CI run verified the fix on both ABIs: each build completed, both MonetLoader and LuaJIT ELF headers matched the requested ABI, and both artifacts uploaded successfully.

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
- [x] Obtain successful CI build results for both ABIs (Android NDK 27.2.12479018, Release).
- [x] Diagnose the first CI compiler failure on both ABIs: Sol2 member-variable binding in `cpp/script/script_manager.cpp` failed to resolve its templated callback address.
- [x] Replace nine `sol::readonly(member_pointer)` bindings with equivalent explicit read-only getter lambdas to avoid the failing template instantiation.
- [x] Verify the getter change resolves the compile failure; both native libraries linked successfully.
- [x] Verify ELF architecture for `libmonetloader.so` and `libluajit-5.1.so` in both ABI packages.
- [x] Upload separate GitHub Actions artifacts for both ABI packages.
- [ ] Verify Lua script loading, ImGui rendering, input handling, hooks, and SAMP-related behavior on device.

## Successful CI result

The successful workflow run for the branch head is [run 47135528095](https://github.com/yyouki/MonetLoaderOSS/actions/runs/47135528095), built from commit `8a146e3daeb767d72bc5a20b705c243211ed01bc`.

| ABI | MonetLoader ELF | LuaJIT ELF | Artifact |
|---|---|---|---|
| `armeabi-v7a` | ELF32 / ARM | ELF32 / ARM | `monetloader-armeabi-v7a` |
| `arm64-v8a` | ELF64 / AArch64 | ELF64 / AArch64 | `monetloader-arm64-v8a` |

The artifacts contain `libmonetloader.so`, the matching `libluajit-5.1.so`, and `dist/`. They are temporary GitHub Actions artifacts with a 14-day retention period, not a permanent release.

## Remaining validation

- [ ] Confirm the static-LuaJIT package passes the new dependency checks and inspect its final artifact.
- [ ] Test the AML installation and mod loading on a 32-bit GTA SA environment.
- [ ] Test the AML installation and mod loading on a 64-bit GTA SA environment.
- [ ] Test installation and mod loading in AML on a 32-bit GTA SA environment.
- [ ] Test installation and mod loading in AML on a 64-bit GTA SA environment.
- [ ] Verify Lua script loading, ImGui rendering, input handling, hooks, and SAMP-related behavior on device.

## Test policy

Do not mark a build or runtime check as passed unless its corresponding command or device test actually ran. A green compile job does not mean the mod has been validated in-game.

## C++ runtime packaging adjustment

The downloaded CI artifacts were inspected with `readelf -d`. The first successful artifacts showed `libmonetloader.so` depending on `libc++_shared.so`, which was not included in the package. The official AML mod-development documentation's `Application.mk` example specifies `APP_STL := c++_static`. The CI configuration and README were therefore changed to use `ANDROID_STL=c++_static`. The workflow now rejects a MonetLoader binary that still has a `DT_NEEDED` entry for `libc++_shared.so`. This change is pending a fresh two-ABI CI run and artifact inspection.

## AML mod-folder loading and single-library packaging

Official AML documentation states that AML scans the flat `/sdcard/Android/data/<game.package>/mods/` directory for `.so` files and attempts to load each as a mod. The initial package included `libluajit-5.1.so` alongside `libmonetloader.so`, which could cause AML to process LuaJIT as a separate mod candidate. The repository already contains static LuaJIT archives for both ABIs, so this branch now sets `LUAJIT_SHARED OFF` and links LuaJIT into `libmonetloader.so`. The CI artifact no longer stages a separate LuaJIT shared object and rejects both `libc++_shared.so` and `libluajit-5.1.so` as dynamic dependencies. The README now documents AML's mods directory separately from MonetLoader's data directory under Android/media.

This packaging change is pending a fresh CI build and artifact inspection. Do not use the earlier successful artifacts containing a separate `libluajit-5.1.so` for the AML flat mods directory; they are superseded by the new single-library packaging attempt.
