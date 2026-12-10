# Fire Emblem: Three Houses PC Recomp

Static recompilation of *Fire Emblem: Three Houses* (Switch, ARM64) into a native Windows program. The game's code
is lifted to C, compiled for x86-64 and linked with a host runtime that stands in for the Switch OS and for NVN, its
graphics API, on Vulkan.

The method, the lifter, the runtime and the renderer come from [totk-pc-recomp](https://github.com/valentderah/totk-pc-recomp),
the same kind of port of *Tears of the Kingdom*. This project takes that code wherever it is not specific to TotK,
to find out how much of a Switch recompilation is game independent. [docs/plan.md](docs/plan.md) is the plan and
the record of what was found.

## Status

The game boots to its title screen, its menus work, and a new game runs through the opening movie into the first
chapter, with music, voices and sound effects, and the first battle plays. Nothing further in has been tried.

This fork goes further: on the branch in [#4](https://github.com/jaigner-hub/fe3h-pc-recomp/pull/4), Azure Moon was
played from the prologue to the credits, warp transfers and auxillary battles included.
[docs/release-v0.2.0-fe3h-plus.md](docs/release-v0.2.0-fe3h-plus.md) lists what had to be fixed to get there.

Version 1.2.0, the final update, is the target. 1.1.1 still installs from its tables but is no longer tested.

## What you need

- Your own dump of the game (XCI or NSP), its 1.2.0 update NSP, and the keys from your own console. This repository
  contains no game content, and the content check (`tools/check_content.py`, run by the pre-commit hook and CI) keeps
  it that way.
- Windows 10 or later, a Vulkan 1.3 GPU, and the toolchain of totk-pc-recomp's `docs/building.md`: MSYS2 UCRT64
  (clang, lld, ninja, SDL3, opus, libvpx, Vulkan), the .NET 10 SDK and Visual Studio Build Tools for the shader
  translator, Python 3.12.

## Building

1. Copy `config.example.toml` to `config.local.toml` and point it at your game, update and keys.
2. `python tools/build_hactool.py`, then `python tools/extract_exefs.py <game> --keys <keys> --output build/extracted/v0/exefs`
   for the base and, with `--update`, for the update; `python tools/extract_romfs.py` merges the update's RomFS.
3. `python recomp/gen.py --exefs build/extracted/v327680/exefs --out generated/v327680 --modules main,subsdk0,subsdk1,sdk --patches recomp/patches-v327680.txt`
4. `python tools/build_xlate.py`, then `python tools/build_game.py` (Windows Python; MSYS2 clang does the compiling).
5. Run `build\v327680\fe3h.exe`, in the foreground: the game pauses when its window loses focus.

## Installer

`installer/` builds a playable folder from the game files with no toolchain set up by hand: it checks the files and
the machine, extracts, lifts, compiles, links and installs the translator, with resume and in-place updates
([docs/installer.md](docs/installer.md)). It is totk-pc-recomp's installer with the FE3H parts swapped in. In a
checkout it runs on the usual toolchain (MSYS2, `build/xlate`, `toolchain/hactool/hactool.exe`,
`tools/build_game.py --make-runtime-lib --out build/install-rtlib`):

```
.venv-win\Scripts\python -m installer --base <game> --update <1.2.0 NSP> --keys <prod.keys> --lang en-US --dest <folder>
```

`tools/make_release.py` assembles the release folder (an embeddable Python, llvm-mingw, the prebuilt runtime library,
the translator, hactool, ninja, the scripts: nothing derived from the game) and `FE3H-Setup.exe`, which runs the same
installer with a window. Releases are on [GitHub Releases](https://github.com/jaigner-hub/fe3h-pc-recomp/releases):
unpack `FE3H-Setup-<version>-windows.zip` and start `FE3H-Setup.exe`; nothing else needs to be installed.

## Third-party code

Everything taken from elsewhere is listed with its source, commit and license in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). totk-pc-recomp is MIT, Copyright (c) 2026 Valiantsin Dzerakh; its
own upstreams (LAS Recomp, MacNativeGames, d2r-mobile, nxnative, Ryujinx's shader translator) keep their notices.
