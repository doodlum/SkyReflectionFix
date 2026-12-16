# Building Sky Reflection Fix for Skyrim 1.7.104 (SKSE 2.3.x)

This branch (`skyrim-1.7.104`) rebuilds `SkyReflectionFix.dll` against **CommonLibSSE-NG 13.1.0** so it supports the Skyrim 1.7.x (SSEv5) Address Library and SKSE 2.3.x.

## Changes vs. upstream
- `cmake/XSEPlugin.cmake`: allow building CommonLibSSE-NG from source (`-DCommonLibPath=...`), fix case-sensitive `Version.rc.in` path, link `spdlog::spdlog`, and guard MSVC-only IPO flags behind Visual Studio generators.
- `cmake/cross/directxtkConfig.cmake`: header-only DirectXTK stand-in for `clang-cl` + `xwin` cross-builds.
- `include/PCH.h`: define `SKSEAPI` fallback (`__cdecl`) for CommonLibSSE-NG 13.1.0 compatibility.
- Hook audit: verified `REL::RelocationID(31373, 32160) + 0x1CA` (`TESWaterReflections::Update` → `Actor::GetLOSPosition`, ID `37771`) hits the exact `E8` `CALL` instruction in `SkyrimSE.exe` 1.7.104.

## Cross-compiling on macOS/Linux (clang-cl + xwin)
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF \
  -DCMAKE_TOOLCHAIN_FILE=<CommonLibSSE-NG>/cmake/toolchain-linux-clangcl.cmake \
  -DXWIN_SYSROOT=<xwin-out> -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
  -DCommonLibPath=<CommonLibSSE-NG> \
  -Dspdlog_DIR=<spdlog-cmake-dir> \
  -Ddirectxtk_DIR=$PWD/cmake/cross \
  -DDIRECTXTK_INCLUDE_DIR=<DirectXTK>/Inc \
  -DRAPIDCSV_INCLUDE_DIRS=<rapidcsv>/src \
  "-DCMAKE_CXX_FLAGS=-I<xbyak> -I<simpleini> -I<json>/include -Wno-invalid-offsetof"
cmake --build build -j
```
