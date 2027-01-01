# N64 performance and accuracy roadmap

Start with [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md). This is the cross-agent plan for work after 0.21.7.20 (a456012). The 0.21.7.21 branch is `perf/accu64-investigation`. The 0.21.7.22 branch is `perf/n64-memory-0.21.7.22`, based on 578f6a0. The 0.21.7.23 branch is `feat/n64-bus-icache-0.21.7.23`, based on b6d4ff7. The 0.21.7.24 branch is `feat/n64-events-0.21.7.24`, based on bac1109. The 0.21.7.25 branch is `perf/n64-multicore-rsp-0.21.7.25`, based on 6695dad. The 0.21.7.26 branch is `perf/n64-parallel-raster-0.21.7.26`, based on f01f917. The next proposed experiment is **0.21.7.27**. Check the current branch and upstream before changing anything. Preserve the old installation and any uncommitted work. Use a separate worktree and keep changes off main until the user requests a merge.

The target is 100% on every applicable default Accu64 test, with the best sustainable frame times we can get on real workloads. Keep all new work in Blood. Ask before adding any shader or other language. The existing graphics card path includes shader code. No test detection in emulation, timing values fitted to IDs, skips to boost scores, game patches, imported cores or changes to guest clock speed. The optional result reader lives outside the emulator.

## 0.21.7.26 parallel rasterisation

Implemented in Blood across `ultracrew.blood`, `ultralarge.blood` and `ultrapartest.blood`:

- **Predecode once and strip-bin (`XPlan`, `xStripMask`, `xPlanPart`)**: Decodes each triangle (`xTriangle`) and 1/2-cycle rectangle (`xRect`) once per `XPart`, computes a 64-bit worker strip bitmask from clipped `[y0, y1)` bounds, and records each worker's last draw index (`last[k]`).
- **Binned worker execution (`xDrawPlanned`, `xPlayPlanned`, `largeLotWith`)**: Skips thread dispatch when `plan.active <= 1` (single-strip HUDs), skips non-intersecting draws per worker with a bitmask test, borrows predecoded `XShape`s directly, and stops workers `k > 0` after `last[k]` while worker `0` completes state/TMEM updates. Applied to both 1x (`xFlushCrewWith`) and 2x–4x (`largeWorkCrew`).

Validation passed 425/425 Windows release tests (including worker-count sweep `1, 2, 3, 4, 6` and single-strip HUD test), `blood check --all-errors`, `blood lint`, all 16 system demos (120 frames, identical video/audio checksums), Ion Run `--bench64 exact` vs `--bench64 crew` bit-exact checksum parity (`513848636` / `531867776`), RTX 4080 Laptop GPU `--card-check` (40/40 scenes, 0 differing dots), and Accu64 `8a194410` (260/260, frame 716). Commercial games and PGO were not run.

## 0.21.7.25 multicore RSP

Implemented in Blood across `ultrapar.blood`, `ultra.blood` and `ultrapartest.blood`:

- **Safe span detection (`ultraParSpan`)**: Only forks when the RSP is active, the CPU is not idle, `pace == 4`, `span >= 384` ticks (aligned to 96-tick chunks within the scanline), no SP/PI/SI DMA is active, no AI/Compare/DP-sync IRQ falls inside `span`, and adaptive cooldown `f.cool == 0`.
- **Isolated worker & guarded CPU (`spRunPure`, `uRunPure`, `uRollback`)**: The RSP worker owns an isolated `SpWork` copy of DMEM/IMEM and RSP registers and stops before any COP0 port, DMA, `BREAK`, or slow fallback. The main thread runs guarded `uRunPure` with a compact RDRAM/cache undo log (`CpuUndo`, capped at 256 words). Any hazard rolls back CPU state and falls back to exact serial `ultraSlice` with `f.cool = 8`. Serial `ultraFrame` is unchanged.

Validation passed 424/424 Windows release tests (including 3 new multicore RSP parity, hazard rollback, and scheduling stress tests in `ultrapartest.blood`), `blood check --all-errors`, `blood lint`, all 16 system demos (120 frames, 0 need review), and Accu64 `8a194410` (260/260, frame 716). Ion Run `--bench64 exact` and `--bench64 crew` produced bit-identical 600-frame video/audio checksums (`513848636` / `531867776`; crew `2,334 µs/frame`, 428 FPS, 0 late, 0 short audio). Commercial games, PGO and `--card-check` were not run.

## 0.21.7.24 event scheduling and SI read burst timeline

Implemented in Blood across `ultratime.blood`, `ultra.blood`, `ultraporttest.blood` and `ultratest.blood`:

- **Progressive 8-burst SI read DMA (`siElapsed`, `siNext`)**: `SI_PIF_ADDR_RD64B` writes eight 8-byte bursts into RDRAM every 220 ticks (`40 + (7 - siDone) * 220` before `MI.SI`), advancing `SI_DRAM_ADDR` (`+0` through `+56`) while `DMA_BUSY` remains set and `MI.SI` clear. `SI_PIF_ADDR_WR64B` updates `SI_DRAM_ADDR` at completion.
- **Immediate-terminator PIF timing (`joyTime`)**: Packets with `0xfe` at byte 0 skip the channel scan (6,830 ticks), while channel-skip no-wire packets (`0x00...0xfe`) retain the 31,500-tick scan.
- **Active `Compare - Count` slice bounding (`ultraSome`)**: Every `ultraSome` slice is bounded by CP0 `Compare - Count`, not only idle wait loops.

Validation passed 421/421 Windows release tests (including a new SI 8-burst / immediate-terminator test), `blood check --all-errors`, `blood lint`, and all 16 system demos (120 frames, identical video/audio checksums to 0.21.7.23, including Ion Run exact 600-frame checksums `513848636` / `531867776`). Commercial games, PGO and `--card-check` were not run.

| Revision | Frame | Passed | Failed | Default skips | Exact match / different | Timing in / out | Observed / missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 8a194410 | 716 | 260 | 0 | 0 | 173 / 0 | 12 / 0 | 74 / 0 |
| 62972f5 | 10276 | 1156 | 388 | 279 | 936 / 206 | 220 / 182 | 257 / 0 |

Expanded score rose from **74.35% → 74.87%** (+8 net over 0.21.7.23, +19 net over 0.21.7.22):
- **Fixed (9)**: `282` (cleared last missing observation), `545`, `546` (`si.read.visibility-*`), `552` (`si.read.burst-no-wire`: `29,910` in `[29500..30100]`), `553`, `554`, `557` (`si.read/reset.burst-*`), `997` (`mem.si-load.delta.min`), `4030` (`si.packet-service-grants`).
- **Regressed vs 0.21.7.23 (1)**: `1158` (had also failed in 0.21.7.22).

## 0.21.7.23 shared memory bus and instruction-cache timing

Implemented in Blood across `ultracost.blood`, `ultracache.blood`, `ultracpu.blood`, `ultrarun.blood`, `ultra.blood` and `ultracosttest.blood`:

- **I-cache refills and fetch/execution overlap (`uPayCode`, `uPayExec`)**: I-cache fills wait for posted writes, in-flight dirty D-cache writebacks (`c.quiet`) and RDRAM refresh (`uRenew`), track open 2 KiB RDRAM rows (`43–44` cycles open vs `50–51` cycles closed, aligned to the 1.5-cycle RCP beat), and overlap multi-cycle integer/FP execution (`MULT`/`DIV`/`COP1`) on word-7 line crossings while preserving slice-size invariance between `uRun` and `uCachedStep`.
- **D-cache dirty eviction row ordering (`uPayLine`, `uFillData`, `uPayBack`)**: Dirty evictions check open-row locality for the incoming line first and update the open row with the victim written back in the background; `uPayBack` waits for RDRAM refresh.
- **Uncached RDRAM open-row locality and shared bus contention (`uPayRead`, `uPayFetch`, `uContend`)**: Uncached instruction fetches pass their real physical address, uncached RDRAM reads distinguish open (`31`/`32` cycles) vs closed (`40`/`41` cycles) rows and wait for `c.quiet`, and active SP DMA (`U_SP_BUS=29`) and RDP (`U_DP_BUS=20`) RDRAM traffic stalls CPU uncached RDRAM reads up to the remaining transfer/drawing duration (`spBusy`/`dpBusy`).
- **Posted write destination and width (`uPayWrite`, `uSetNext`, `uStoreNext`)**: SP DMEM/IMEM posted writes drain at `10` cycles vs `16` for RDRAM/MMIO, RDRAM writes update open-row state, and uncached 64-bit RDRAM stores add `+2` cycles.

Validation passed 420/420 Windows release tests (including 3 new generated bus/icache tests), `blood check --all-errors`, `blood lint`, and all 16 system demos (120 frames, 0 issues). Unprofiled Ion Run exact 600-frame benchmark ran at 1,990 µs/frame (502 FPS, 0 late, 0 short audio). Commercial games, PGO and `--card-check` were not run.

| Revision | Frame | Passed | Failed | Default skips | Exact match / different | Timing in / out | Observed / missing |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 8a194410 | 717 | 260 | 0 | 0 | 173 / 0 | 12 / 0 | 74 / 0 |
| 62972f5 | 10281 | 1148 | 396 | 279 | 928 / 215 | 218 / 181 | 256 / 1 |

Expanded score rose from **73.64% → 74.35%** (+11 net):
- **Fixed (13)**: `804`, `805` (`mix.vi-rdp`), `946`, `947` (`mem.ram-stride`), `952`, `953` (`mem.sp-read-load`), `958`, `959` (`mem.sp-write-load`), `979`, `980` (`mem.rdp-load`), `1017`, `1158`, `2508` (`cpu.hit-cache-maintenance-cadence`).
- **Regressed (2)**: `997` (`mem.si-load.delta.min`, -45 vs [-40..220]), `4073` (`pi.dma-across-count-change`).

## 0.21.7.22 memory and rendering

The serial filters in vClose now carry the original left tap and a single scratch row. They formerly cloned the whole frame for each enabled pass. The row buffer is shared within a call. It is released on return, so changing resolution, loading a state and switching cartridges need no cache invalidation. Scaled exact output uses a different path. A serial worker writes straight into s.pixels and clears dark margins, while parallel workers return one copy of each scanline and duplicate it during placement.

These are pixel payload sizes from the code. They exclude allocator overhead, other buffers and any extra capacity.

| Operation | 0.21.7.21 | 0.21.7.22 |
| --- | ---: | ---: |
| 320 × 240 normal graphics with all three filters, cumulative new scratch | 921,600 bytes | 1,280 bytes |
| 640 × 480 scaled exact, serial output temporary | 1,228,800 bytes | 0 |
| Same picture, worker output temporaries combined | 1,228,800 bytes | 614,400 bytes |
| Gamma lookup with six active workers and no noise | 98,304 entries | 256 shared entries |
| Gamma lookup with noise and six active workers | 98,304 entries | 16,384 shared entries |
| Texture cache plus TMEM cloned per serial list part | 69,632 bytes plus metadata | 0 |
| Widened command per triangle per worker or card packing pass | 64–352 bytes | 0 |

The renderer still keeps independent texture state for concurrent workers. The owner takes back the first worker’s state after stores and larger-image copies finish. The CPU and GPU command packer both borrow the same 32-bit packet layout. No shader changes, CPU timing changes or new save fields. The normal filter mask, exact edge-repair buffers and worker colour/depth allocations still exist. Blood’s Windows profiler does not expose runtime allocation counts. A measured process peak includes cartridge loading and cannot isolate these buffers.

Validation passed 417 Windows release tests including 12 generated reference pictures from 0.21.7.21. Check and lint passed. All 16 demos matched at 120 frames. On the RTX 4080 Laptop GPU all 40 generated comparisons reported zero differing dots. Both Accu64 runs reproduced every previous row, status, value, timing bound and completion frame. The full ledger below still applies. The expanded score stays at 73.64%.

### Comparison protocol

The reference executable matched the installed 0.21.7.21 hash. Run both versions on the same PC in pairs. Alternate which version starts first. Each executable has its own profile from the same 14 loadable inputs and generated scenes. The out-of-range input was omitted. No guest clock, shader or threading settings changed. Cases A, B and C are the same private cold boots as below, identified by the original whole-run checksums. Time 600 frames after 60 warmup frames. Exclude the initial Ion Run pair that overlapped auxiliary compiler profiling and replace it with a clean pair. No game input, saves or Drive connection are required for the generated demo.

A third, separately profiled build isolated the video changes. In a single serial parts pass, VI time in microseconds for 0.21.7.21 / video changes only / all changes was 3048 / 2537 / 2619 for A, 1475 / 1220 / 1239 for B and 1447 / 1140 / 1148 for C. Deferred rendering time in the same order was 2693 / 2584 / 2578, 5660 / 5716 / 5814 and 2120 / 2075 / 2071. These single samples support a smaller VI cost. They do not establish an independent speed gain for triangle decoding. Keep the packet and draw-state changes for the removed allocations and copies. Further work on job pools or texture-page deduplication needs independent measurements and aliasing tests.

### Paired results

Read each pair as 0.21.7.21 → 0.21.7.22. Each timing and process peak is the median of three run-level measurements per version. The last column sums missed budgets over 1,800 measured frames per version. Compare these side by side, since system load differs from the original run below.

| Case | Mode | Mean µs | p95 µs | Peak KiB | Frames over budget |
| --- | --- | ---: | ---: | ---: | ---: |
| Ion Run | quick | 1757 → 1743 | 2036 → 2032 | 24148 → 24116 | 0 → 0 |
| Ion Run | exact | 1995 → 1922 | 2323 → 2195 | 24544 → 24508 | 0 → 0 |
| Ion Run | crew | 1931 → 1973 | 2152 → 2213 | 26656 → 26628 | 0 → 0 |
| A | quick | 3501 → 3333 | 7106 → 6889 | 56880 → 56832 | 0 → 0 |
| A | exact | 5842 → 5490 | 9706 → 9305 | 59704 → 59528 | 1 → 2 |
| A | crew | 2428 → 2409 | 4174 → 4209 | 62164 → 61676 | 0 → 0 |
| B | quick | 8047 → 7894 | 17412 → 17153 | 57708 → 57700 | 216 → 188 |
| B | exact | 11282 → 10982 | 18408 → 18183 | 59612 → 58404 | 233 → 217 |
| B | crew | 6746 → 6719 | 9517 → 9651 | 61360 → 60992 | 3 → 3 |
| C | quick | 4620 → 4448 | 12002 → 11985 | 106232 → 106224 | 2 → 1 |
| C | exact | 6316 → 6019 | 11666 → 11307 | 106228 → 106228 | 0 → 0 |
| C | crew | 4223 → 4228 | 7221 → 7228 | 106228 → 106228 | 0 → 0 |

Across A, B and C, serial exact mean frame time improved by 6.0%, 2.7% and 4.7%. Quick means also fell. Crew means were within 1% for those inputs, with slightly higher p95 in each. Ion Run crew mean rose 2.2%. No general parallel speedup is established. Serial exact peak working set fell by 1,208 KiB for B and stayed flat for C. Three runs cannot resolve small differences reliably. Investigate worker scheduling and the cost of duplicating rows during placement before changing the worker count.

All 100 reports matched the corresponding 0.21.7.21 picture and audio hashes, skips, short frames, trims and reserved-instruction counts. This includes diagnostic passes, the intermediate VI build, the excluded initial demo runs and the control that stalls. The latter still has 424 short frames and is excluded from performance results. No sustained gameplay or listening test was performed.

## Reproduce 0.21.7.21

Use Windows x64, Blood 0.0.25, a release build and a fresh private working directory. The commands below are arguments to Blood Arcade.exe. Run from the executable directory and wait for each process to exit. Archive the latest report privately between commands. Do not run two writers at once. Keep ROMs, game names, profiles, private reports and local paths out of Git. Ask before fetching external tests or using games again.

| Arguments | Output and purpose |
| --- | --- |
| `--regress demos 120 120` | Regression/latest-demos.txt and numbered results. Repeat with the earlier run number as the fourth argument after the switch. Check all 16, including video, audio and warnings. |
| `--bench64 quick 600 60` | Regression/bench64.json. Cold-boot Ion Run, warm up for 60 frames, measure the next 600 with normal graphics. |
| `--bench64 exact 600 60` | Same input, serial exact graphics at 1x. |
| `--bench64 crew 600 60` | Same input with the normal exact worker pool, capped at six for native drawing. |
| `--bench64 parts 600 60` | Instrumented exact serial frame. Compare checksums with exact. |
| `--accuracy64 "path-to-pinned.z64"` | Read Regression/accuracy-latest.txt, then the indicated per-revision report. Wait for a completed header and rows. |
| `--card-check` | Card.local.txt. Verify the adapter, 40 scenes, nonempty work and final difference count. |

Append a quoted local cartridge path to any bench command for a private cold boot. No buttons are pressed. Use a fixed round order, repeat with order reversed and compare identical guest input. Retain the same ROM revision privately. Test interactive gameplay separately. The benchmark does not restore saves, connect to Drive or measure host presentation, controller latency or audible output.

The timer surrounds the emulation frame only. Mean, nearest-rank p50/p95/p99 and maximum are microseconds. FPS is uncapped throughput. The slowest 1% metric is the reciprocal of the mean duration of the slowest rounded-up 1% of frames. The budget is 50 or 60 Hz. Process CPU and wall totals include checksumming. Peak working set covers the process lifetime, including loading. Short frames count emulated audio shortages after warmup. The rolling picture and PCM checksums include warmup. These are regression indicators, not collision-proof equivalence tests. Require Complete and the requested sample count.

The parts pass splits CPU, RSP, inline drawing and events together (core), deferred RDP work (flush), VI output (video) and PCM finish. Times are per-frame averages. Keep benchParts in step with ultraFrame. Do not interpret core as CPU-only or time parts as a production speed result. GPU timings in card-check are a separate workload.

Use a fresh compiler profile per variant. Build with `blood build --release --pgo generate=Regression/pgo -o train.exe` into an empty profile directory, exercise both graphics modes and generated scenes, merge with the matching LLVM tool using `llvm-profdata merge -o Regression/native.profdata Regression/pgo`, then build with `blood build --release --pgo use=Regression/native.profdata -o "Blood Arcade.exe"`. Check the profile warnings. Keep the workload and power settings fixed. Profile-free builds are useful for checking correctness.

## Windows baseline on 31 December 2026

Blood 0.0.25 release, freshly trained profile, i9-13900HX and RTX 4080 Laptop GPU. Training used 150 frames per mode on 14 loadable local inputs plus generated graphics tests. Another candidate was outside the supported size range. The full suite passed 414/414, check and lint passed, and all 16 demo regressions matched a fresh 0.21.7.20 control over 120 frames. The unprofiled and final builds produced byte-identical Accu64 reports.

All native benchmarks use 60 warmup frames followed by 600 measured frames. Times below are microseconds per frame. Ion Run has three repetitions, shown individually. A, B and C are anonymised private cold boots measured once per mode. Each row uses the same guest input across modes. Crew is the existing parallel exact renderer with up to six workers. The last three columns come from a separate instrumented exact run. Values include scheduling variability. Do not compare them directly to the earlier eleven-game scripted runs.

| Case | Quick mean | Exact mean | Crew mean | Exact p99 | Crew p99 | Exact late | Crew late | Core | Flush | VI |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ion Run 1 | 1634 | 1920 | 1907 | 2461 | 2360 | 0 | 0 | 1129 | 302 | 299 |
| Ion Run 2 | 1527 | 1721 | 1790 | 2095 | 2477 | 0 | 0 | 1145 | 311 | 312 |
| Ion Run 3 | 1547 | 1892 | 1836 | 2839 | 2237 | 0 | 0 | 1348 | 347 | 344 |
| A | 3011 | 5238 | 2170 | 9907 | 3934 | 0 | 0 | 461 | 2467 | 2805 |
| B | 7331 | 10366 | 6542 | 21125 | 12505 | 34 | 0 | 3658 | 5044 | 1315 |
| C | 4093 | 5770 | 4042 | 13747 | 7637 | 0 | 0 | 2394 | 1804 | 1240 |

Exact, crew and parts produced identical whole-run picture and sound checksums per input. Normal graphics matched the 0.21.7.20 control in all four private cases. A fourth input is excluded above because it went blank after 235 frames on the control and recorded 424 short audio frames in every measured mode. A longer control run was still blank at frame 1,800. The three listed cases had no short audio in the measured window. Neither long gameplay nor audible output was assessed.

Case B missed 34 of 600 frame budgets in serial exact and zero in crew. Its deferred drawing averaged 5.044 ms in parts. In A the VI stage took 2.805 ms. Start with VI buffer reuse and deferred drawing allocations, keeping them separate. A timing profile identifies where to investigate. It does not establish that allocations caused the delays.

On the RTX 4080 Laptop GPU, 40 generated card-check comparisons at 2x to 4x had zero differences. Eleven reported zero lit output pixels. The mean reported software time was 5.635 ms, graphics card time 3.462 ms and packing 0.563 ms. These are last-iteration samples from synthetic scenes with readback. They do not measure GPU utilisation or end-to-end gameplay.

## Accuracy ledger

Use the published artifacts of [8a194410](https://github.com/rcombs/Accu64/actions/runs/47054488257) and [62972f5](https://github.com/rcombs/Accu64/actions/runs/53008253350). Verify the artifact digest. Record newer upstream suites separately. audit64.blood validates the pinned ROM size and CRC, boots the unchanged exact serial core, waits for the default suite summary, then reads the cached result table using matching ELF symbols. It never writes guest memory. The 36,000-frame limit yields a timeout, never a score. A new build needs verified symbol addresses, row layout, skip rules and a new pin. Never apply an old layout by filename.

| Revision | Frame | Passed | Failed | Default skips | Pending | Exact match / different | Timing in / out | Observed / missing | Expected / other faults |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 8a194410 | 717 | 260 | 0 | 0 | 0 | 173 / 0 | 12 / 0 | 74 / 0 | 1 / 0 |
| 62972f5 | 10379 | 1137 | 407 | 279 | 0 | 929 / 214 | 207 / 193 | 256 / 1 | 75 / 0 |

Expanded score **73.64%** using passed divided by passed plus failed. There are 1,823 rows in total. Count each ID once. A timing row can also pass an exact check. Of 193 timing failures, 162 have an exact match and 31 are timing-only. ID 282 is both the missing observation and an exact failure. Keep the skip set fixed and report new skips. See [upstream scoring](https://github.com/rcombs/Accu64/blob/62972f5/src/report.c) and the [test index](https://github.com/rcombs/Accu64/blob/62972f5/docs/test-index.md).

The index below groups **all failed IDs** by the upstream callback directory. This describes where a failure is measured. Several groups can share a cause. Compare the full per-ID reports privately, including changed values and new failures even when the score improves.

### rdp (65)

- **Exact** 305, 309, 1038, 1040, 1137, 1138, 1139, 1140, 1141, 1142, 1143, 1144, 1147, 1152, 1153, 1154, 1156, 1157, 1158, 1161, 1163, 1403, 1404, 1405, 1410, 1431, 1514, 1573, 1597, 2428, 2431, 2443, 2476, 2480, 2483, 2485, 2491, 2838, 4013, 4014, 4015, 4026, 4042
- **Timing** 378, 1039, 1131, 1132, 1133, 1146, 1160, 1406, 1464, 1465, 1575, 1587, 1598, 2425, 2426, 2477, 2484, 2492, 4019, 4020, 4037, 4053

### sp (43)

- **Exact** 1034, 1426, 1430, 1508, 1570, 1571, 1596, 2410, 2411, 2474, 2488, 2489, 2490, 2494, 2495, 2525, 2534, 2535, 2537, 2538, 2539, 2540, 2541, 2844, 2856, 4025, 4033, 4041, 4050
- **Timing** 1440, 1492, 2481, 2496, 2500, 2503, 2504, 2536, 4008, 4078, 4079, 4080, 4081, 4082

### dcache (42)

- **Exact** 1589, 2415, 2432, 2434, 2435, 2446, 2448, 2455, 2456, 2457, 2522, 2527, 2843
- **Timing** 35, 1580, 1593, 2413, 2417, 2419, 2424, 2437, 2439, 2441, 2445, 2447, 2449, 2450, 2461, 2464, 2472, 2479, 2502, 2508, 2531, 2680, 2876, 4001, 4064, 4074, 4075, 4076, 4077

### icache (42)

- **Exact** 2414, 2420, 2452, 2459, 2470, 2473, 2533, 2675, 2684, 2687, 2851, 2852, 4038, 4086, 4092, 4093, 4094, 4098, 4099, 4100, 4103, 4104, 4105, 4106
- **Timing** 2466, 2519, 2530, 2543, 2850, 4054, 4055, 4056, 4061, 4062, 4063, 4066, 4067, 4084, 4085, 4088, 4101, 4102

### contention (38)

- **Exact** 385, 389, 390, 391, 395, 1020, 1023, 1024, 1036, 1037, 1438, 2433, 2458, 2468, 2681, 2688, 2689, 2857, 2860, 4021, 4022, 4032, 4040
- **Timing** 804, 805, 822, 823, 882, 883, 1021, 1022, 1026, 1035, 1047, 1576, 2674, 2676, 2677

### rsp (30)

- **Exact** 277, 282, 297, 387, 388, 394, 396, 397, 399, 1027, 1029, 1031, 1043, 1046, 1108, 1112, 1427, 2487, 2542, 2682
- **Timing** 393, 854, 855, 856, 857, 1028, 1030, 2690, 2868, 2869

### memory (27)

- **Exact** 1242, 1579, 2430, 4010, 4087
- **Timing** 781, 789, 798, 799, 910, 911, 916, 917, 946, 947, 952, 953, 958, 959, 964, 979, 980, 1505, 2440, 2512, 2520, 2526

### cpu (23)

- **Exact** 1512, 1590, 2342, 2498, 2847, 4068, 4069
- **Timing** 858, 1010, 1011, 1012, 1013, 1014, 1015, 1016, 1017, 1556, 1577, 1581, 1710, 2465, 2516, 2846

### pi (23)

- **Exact** 2471, 2510, 2683, 2864, 4029, 4034
- **Timing** 1443, 2436, 2451, 2453, 2460, 2478, 2524, 2853, 2854, 2858, 2861, 2862, 2865, 2866, 2867, 4095, 4097

### vi (22)

- **Exact** 1234, 2421, 2422, 2454, 2469, 2475, 2721, 2841, 2855, 2875, 4027, 4043
- **Timing** 379, 381, 384, 1151, 1572, 1583, 2462, 2521, 2528, 4006

### si (18)

- **Exact** 545, 546, 552, 553, 554, 557, 559, 1041, 1042, 2517, 2523, 2871, 4030, 4035, 4047, 4052, 4072
- **Timing** 4065

### cop1 (15)

- **Timing** 700, 702, 704, 706, 708, 710, 712, 714, 748, 750, 752, 754, 775, 777, 796

### rdram (13)

- **Exact** 1525, 1595, 2427, 2497, 2532, 4007, 4023, 4031, 4036, 4039
- **Timing** 1210, 1211, 1217

### ai (5)

- **Exact** 423, 1402, 4028, 4044
- **Timing** 422

### boot (1)

- **Exact** 1355

## Development sequence

Treat these versions as proposed experiments. Follow the measurements and give user-reported faults priority. Keep each change independently reversible and update this page with the evidence for accepting or dropping it.

| Release | Experiment | Evidence to keep it |
| --- | --- | --- |
| 0.21.7.21 | Establish performance and accuracy measurements | Repeated ID-level results, a Windows control run, serial and crew checksums, measured frame times and graphics card verification |
| 0.21.7.22 | Reduce allocations and copying | Compare VI scratch reuse first, then queued job buffers and texture-page deduplication independently. Require identical output and lower p95 or memory pressure across repeats. |
| 0.21.7.23 | Shared bus and instruction refill | Trace the first divergent memory event, model refresh and contention only when needed, and model availability of each instruction word. Verify paired failing and passing neighbours. |
| 0.21.7.24 | Event scheduling | Bound idle skips by the next visible event. Check PI, SI, AI, VI, DP and SP interrupts and all DMA start and completion edges. Preserve ordering around ultraSome. |
| 0.21.7.25 | Multicore RSP on its own branch | Try long independent spans only. Stop at shared memory, DMA, MMIO or interrupt hazards. Fall back to serial where the safe span is unknown. Compare exact state and repeat runs under scheduling stress. |
| 0.21.7.26 | Parallel rasterisation | Predecode draw packets once and bin strips. Keep draw order, TMEM changes, framebuffer feedback, coverage and depth dependencies. Sweep worker counts and measure scheduling cost. |
| 0.21.7.27 | GPU transfer and submission | Measure upload bytes, synchronisation and packing separately. Try rings and dirty uploads in Blood. Keep native CPU output authoritative. Compare colour, copies and depth on actual hardware. |
| 0.21.7.28 | Remaining accuracy failures | Group related IDs by the earliest shared cause. Recheck all passing IDs after every fix. Keep any residual failures visible. |
| 0.22.0 | Consolidation | Repeat cold boots, checkpoint replay, sustained input, audio, frame pacing and all system demos. Publish the actual score with revisions, skips and limitations. |

Longer term, consider a Blood-written native block compiler only after profiling demonstrates sufficient CPU cost. Retain a reference interpreter. Cover exceptions, delay slots, self-modifying code, TLB changes and guest cache visibility before enabling it.

## Follow-up work on memory and rendering

1. Keep the single-row scratch design in vClose. Profile xDrawList colour and depth buffers and largePart texture pages separately before pooling them. Track lifetimes through xStore and largeKeep. Avoid sharing writable memory between workers or capturing scratch in snapshots.
2. Check the phase breakdown on the same private cases and the generated demo. A lower peak working set alone cannot establish fewer allocations. Measure copies before claiming a cause. Preserve the serial path and test the worker path too.
3. Validate every performance change against the original and expanded reports, both graphics modes, all demos and full-run picture and audio checksums for the same mode. Check the new run actually finished. Preserve older runs privately before launching another.
4. For accuracy changes, build a minimal generated fixture and record the hardware evidence and intentional differences. Recheck nearby passing cases and previously sensitive IDs 399, 964, 1146 and 2525. Do not rebaseline a discrepancy merely because it is repeatable.
5. If an input has repeated short audio or appears stalled, check a frame sequence and diagnostics with permission before using it for speed comparisons. CPU or GPU speed cannot be inferred from a stopped game.

## 0.21.7.31 checkpoint

From 2e9a8ed on perf/n64-0.21.7.31. See CLAUDE.md for the full validation record. The first six vector logic operations and six aligned transfers are native. RSP task invalidation and short slices have regressions. The new VR4300 compiler is available only through --bench64 cpujit. Compare against jit and exact at the same pace and verify nativeCpuOps before attributing any speed change. Ion Run matched across all three. The expanded score rose by one to 1,157/1,544 (74.94%). No existing passes were lost.

1. Trace AI DMA data and the audio task in Rogue Squadron. Check active gameplay and frame times on the 4x renderer at 200% with permission.
2. Profile vector multiply/accumulate and carry operations. Check intermediate 48-bit accumulator and flags against the interpreter for each new opcode.
3. Investigate refill phase in 700–714 and 748–754, the MDU1 secondary sweep in 777 and mixed packing in 796. Compare all per-ID outcomes.
4. Measure VR4300 block reuse and compilation cost. Require parity on self-modifying code, exceptions and checkpoint reloads before turning it on in the player.

## 0.21.7.32 checkpoint

From e31a49a. Native RSP plans survive task switches, the card gets less work and the window thread is timed. See CLAUDE.md for the record. The accuracy score is unchanged at 1,157/1,544. Open: a timing of the profiled build on the real card, and the second private case, where 185 of 1,200 frames are late because of the processors. The four points of the .31 checkpoint still stand.

## 0.21.7.33 checkpoint

Signal processor programs as AVX2 machine code, a quick way for ordinary floating point, and one stall less in uRun. Conker's Bad Fur Day, 1,200 frames from a cold start at 200%, on the cloud build machine: 95th percentile 38.1 ms before and 29.3 after, with the same picture and sound checksums. uRun is now the largest part of a heavy frame.

## 0.21.8 checkpoint

Sound. Samples are read from memory as they play, resampled to 48 kHz with a 48-point filter, and an 8 KB address fault of the real chip is followed. The high-level sound shortcut is gone. The fourth private input that went blank with 424 short frames under 0.21.7.21 and .22 was stopped by the benchmark itself: it never set the large save chip, so the game refused to go on. `--bench64` sets it now. The accuracy score is unchanged at 260/260 and 1,157/1,544 (1158 and 1242 gained, 39 and 778 lost by a hair).

## 0.21.8.1 checkpoint

FIFA 64 at 4x and 200%. Fewer cuts of a picture, Fast GPU in games that draw every frame, waiting loops of the main processor left out, and a start at the usual pace. Match scenes take about half the time in the cloud build, with identical checksums. The accuracy score is unchanged at 260/260 and 1,157/1,544. Open: a timing on the real card.
