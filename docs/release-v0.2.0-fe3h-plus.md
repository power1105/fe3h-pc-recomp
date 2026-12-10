# v0.2.0-fe3h-plus: the tree that played the game to the credits

中文版见 [release-v0.2.0-fe3h-plus.zh.md](release-v0.2.0-fe3h-plus.zh.md).

This is upstream `0.2.0` (`47ef991`) plus the nine commits of
[#4](https://github.com/jaigner-hub/fe3h-pc-recomp/pull/4). It is not an official
release: it is the state of the tree on which a full playthrough was finished,
published so that the fixes are not stuck in an unmerged pull request.

## What it does that 0.2.0 does not

`0.2.0`'s README says the game reaches the first battle and "nothing further in
has been tried". On this tree, Azure Moon (Blue Lions) was played from the
prologue to the credits on 2026-12-10, including the battle-map warp transfers,
the auxillary battles and the two-gate warp sequences that used to freeze.

| Fix | Symptom before | Cause |
|---|---|---|
| sRGB texture views | Characters grey and flat, ~2.2x too bright, against correct terrain | `nvnTextureViewSetFormat` was parsed but never applied, so `BC3_UNORM` images sampled through `BC3_SRGB` views skipped the hardware decode |
| `nvnTexturePoolRegisterImage` | Abort at ~frame 40 000 | Images and textures share one pool and one id space; the command was assumed unused |
| Recording copy retirement | Commit grew 380 MB/min until a 22 GB abort | `release_copies()` only ran from `AddControlMemory`, which this game never revisits |
| 16-bit primitive restart | Strips replayed with restart disabled, `0xffff` fetched as vertex 65535 | The restart index was compared as recorded (`0xffffffff`) instead of the low 16 bits |
| Battle-map warp transfer | After confirming a transfer the source unit vanished and phase `0xe` stayed at state 1 forever: no arrival animation, no unit at the destination | The state machine waited on a presentation task that never reported completion; `tools/apply_warp_wait_fix.py` lets that wait advance |
| Map cursor disappears | The tile cursor arrow and its frame stop being drawn after any full-screen overlay (victory conditions, a unit's action menu) is closed, and only a zoom change brings them back | The guest stops recording the cursor's own pass; the runtime draws everything it is given. `CURSOR_HEAL` taps `+` then `-` for 120 ms each when the arrow has been missing for 2.5 s |

## Build note that matters

The warp fix is a patch to the generated game code, not to the runtime. It has to
run **after** `recomp/gen.py` and **before** `tools/build_game.py`:

```
python tools/apply_warp_wait_fix.py <generated tree>
```

If you build without it, warp transfers freeze exactly as they do upstream.

## Settings this build was played with

```ini
fps_limit = 30
viewfmt = 1               # block-compressed views only: keeps the colour fix, leaves interface art alone
tex_vram_pressure = 80
CURSOR_HEAL = 1           # 0 turns the cursor nudge off
```

`viewfmt = 0` disables the colour fix; `2` and `3` also convert uncompressed
8-bit views and change interface art.

## Measured on

Windows 11, GTX 1060 6 GB, Vulkan 1.3, game v327680 (US, update 1.2.0).
30 fps mean, 1% low 26 to 27, multi-hour sessions, commit 6 to 8 GB, no aborts.

The executable this was verified with is `fe3h.exe`, MD5
`38c9adecef54837c3573a1506ec43eab`, 118 077 440 bytes. It is not attached to
this release and not in the repository: a static recompilation links the lifted
game code into the executable, so shipping it would ship the game. Build it from
this tag and check the MD5 if you want the exact build that was played.

## Known rough edges

- The cursor fix is a nudge, not a cure: when it fires, the camera pushes in and
  pulls back over about half a second. It only fires when the pad is idle, waits
  4 s before retrying, and gives up if you touch anything mid-nudge.
- The cursor stops being recorded by the guest, which the runtime cannot repair
  from the outside. The underlying cause is a state flag in the game's own code
  and is not fixed here.
- Tested only against 1.2.0 (v327680). 1.1.1 is not tried.
