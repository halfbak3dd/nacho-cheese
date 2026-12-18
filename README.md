# Nacho Cheese - high-tier build (RX 9060 XT / RDNA 4)

**Nacho Cheese** is the high-tier public **nacho** build: a community compatibility-layer
source fork for running your own Xbox Series title files on Windows, tuned for an **RX 9060 XT
16 GB (RDNA 4)** with ray tracing kept on. It is the high-tier sibling of the
[`nacho` low-tier build](https://github.com/halfbak3dnacho/nacho) (RDNA 1 / LumeGX 1.0.8).

> **Pre-release / test source.** The latest offline fixes have passed unit/review checks and a
> release build, but the newest integration has not been hardware-tested in-game yet. No
> performance claim is made. Keep the official/previous build as fallback.

This repository contains **no game files, game assets, or ISOs**. You supply your own copy of
the game. Not affiliated with Rockstar Games or Take-Two Interactive.

## What is in this source fork

Base: the compatibility layer's AMD line with selected AMD-safe performance and stability work.
This fork includes:

- Native `larp launch` command - reads `game-dir.txt`, `options.ini` and `user.env` directly in
  Rust instead of launching through the PowerShell wrapper (keeps the same launch contract and
  still hands off to `bin\launch.ps1` when `user.ps1` is present).
- Typed buffer view 4 KiB slack inside host copies (fixes stale fog/cloud tiles in open sky;
  descriptor-host fix, no shader/cache-key change).
- Exact-fill zlib stream handling in DirectStorage decompression (retry for stream end when the
  output buffer fills exactly).
- AMD pipeline background fill lane and unasked blob-only pipeline skip (#3349 + #5242).
- Fat LTO + `codegen-units = 1` release profile; RT VBuffer counters gated; RayQuery
  `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` flags; opt-in title fence wait (`LARP_OPT_FENCE_WAIT=1`);
  `LARP_HITCH_MS` long-frame logging; commit/physical-memory throttle for bulk pipeline workers.

Not yet included: the adjacent texture transition-runs change is kept on its own branch pending
its 9060 ON/OFF A/B and debug-layer validation.

## Build

Requirements: Windows 10/11 x64, Rust `1.98.1` (pinned by `rust-toolchain.toml`), Visual Studio
2022 C++ Build Tools, Windows 10/11 SDK with `dxc.exe`.

```powershell
# Generic x86-64 release build:
cargo build --release -p larp

# Optional tuned build for Ryzen / x86-64-v3 hosts:
$env:RUSTFLAGS = "-C target-cpu=x86-64-v3"
cargo build --release -p larp
```

Optional build label shown in logs/overlay:

```powershell
$env:LARP_BUILD = "nacho-cheese-dev"
cargo build --release -p larp
```

The build writes replacement shaders to `target\shader-replace`. Runtime layout uses the
standard package files:

```text
nacho-cheese\
  bin\larp.exe                (built from this repository)
  bin\shader-replace\         (built replacement shaders)
  bin\D3D12\                  (Agility SDK D3D12Core.dll + d3d12SDKLayers.dll)
  bin\fsr\                    (AMD FidelityFX FSR DLLs)
  game-dir.txt                (path to the folder containing game_scarlett_master.exe)
  options.ini                 (frame_rate, stream_budget, fsr_fg_version; optional)
  user.env                    (optional NAME=value overrides)
  cache\  data\  logs\        (created at launch)
```

See [BUILDING.md](docs/BUILDING.md) for details.

## Launch

```powershell
bin\larp.exe launch                      # Series X, package folder above bin\
bin\larp.exe launch --console series-s   # Series S
bin\larp.exe launch --intro              # keep the intro video
bin\larp.exe launch --print              # print resolved command/env without starting
```

`larp launch` reads `game-dir.txt`, `options.ini` (`frame_rate`, `stream_budget`,
`fsr_fg_version`) and `user.env`, sets the same `LARP_*` environment and `run --execute`
arguments as the classic launcher, writes `logs\play.log` (merging `play.log.err` at exit) and
returns the title's exit code. If `user.ps1` exists it hands off to `bin\launch.ps1`.

The executable and environment/configuration keys keep their internal compatibility-layer names
(`larp.exe`, `LARP_*`, `settings.ini`) so existing game profiles and launchers continue to work;
product branding and public docs use the **Nacho Cheese** name.

Useful environment switches are documented in [environment-variables.md](docs/environment-variables.md)
(for example `LARP_PIPELINE_WAIT_MS=8` used by the 9060 profile, `LARP_CARD_TIMES=1`,
`LARP_D3D12_DRED=1`, `LARP_LOG=...`).

## Notes for RX 9060 XT / RDNA 4

- Ray tracing stays on (VBuffer, RT shadows, water) - this is the high-tier build, not a no-RT
  fallback.
- First run with a new build/cache identity rebuilds affected pipeline blobs once; later runs
  are warm.
- No game files are included or required in this repository. See
  [SOURCE.md](SOURCE.md) and [CREDITS.md](CREDITS.md) for provenance, upstream attribution,
  licence and exact source/commit details.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE), [SOURCE.md](SOURCE.md), and [CREDITS.md](CREDITS.md).
