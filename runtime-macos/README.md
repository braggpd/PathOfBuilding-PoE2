# runtime-macos

Populated by the macOS CI build of PathOfBuilding-SimpleGraphic (arm64-osx triplet).
Do not commit binary files here — they are produced by CI and attached to releases.

## Expected contents after build

| File | Description |
|---|---|
| `Path of Building-PoE2` | Mach-O arm64 binary |
| `libSimpleGraphic.dylib` | SimpleGraphic engine |
| `liblua51.dylib` | LuaJIT runtime |
| `lcurl.so` | Lua curl module |
| `lzip.so` | Lua zip module |
| `socket.so` | Lua socket module |
| `lua-utf8.so` | Lua UTF-8 module |
| `libEGL.dylib` | ANGLE EGL (Metal backend) |
| `libGLESv2.dylib` | ANGLE GLES2 (Metal backend) |
| `libglfw.3.dylib` | GLFW window management |
| `libcurl.dylib` | libcurl |
| `libfmt.dylib` | fmt |
| `libre2.dylib` | re2 regex |
| `libzstd.dylib` | zstd compression |
| `libwebpdecoder.dylib` | WebP decoder |
| `libz.dylib` | zlib |
| `lua/` | Pure Lua scripts (shared with `runtime/lua/`) |

## Lua module naming

Lua's `require()` resolves `lcurl` → `lcurl.so` (no `lib` prefix, `.so` extension).
CMake must set `PREFIX ""` and `SUFFIX ".so"` on all Lua module targets for macOS.
See `docs/macos/issue-6-runtime-layout.md` Part B for the required CMakeLists.txt changes.

## Platform string

The updater identifies this platform as `"darwin"` (matches `uname -s`).
This string is set in SimpleGraphic's `sys_main.cpp` and read from `manifest.xml` at runtime.

## Populating this directory locally (for development)

After completing the SimpleGraphic arm64 build (issue #5):

```bash
cmake --install ~/repos/PathOfBuilding-SimpleGraphic/build \
  --prefix ~/repos/PathOfBuilding-PoE2/runtime-macos
cp -r ~/repos/PathOfBuilding-PoE2/runtime/lua \
      ~/repos/PathOfBuilding-PoE2/runtime-macos/lua
```
