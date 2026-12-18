# Building Nacho Cheese

Requirements:
- Windows 10/11 x64
- Rust 1.98.1 (pinned in `rust-toolchain.toml`)
- Visual Studio 2022 C++ Build Tools
- Windows 10/11 SDK with `dxc.exe` available on `PATH` (used by the build script to compile
  replacement shaders)

```powershell
# From the repository root:
cargo build --release -p larp
```

Optional Ryzen / x86-64-v3 tuning:

```powershell
$env:RUSTFLAGS = "-C target-cpu=x86-64-v3"
cargo build --release -p larp
```

Optional build label shown in logs/overlay:

```powershell
$env:LARP_BUILD = "nacho-cheese-dev"
cargo build --release -p larp
```

Outputs:
- `target\release\larp.exe` - the runtime executable (internal name kept for compatibility).
- `target\shader-replace\` - compiled replacement shader files.

Runtime package layout:

```text
nacho-cheese\
  bin\larp.exe
  bin\shader-replace\
  bin\D3D12\D3D12Core.dll + d3d12SDKLayers.dll   (Agility SDK)
  bin\fsr\amd_fidelityfx_*.dll                   (FSR)
  game-dir.txt
  options.ini
  user.env
  cache\  data\  logs\
```

`game-dir.txt` contains the path to the folder with `game_scarlett_master.exe`.
`options.ini` supports `frame_rate` (`30`, `40`, `60`, default `60`), `stream_budget`
(`default` or a positive MB value, e.g. `6236`) and `fsr_fg_version` (`default` or a version
such as `3.1`). `user.env` supports `NAME=value` overrides (`LARP_*` settings; empty value removes
a variable; `#`/`;` start comments).

Run with the native launcher:

```powershell
bin\larp.exe launch
bin\larp.exe launch --console series-s
bin\larp.exe launch --intro
bin\larp.exe launch --print
```

Or via the package `series-x.cmd` / `series-s.cmd` wrapper (`bin\launch.ps1`), which uses the same
arguments and environment.

No game files are included. No performance claim is made for untested builds; keep a known-good
package as fallback. See [../README.md](../README.md), [../SOURCE.md](../SOURCE.md), and
[../CREDITS.md](../CREDITS.md).
