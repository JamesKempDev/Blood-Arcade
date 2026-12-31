# N64 performance and accuracy roadmap

Start with [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md). This is the cross-agent plan for work after 0.21.7.20 (a456012). The 0.21.7.21 branch is `perf/accu64-investigation`. The next experiment is **0.21.7.22**. Check the current branch and upstream before changing anything. Preserve the old installation and any uncommitted work. Use a separate worktree and keep changes off main until the user requests a merge.

The target is 100% on every applicable default Accu64 test, with the best sustainable frame times we can get on real workloads. Keep all new work in Blood. Ask before adding any shader or other language. The existing graphics card path includes shader code. No test detection in emulation, timing values fitted to IDs, skips to boost scores, game patches, imported cores or changes to guest clock speed. The optional result reader lives outside the emulator.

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

## How to start the next change

1. Read ultradp.blood, especially vOpen, vClose and the filter passes. Count full-frame copies and scratch bytes by size. First trial a pair of private reusable buffers. Keep them out of snapshots and rewind history. Test resolution changes and reset between games.
2. Check the phase breakdown on the same private cases and the generated demo. A lower peak working set alone cannot establish fewer allocations. Measure copies before claiming a cause. Preserve the serial path and test the worker path too.
3. Validate every performance change against the original and expanded reports, both graphics modes, all demos and full-run picture and audio checksums for the same mode. Check the new run actually finished. Preserve older runs privately before launching another.
4. For accuracy changes, build a minimal generated fixture and record the hardware evidence and intentional differences. Recheck nearby passing cases and previously sensitive IDs 399, 964, 1146 and 2525. Do not rebaseline a discrepancy merely because it is repeatable.
5. If an input has repeated short audio or appears stalled, check a frame sequence and diagnostics with permission before using it for speed comparisons. CPU or GPU speed cannot be inferred from a stopped game.
