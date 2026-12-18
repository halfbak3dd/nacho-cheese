# Performance notes - 2026-12-12

Nacho Cheese high-tier performance source notes: AMD `release/amd-v1.3.1` line (`87f90178`, 311 commits past the original `v1.3.1-amd-rc.2` base `064df78`), plus the AMD hitch fixes (#3349 + #5242) and selected AMD-safe performance work.
The RX 9060 XT A/B ran on 2026-12-14 (see below); the 6600 and 5600 XT
hardware arms are tracked separately. The base-profile measurements below
are from the stock 1.3.1 + 8 ms build, not this branch.

## Commits

- `163a411` - Fat LTO + `codegen-units = 1` (performance port release profile);
  x86-64-v3 is opt-in via `RUSTFLAGS` for the tested Ryzens.
- `3948b64` - RT VBuffer release counters gated with `LARP_RT_COUNTS`
  (six RaytraceVBuffer shaders; 6d7 included).
- `7e1cb8e` - `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` on 48 RayQuery shaders,
  253 sites (matches performance port's changelog count exactly).
- fence hook commit - the title fence wait with the 25 ms `WaitOnAddress`
  safety net (`Nacho Cheese #5602`), the `FenceWait` table entry, the
  `wait_on_address`/`wake_address` helper, and the `run.rs` install.
  Opt-in with `LARP_OPT_FENCE_WAIT=1`; default off until the A/B.
- `2f97279e`..`66527988` - AMD hitch fixes: #3349 (on native Windows AMD, do
  not make unasked graphics pipelines only for their blob) and #5242
  (background fill lane after the hold; pipelines created within 36 records
  of a drawn one, at most half the workers). These commits add no shader-cache
  or blob-key change; the branch-wide first run remains Cache: FULL from the
  replacement-shader changes above.

## Inventory findings

- performance port is **NVIDIA-only**; do not run its release on AMD.
- Its device-removed / `0x887A0005`/`0x887A0006` fixes belong to a true
  async-compute queue. Our layer's "compute" queue is a second **DIRECT**
  queue (`queues.rs`, `COMPUTE_TYPE = DIRECT`), so those barrier fixes are
  inert for us. Do not port default-on true compute to AMD.
- The 8 ms `LARP_PIPELINE_WAIT_MS` budget is a frame-wait fix, not the TDR
  fix; our 1.3.1 already has it.
- Do not sync `shaders/replace` wholesale: performance port has 184 names to our 161,
  87 shared names differ, and some differences are our AMD/`precise` fixes.
- Already in 1.3.1: 8 ms budget, warm manifest, alias-pool residency,
  `KEEP_GRAPHICS_PIPELINES`, owned slab, AMD compiler cap (`amdxc64` #208),
  RAY_FLAG in the translator, and the 0.4.7 `amdxc64` descriptor pieces.

## Phase 1 remaining (compile-only)

- `VIEW_SLACK` (typed-buffer view size; #5488/#5522).
- Audio MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL`, MXCSR FTZ/DAZ.

Done in Phase 1: commit-headroom worker throttle (2 GiB / 3 GiB, commit +
physical), `LARP_HITCH_MS` long-frame diagnostics, RT counter gates, RayQuery
flags, Fat LTO, `codegen-units = 1`. `PERFORM_UPDATE` (#5464) is already in
`release/amd-v1.3.1`; do not port it again.

## Phase 2 (needs game A/B, frame-time p99)

Fence-wait on/off; in-world pipeline workers; filled levels; `placeline`,
`cullfirst`, `sweepfree`, `cardwait`; `sendprep` last. RX 9060 (RDNA4) first
for compiler-touching items; RX 6600 (RDNA2) for descriptor/heap/RT items.

## Declined

Default-on true compute; wholesale shader sync; translator rewrites; PGO
binary; NVIDIA-only paths (DLSS/Streamline/MFG/Ray Reconstruction/XeSS/NVAPI).

## Review fixes (2026-12-12)

- The fence hook is opt-in (`LARP_OPT_FENCE_WAIT=1`), default off; the A/B is
  still required. `LARP_OPT_FENCE_WAIT` added to `RUNTIME_ONLY` so the A/B
  does not invalidate the warm manifest.
- Commit-headroom: pure `low_headroom` + a unit test; both readings are
  sampled (commit `SystemCommit`, physical `GlobalMemoryStatusEx`
  `ullAvailPhys`); 2 GiB low / 3 GiB resume. The warning names both.
- RT counters: `-DLARP_RT_COUNTS` is passed to dxc for the diagnostics
  build; the release counters stay off (the replacement README calls them
  diagnostics-only). `target/.shader-replace-rt-counters` stamps the flag
  state beside the folder (never inside it, where the loader would try to
  load it as a shader), and the folder is wiped when it changes, so a
  release/diag switch never reuses DXIL compiled with the other setting.
- **Cache: FULL** - the six RT VBuffer and 48 RayQuery replacement changes
  alter the replacement identity; expect a cold pipeline-blob rebuild on the
  first run after this branch. Upstream `67f33f49` also changes
  `crates/larp-shader/src/emit/rayquery.rs`, which is in
  `larp_shader::sources()` and the shader cache hash, so translated RayQuery
  programs re-translate too.
- Release `codegen-units = 1` (inherited by `diag`/`tracy`, so CI is slower).
  x86-64-v3 is opt-in with
  `RUSTFLAGS="-C target-cpu=x86-64-v3"` for the tested Ryzens; the default
  build is generic x86-64, so a public binary has a fallback. The hitch log
  is rate-limited to one per 2 s.
- Fence test `fence_reached` (equal/ahead/wrap); `wake_address` is gated on
  the hook being installed, so a normal build skips `WakeByAddressAll`. The
  vtable (slot 12) and no-settle assumptions are documented in
  `hooks.rs`; both must be resolved before the A/B enables the hook.
- The 48 RayQuery shaders compile with dxc validation on (dxc's default), and
  the diagnostics and release builds passed, so the DXIL validated; a
  frame-time A/B on hardware is still pending.

## Merge notes (release/amd-v1.3.1)

- The release's `LARP_OPT_FENCE_WAIT` is default-on with a 1 ms timeout; this
  branch keeps the hook opt-in (`1`/`on`/`true`/`yes`) with a 25 ms timeout.
  `docs/environment-variables.md` now matches. The dead default-on
  `perf_flags::opt_fence_wait` helper and its re-exports are removed.
- `LARP_HITCH_MS` (default 65, `0` disables) is documented in
  `docs/environment-variables.md`; the long-frame line is rate-limited to one
  per 2 s.

## 9060 A/B (2026-12-14)

RX 9060 XT, 1080p, FSR, RT on, 16 GB, existing cache folder not reset (larp's
warm manifest was rebuilt for this build and 5,805 pipelines loaded with
blobs; the 6 s fill indicates the AMD driver's shader cache was warm),
`LARP_PIPELINE_WAIT_MS=8`, fence hook off, `stream_budget = 6236`, code
`66527988` (#3349 + #5242):

- 22-minute run, clean exit at 15:54:31, no device removal, 0 dropped draws
  per frame.
- Startup skipped 78,352 unasked graphics pipelines (`amd_skipped_unasked`).
- Background fill: queued 13,158, made 13,154 in 6 s, 4 workers, `after=36`.
- Heavy route (7,006-10,595 draws): 18-23.7 fps, mean 21.7 fps, 85-99% GPU
  busy; peaks 14,725 draws.
- No in-world frame interval over 500 ms. The only >500 ms frames were at
  title/load/menu: 1.05 s (3 draws), 1.43 s (13 draws), 1.94 s (12 draws),
  and 555 ms (0 draws).
- Single run (n=1): the fix run had no >500 ms in-world stalls; this run does
  not by itself isolate #3349 + #5242. 1% / 0.1% lows and max frame were not
  captured (periodic log summaries only); the stock baseline above is from a
  different build and route.

## Base-profile measurements (stock 1.3.1 + 8 ms, not this branch)

RX 9060 XT, 1080p, FSR, RT on, 16 GB, warm cache:

- water scene: 30-37 fps;
- ~4k draws: 33 fps;
- heaviest ~14.8k-draw city: 19-23 fps; 1% lows still short;
- full texture detail is worse than `1 level down` on this system;
- `stream_budget = 6236` for 16 GB, `3977` (Series S) for 8 GB.
