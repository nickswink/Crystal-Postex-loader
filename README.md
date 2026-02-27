# Postex DLL Loader

A Crystal Palace DLL loader used for Xenon's post-exploitation DLLs.

## Overview

The loader-postex is a minimal loader that bootstraps a Xenon post-ex DLL for PIC execution.

## Build

Requires `x86_64-w64-mingw32-gcc`:

```bash
make
```

Output: `bin/loader-postex.x64.o`

## Usage

The loader is used by the **Crystal Palace** linker. The `loader.spec` defines how a DLL + arguments are linked into PIC shellcode. Xenon executes the PIC in a sacrificial process.

## Layout

| Path       | Purpose                         |
|-----------|----------------------------------|
| `src/loader.c` | Entry point (`go`), reflective load, `resolve` hook |
| `loader.spec`  | Crystal Palace link script |
| `bin/`         | Compiled PICO output             |

## Dependencies

- **libtcg** — (NOT REQUIRED IN FOLDER) TradeCraft Garden helpers
