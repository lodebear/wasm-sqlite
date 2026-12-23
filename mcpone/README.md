# mcpone WASI/wasm builds

This directory contains build scripts which are intentionally kept separate from upstream SQLite build plumbing, so upstream merges stay easy.

## Build sqlite3 CLI for WASI Preview 2

Produces a WASI Preview 2 CLI component (not the JS/emscripten `ext/wasm` build).

```sh
./mcpone/build-wasi-cli.sh
```

Or:

```sh
make -f mcpone/Makefile wasm-cli
```

Output:

- `mcpone/out/sqlite3.wasm`

All intermediate build artifacts go under `mcpone/.build/` and are ignored via `mcpone/.gitignore`.

### Toolchain

Set `WASI_SDK_PATH` to wasi-sdk 35 or pass `--wasi-sdk PATH`.
Build `lodebear/wasi-libc` next to this checkout first. To override the
default `../wasi-libc/sysroot-wasip2`, export `WASI_SYSROOT`.

### Notes

The build defines `SQLITE_NOHAVE_SYSTEM` because WASI environments do not support `system()`. That removes shell features like `.system`/`.shell` and the `edit()` SQL function.
