# Blood Arcade: instructions for GPT and Codex

This file is a short handoff. **CLAUDE.md is the full one**: it has the source map and notes on every release. Despite its name it applies to any assistant. Read its first four sections, then the section of the system you are about to change. README.md describes the app for its user.

## Where things stand (0.21.7.25, 1 January 2027)

- Blood Arcade is a retro game library and player for Windows x64. It covers sixteen systems: Game Boy, Game Boy Color, NES, Master System, Game Gear, Mega Drive, 32X, Mega-CD, PC Engine, PlayStation, Super Nintendo, Game Boy Advance, Neo Geo, PC Engine CD, Saturn and Nintendo 64.
- 0.21.7.25 on perf/n64-multicore-rsp-0.21.7.25 follows 6695dad (0.21.7.24). Adds multicore RSP execution on long independent spans in 100% Blood (`ultrapar.blood`, `ultra.blood`, `ultrapartest.blood`). `ultraSomeCrew` checks `ultraParSpan` (active RSP, active CPU, span >= 384 ticks aligned to 96-tick chunks, no pending SP/PI/SI DMA, no imminent AI/Compare/DP-sync IRQ, and adaptive cooldown `f.cool == 0`), then forks `spRunPure` on an isolated `SpWork` copy of DMEM/IMEM + RSP registers while running guarded `uRunPure` with a compact RDRAM/cache undo log (`CpuUndo`) on the main thread. Any RSP COP0/DMA/BREAK/slow op or CPU MMIO/CP0/exception/idle hazard rolls back CPU state (`uRollback`) and falls back to exact serial `ultraSlice`. Serial `ultraFrame` is unchanged.
- 0.21.7.25 passed all 424 Windows release tests (including 3 new multicore RSP parity, hazard rollback, and scheduling stress tests in `ultrapartest.blood`), `blood check --all-errors`, and `blood lint`. All 16 demos matched 0.21.7.24 at 120 frames (0 need review). Ion Run `--bench64 exact` and `--bench64 crew` matched bit-for-bit (`video: 513848636, audio: 531867776`; crew `2,334 µs/frame`, 428 FPS, 0 late). Accu64 `8a194410` stayed 260/260 (frame 716); `62972f5` uses serial `ultraFrame` and was not re-run. Commercial games, PGO and `--card-check` were not run.
- 0.21.7.24 on feat/n64-events-0.21.7.24 follows bac1109 (0.21.7.23). Models the N64 SI read DMA 8-burst progressive publication timeline and event scheduling in Blood (`ultratime.blood`, `ultra.blood`, `ultraporttest.blood`, `ultratest.blood`). `SI_PIF_ADDR_RD64B` writes 8-byte bursts into RDRAM every 220 ticks (`40 + (7 - burst) * 220` before `MI.SI`), advancing `SI_DRAM_ADDR` on each burst while `DMA_BUSY` remains set and `MI.SI` clear, with `siNext` bounding slices in `ultraSome`. `joyTime` distinguishes immediate-terminator (`0xfe` at byte 0: 6,830 ticks) from channel-skip (`0x00...0xfe`: 31,500 ticks) PIF packets. `ultraSome` now bounds every slice by CP0 `Compare - Count` even when not idle. New `UltraTimes` fields (`siRam`, `siRead`, `siWrite`, `siDone`) all have defaults so older snapshots still load.
- 0.21.7.24 passed all 421 Windows release tests, `blood check --all-errors`, and `blood lint`. All 16 demos matched 0.21.7.23 video and audio checksums at 120 frames (including Ion Run exact 600-frame checksums). Accu64 `8a194410` stayed at 260/260 (173 exact, 12/12 timings). Accu64 `62972f5` improved from 1,148 passed / 396 failed (74.35%) to **1,156 passed / 388 failed (74.87%, +8 net; 0 missing observations)**: 9 fixed (`282, 545, 546, 552, 553, 554, 557, 997, 4030`) and 1 regressed vs 0.21.7.23 (`1158`, which had also failed in 0.21.7.22). Commercial games, PGO and `--card-check` were not run.
- 0.21.7.23 on feat/n64-bus-icache-0.21.7.23 follows b6d4ff7 (0.21.7.22). Targets shared RDRAM bus contention and instruction-cache refill timing in Blood (`ultracost.blood`, `ultracache.blood`, `ultracpu.blood`, `ultrarun.blood`, `ultra.blood`). No shader or save format changes.
- I-cache refills (`uPayCode`) now wait for dirty D-cache writebacks (`c.quiet`), track open 2 KiB RDRAM rows (`uOpen`: 43–44 cycles open vs 50–51 closed), align to the 1.5-cycle RCP beat, and overlap multi-cycle integer/FP execution (`uPayExec`/`UFetch.overlap`) on word-7 line crossings. Dirty D-cache evictions (`uPayLine`) check open-row locality for the incoming line first and open the victim row on writeback. Uncached RDRAM reads (`uPayRead`/`uPayFetch`) pass the real physical address, track open vs closed RDRAM rows (`31`/`32` vs `40`/`41`), and wait for active SP DMA (`U_SP_BUS=29`) or RDP (`U_DP_BUS=20`) traffic clamped to remaining duration (`spBusy`/`dpBusy`). Posted writes (`uPayWrite`, `uSetNext`/`uStoreNext`) distinguish SP DMEM/IMEM (`10` cycles), RDRAM word (`16`), and RDRAM 64-bit stores (`+2`).
- 0.21.7.23 passed all 420 Windows release tests, check and lint. All 16 demos ran 120 frames with 0 issues. Accu64 `8a194410` stayed at 260/260 (173 exact, 12/12 timings). Accu64 `62972f5` improved from 1,137 passed / 407 failed (73.64%) to 1,148 passed / 396 failed (74.35%, +11 net: 13 fixed — `804, 805, 946, 947, 952, 953, 958, 959, 979, 980, 1017, 1158, 2508`; 2 regressed — `997` by 5 ticks and `4073`). Commercial games and PGO were not run for this build.
- 0.21.7.22 on perf/n64-memory-0.21.7.22 follows 578f6a0. [N64-ROADMAP.md](N64-ROADMAP.md) has the comparison and remaining work. Normal VI filters share a single scratch row. Keep the original taps when writing in place. Exact serial output must clear its side borders on every line. Parallel workers return one line per pair. Keep the 256-entry and noisy 16,384-entry gamma paths equivalent for noise zero.
- In ultracrew.blood serial parts borrow the live UDraw. Concurrent strips still need independent texture state. Preserve uStale and the order of xStore, largeKeep and returning worker zero’s state. xTriangle borrows the u32 packet in both the CPU and graphics card paths. Run ultramemorytest.blood, both pinned suites, demos and card-check after changes.
- 0.21.7.22 passed all 417 Windows release tests, check and lint. The 16 demos, both Accu64 reports and 40 graphics card cases matched. Serial exact improved in paired tests. Parallel p95 went up slightly. Keep the stalled case out of speed comparisons.
- 0.21.7.21 on perf/accu64-investigation follows GitHub main a456012. Read [N64-ROADMAP.md](N64-ROADMAP.md) before further N64 work. It contains the measurement protocol, all 407 failing IDs grouped by subsystem and the proposed sequence to 0.22.0. No changes to guest timing or renderer. Preserve the existing install. Keep experiments on separate branches.
- Use `--bench64 exact 600 60` with the built-in demo first. Compare quick, exact, crew and parts. Never time a stalled game as a speedup. Keep benchParts in sync with ultraFrame and require exact, crew and parts to match picture and audio checksums. The first 60 frames affect the hashes but are outside every timing average. Archive Regression/bench64.json before the next invocation.
- `--accuracy64` accepts a path to either pinned public test cartridge. Inspect Regression/accuracy-latest.txt and the named report. Expect 260 passes on 8a194410 and 1,137 passes, 407 failures and 279 default skips on 62972f5. ID 282 is already among the failures. Recheck every ID, including skips. Never put test-specific handling into the emulated machine. Ask before fetching new inputs or reusing private games.
- 414 release tests passed on Windows. Check and lint were clean. See CLAUDE.md for the control comparison, local limitations and graphics card check.
- 0.21.7.20 only makes the Nintendo 64 faster: an instruction is taken apart once (uMark in ultracost.blood, UFetch.mark), waiting loops of the signal processor are counted instead of run (spTurns), its plans are kept by content (spRecall). Results are the same bit for bit, and checksums of whole runs are the way to prove that for the next change of this kind. Measure with a profile of its own for every variant, as plain builds point the wrong way.
- 0.21.7.19 lets the memory of the Nintendo 64 renew itself once a line (uRenew, uRenewing), gives fill and copy their measured time (dpPlain) and ends a slice of the main processor when a program starts a chip (s.time.cut). Changes to the order in ultraSome need the eleven-game check as well as Accu64.
- 0.21.7.18 gives cartridge transfers their real time and arrival in pieces (ultracart.blood), follows the line store and restart of the picture output (ultraline.blood) and corrects small times of the main processor (ultracost.blood). A program that reads memory right after starting a transfer sees the old bytes. The original 260 tests of Accu64 have to stay at 173 exact and 12 of 12 timings.
- 0.21.7.17 passes the first Accu64 cartridge of 260 tests without a difference (173 exact, 12 of 12 timings in range, 74 only record a value), and more of the later ones. Registers and timing of nearly every Nintendo 64 chip changed. Run commercial-style programs too after such a change: a ring of lists for the drawing chip while it is held back (dpEnd, dpFreeze) was only caught by games.
- 0.21.7.16 matches all 73 default drawing tests of the public Accu64 cartridge (measured on consoles) with exact graphics. ultrameasure.blood keeps the rules as generated tests. A change to xDraw, xCycle, xLevel, xKey, tapPoint, tapFilter or tTexel also belongs into cardtext.blood.
- 0.21.7.15 gives the main N64 processor the times measured on consoles (ultracost.blood). uRun counts cycles, and both ways through an instruction have to charge the same. A larger picture stays on the graphics card: call paintFetch before looking at s.wide in the player. Eleven commercial games ran 2,100 frames each with it, in both graphics modes.
- 0.21.7.14 draws larger Nintendo 64 pictures on the graphics card (ultracard.blood, cardtext.blood, painter.blood), or beside the game on the processor. Run `--card-check` after any change to the exact drawing, as both have to give the same dots.
- 0.21.7.13 starts Jet Force Gemini: with chip 6105 the startup program leaves sums of the game's first 4 KB in the vector registers of the signal processor (uAddUp in ultra.blood). A game that misses them damages its own code much later. A thread stopped by an impossible instruction is a sign of that.
- 0.21.7.12 adds two extras for N64 games, off at the start: F4 → Resolution (ultralarge.blood draws every list a second time, 2x to 4x) and F7 → Console speed (s.pace). They must never change the memory, saves or the usual picture. The usual result is the reference, and tests check that.
- 0.21.7.11 starts Banjo-Tooie: the answers of security chip 6105 (uAnswer in ultra.blood) and the pieces of the startup program that stay in memory (uScatter). Seen up to the opening story in both graphics modes, not in play.
- 0.21.7.10 starts Yoshi's Story: what security chip 6106 leaves behind (loadUltra), the full sprite matrix (uSprite) and palette numbers without a palette (tTexel). It ran into its first level in both graphics modes.
- 0.21.7.9 gives exact drawing the times measured on a console (tables in ultratime.blood), the status, position and counters of the drawing chip, and the console's stretching of the picture (vStretch in ultrascreen.blood). A start without a list must end with the next end (dpHand), or programs wait for good.
- 0.21.7.8 gives the N64 signal processor the timing of its pipeline (spPlan in ultrafast.blood) and rewrites its quick path with eight lanes at once. Changes to an instruction belong in spGo and in spStep, and a test compares them.
- 0.21.7.7 fills in most of what exact graphics lacked and draws on several cores (ultracrew.blood, ultrascreen.blood). Results must not depend on the number of workers, and a test checks that.
- 0.21.7.6 adds **F4 → Exact graphics** for the Nintendo 64: the game's own graphics program runs on the signal processor (ultrafast.blood) and ultraexact.blood draws with the console's arithmetic. Full accuracy is the user's goal, so read the list of what is missing in CLAUDE.md.
- 0.21.7.5 makes Conker's Bad Fur Day start (ultrabright.blood holds its graphics program) and draws raw lists of the display processor in full quality (ultraraw.blood).
- 0.21.7.4 follows graphics programs that do not cut at the near plane (uNearCut), which brings back the backdrop of Perfect Dark's menus, and shows all lines of European pictures.
- 0.21.7.3 makes Banjo-Kazooie, Paper Mario, Majora's Mask and Perfect Dark start and gives Star Fox 64 its brightness. What each security chip leaves behind matters. See CLAUDE.md.
- 0.21.7.2 adds the caches and 64-bit addresses of the N64 processor (ultracache.blood). Addresses in pc and the control registers are full 64-bit numbers now. Read its section in CLAUDE.md first.
- 0.21.7.1 finishes the open parts of the 0.21.6 plan: floating point errors, all vector instructions, transfer times for controllers, sound and the signal processor, and changes between graphics programs with sprites. New files: ultrafp.blood, ultratime.blood and ultrasprite.blood. Read its section in CLAUDE.md before touching the N64 core. Main holds everything since PR 14, so start from there and not from the older feature branches.
- The 0.21.7 merge combines main at 39977f5 with c800805. Keep ultrarun.blood in sync with ultracpu.blood. Preserve uStale invalidation in the cached texture path. Both triangles and primitive rectangles now use packed depth. Compare old snapshots with fresh starts because the in-memory depth representation changed.
- 0.21.7 on feature/n64-graphics-0.21.7 follows 6869393. N64 changes cover shared edges, primitive depth, framebuffer blending, generated texture coordinates, flat shading, vertex edits, midpoint filtering, scaled backgrounds and paired YUV. See CLAUDE.md for test coverage and limits. Keep comparison runs private and use explicit 0.21.6 run IDs for comparisons with that release.
- 0.21.7 passed 301 release tests, check and lint. All 16 demos and the previous Ion Run recording matched 0.21.6. Both N64 commercial startup runs changed video checksums with identical audio. Check water, shadows, cutscenes and reflections during actual play before claiming a visual improvement for a specific game.
- 0.21.6 on feature/regression-0.21.6 follows local 877c0ad. At that point the two histories were separate. See CLAUDE.md for N64 alignment, overflow, traps, PI completion, RSP comparison and F3DEX2 culling changes. PI copies remain eager.
- F8 → Keep case saves a private checkpoint and input trace. Test demos and Test Games start the universal runner in regression.blood. Use the demos by default. Keep Regression/ private and out of commits and packages. Its reports contain paths and screenshots, unlike F12. Check the last completed run for regressions and inspect changed images. A running status alone cannot verify gameplay.
- All 293 release tests passed with clean check and lint. Windows demo tests matched across all 16 systems twice at 120 frames. F8 export and background replay matched on Ion Run. Ocarina of Time ran 1,320 frames and GoldenEye ran 2,200 from cold starts with zero skipped display commands and zero short audio frames. Test longer gameplay and audio next.
- 0.21.5 on fix/n64-zelda-0.21.5 follows the GitHub feature/zip-deflate-0.21.4 tip c63277e. The separate main at 39977f5 diverged after 592b710. They were reconciled in the 0.21.7 merge. FullSync in a Fast3D list must leave DP completion to the task scheduler. All 286 tests passed and check and lint were clean. Ocarina of Time reached file selection from a fresh boot. Use Details → Restart. Loading a frozen 0.21.4 snapshot repeats the stall. GoldenEye ran 2,200 startup frames with high-resolution output and deferred completion.
- 0.21.4 on feature/zip-deflate-0.21.4 scales the DEFLATE block limit in `zip.blood` (`4096 + limit / 512`) so large N64 and Neo Geo `.zip` cartridges unpack cleanly, fixes `CU1` Coprocessor Unusable (`ExcCode = 11`, `CE = 1`) in `ultracpu.blood` for `libultra` lazy FPU context switching, fixes 32-bit RGBA32 tile row stride and TMEM offset in `ultratile.blood`, handles F3DEX2 `G_MOVEMEM` (`0xDC`) LookAt vectors and `S2DEX` `G_BG_1CYC`/`G_BG_COPY`/`G_LOAD_UCODE` pre-rendered backgrounds in `ultragfx.blood`, adds RSP `LTV`/`STV` transpose (with `LTV` DMEM byte rotation) and `LHV`/`SHV` transfers in `ultrasp.blood` for JPEG background decoding, switches N64 rasterization to 1/16-pixel (`12.4`) subpixel coordinates with canonical clipping, clamped Z writes, and `ZMODE_DEC` tolerance, fixes 1-cycle/2-cycle `G_TEXRECT` fractional 10.2 exclusive bounds and adds native hi-res VI output (up to `640×480`, e.g. GoldenEye's `440×330`) with `VI_V_START`/`VI_Y_SCALE` overscan in `ultradp.blood`/`session.blood`, adds fillrate-based RCP completion pacing in `ultra.blood`/`ultragfx.blood`/`ultrasp.blood`, and adds 2-cycle `TEX1` multi-texturing, hardware LOD mipmapping (`G_TL_LOD` + `LOD_FRACTION`), `PRIM_LOD_FRAC`, RDP additive blending, 4×4 RGB dithering, the VI dither and divot filters, and coverage-based VI silhouette AA. Added nineteen generated regression tests; all 284 tests pass on Windows with clean check and lint.
- 0.21.3 on feature/n64-0.21.3 adds clipping, fog, three-point filtering, embedded RDP triangles and stereo DMA queue changes. Both 0.21.2 resumes ran 600 frames with no short audio frames after an initial backlog trim. GoldenEye showed clouds and a continuous road. Mario resumed by the castle bridge. Inspect F12 audio SP and DMA counts separately from the high-level count. All 265 tests passed with blood test --release --timeout 120. The new filtering and clipping cost speed. The busy Dam scene reached 52 to 58 FPS on Windows, Mario about 60. Check rendering cost, long play, audio quality and remaining edge artifacts next.
- 0.21.2 on feature/n64-0.21.2 corrects palette loading and alternating texture rows. GoldenEye reached a clear dossier portrait on a fresh boot and first-person play from a Dam resume. The CPU fetch translation cache lasts one frame and must be invalidated on mapping changes. Short live samples reached 97 to 99% in the Dam. All 259 tests passed. Check sky, clipping, sustained speed and sound next. See CLAUDE.md for measurements.
- 0.21.0 is on `feature/n64-0.21.0` based on 0.20.0. Try **Nintendo 64 → Ion Run** first. Follow-up 0.21.1 on feature/n64-0.21.1 restored Super Mario 64 through the opening letter and cold-booted GoldenEye 007 to mission selection using the two supplied games. Details → Restart is needed for the old GoldenEye stall. Gameplay and audio still need testing. Leave their games, settings and Drive connection alone. The 0.21.3 release branch includes both the diagnostics and N64 histories.
- 0.20.0 on `feature/diagnostics-0.20.0` adds F8 diagnostics, F3 process CPU/audio, a private replay check, F12 local reports and manual ratings. Add new systems to programAddress, traceInput and the replay regression in diagnostics.blood. Keep recordings in memory and reports free of user content.
- `main` at 0.19.6 (PR 11) was the base for the 0.20.0 to 0.21.3 series. For follow-up changes check the remote and the active feature branch first. Keep unpublished releases intact.
- 0.19.0 is a first, early Saturn with our own BIOS in Blood. 0.19.2 fixes what 74 public homebrew demos showed, and all of them start. 0.19.4 fixes what stopped the first commercial games. Sonic 3D Blast (into Act 1) and Sega Rally (into a race) ran here. CLAUDE.md has the notes under 0.19.0, 0.19.2 and 0.19.4. 0.19.5 clears the old picture where Panzer Dragoon Saga asks for it. The user confirmed Sonic 3D Blast, Sega Rally and Panzer Dragoon Saga. 0.19.6 lets the two pictures of the shape chip change in the same frame a game asks, which fixed the opening and start menu of Dragon Force (run here into its first talks, no battle, and not yet confirmed by the user) and makes menus and movement smoother.
- 0.19.1 fixes three Mega-CD games the user reported. Silpheed was played to the end of a game here. Sonic CD plays on the user's PC. Batman Returns still needs the user's try. 0.19.3 fixes pausing in Silpheed.
- 0.18.2 adds the drawing calls of our System Card (pcdraw.blood).
- 0.18.1 fixes Neo Drift Out going back to its menu before a race, and a seam in shrunken Neo Geo scenery.
- PC Engine CD is new in 0.18.0, with our own System Card in Blood. Only public test programs and our demo Paper Harbour have run, no commercial game. CLAUDE.md has the notes under 0.18.0.
- Neo Geo is experimental. Try **Neo Geo → Sky Relay**. Move with the arrows and fire with Z. F7 selects AES or MVS for the next restart. Metal Slug X, Neo Drift Out, Pulstar and Alpha Mission II start and play here since 0.17.2, at home and as arcade machine. F6 → Neo Geo includes both Start keys (Enter / P) and Select or Coin keys (Shift / Y). The second profile is shared. Ask before borrowing one.
- GBA is experimental. Start with **GB Advance → Comet Cove**. The Windows demo ran at 59.8 FPS with the meter at 100%. The built-in Blood firmware needs no BIOS file. The user reported good graphics in real games and reversed Up and Down in 0.16.0. Version 0.16.1 corrects the GBA keypad conversion. Ask before borrowing one.
- Confirmed by the user in real games: Final Fight CD (Mega-CD), Metal Gear Solid and Tekken 3 (PlayStation), Super Mario Kart (Super Nintendo). NES and Master System games were reported as working too.
- The user confirmed that Star Fox and Super Mario World both start in 0.15.5. The next checks are gameplay, sound and save restoration. Start with Star Fox's first stage to exercise Super FX.
- Not yet reported on: 32X, Virtua Racing, PC Engine cartridges, light guns, SA-1 games such as Super Mario RPG, controller vibration.

## What the user wants

- **Everything in 100% Blood, written from scratch.** No imported emulator cores, no source copied from other emulators, no external renderers or runtime scripts. Public hardware documents are fine.
- Our own start-up programs (BIOS) contain nothing from Sega, Sony, Nintendo, NEC or Hudson: no code, text or pictures. Loading an original BIOS stays an option.
- Region free from the start. Zipped discs stay zipped.
- Programs for the graphics card (GLSL) are allowed for Nintendo 64 pictures. Ask before adding others, as they are not Blood.
- Faults the user reports come before new features. The user likes trying a working Windows build after each step.
- Ask before downloading anything new. Test programs never go into the repo or the app.
- Merge to `main` only when the user asks. Work on a branch with a pull request until then.
- Be plain about what was tested and what was not.

## Private material

Never print, commit or share games, saves, settings, history, `*.local.json`, `google-client.json`, tokens or Drive IDs. .gitignore covers many of these but not every game format, so stage files by name and look at `git status` before each commit. Leave the Google sign-in alone. Never close a running game or overwrite saves. Ask before copying a game for testing, and delete the copy when done.

## Build and test

Blood is a young language and its syntax changes between versions. The project uses **0.0.25**. Do not write it from memory: read `%USERPROFILE%\.agents\skills\blood\SKILL.md` if it exists, or the skill in https://github.com/anomalyco/blood under `skills/blood`, and look at nearby code. `blood guide std` lists library functions.

```powershell
git pull
blood check --all-errors
blood lint
blood test --release
blood build --release -o "Blood Arcade.exe"
```

- On Windows 0.20.0 passed 235 tests, 0.21.0 passed 249 and 0.21.1 passed 255. The N64 suite adds cartridge, CPU, interrupt, RSP, RDP, audio and storage cases.
- All 198 tests passed on Windows for 0.17.1. Of the 202 in 0.17.2, 201 passed on Linux. Of the 210 in 0.18.0, 209 passed there, 211 of the 212 in 0.18.1, 212 of the 213 in 0.18.2, 224 of the 225 in 0.19.0 and 225 of the 226 in 0.19.1 and 226 of the 227 in 0.19.2 and 227 of the 228 in 0.19.3 and 230 of the 231 in 0.19.4 and 231 of the 232 in 0.19.5 and 232 of the 233 in 0.19.6. The OAuth PKCE test requires Windows libraries.
- One test: `blood test --release "exact name of the test"`. While fixing something, repeat only what failed.
- Blood compiles every .blood file below the folder. Do experiments in a copy outside the repo, or a stray file breaks the build.

## Traps that cost time

- **An unsigned subtraction below zero closes the app.** So do other overflows and reads outside a list. Write `(a+256-b)&255`, never `(a-b+256)&255`. Hashes need `@overflow(wrap)`.
- All files share one namespace, `orbit`, so names must be unique across the project. `test` and `move` are keywords.
- A new field in anything saved needs a default, or older saves stop loading. `nes.local.json` and `history.local.json` must not get new fields, because older versions refuse them.
- main.blood reaches a machine only through session.blood. A new system also needs its sidebar place, icon and demo by hand.
- A new shortcut goes into `reservedKey` and `reservedPad`, a new player button into `menuItems`.
- An overlay above the game must go through `noteGlass` when the graphics card draws.

## How to find a fault in a game

This has worked every time so far:

1. Ask for an **F5 quick save** at the fault. It is `Saves\<key>.orbit`. `.resume` is written on leaving the game. Both are JSON with all processor and memory state. On the PlayStation, Super Nintendo, Game Boy Advance, Neo Geo, PC Engine CD and Saturn the first line is a checksum, so skip it.
2. Look at where the processors stand and what they wait for. That was enough for Metal Gear Solid, Tekken 3 and the black screen in Super Mario Kart.
3. If it lasts only a moment, ask for a screen recording and take stills with ffmpeg.
4. If that is not enough, ask to borrow the game and run it without the window. In a copy of the source, add a temporary test that loads it, sets the buttons and steps through it. For the Super Nintendo: `loadSnes(mut s,rom)`, then `s.pad=...` and `snFrame(mut s)` for each frame, with the picture in `s.fixed.pixels`. Write pictures and logs to files, as test output is cut short. File access needs `provide {std.sys.Host} {f()?}` around a function with `needs {std.sys.Fs} fails {std.sys.IoError}`.
5. Log what the game asks a chip and what it gets back. The last Super Mario Kart fault was one wrong status byte.
6. Add a test with made-up data that fails before the fix and passes after it. Never put anything from a game into it.

A save made in an older version can keep the damage of an old fault. Tell the user to use Restart, not Resume or F9, after such a fix.

## Checking Nintendo 64

- The core in ultra.blood starts at the cartridge entry after our own startup routine. ultracpu.blood runs the VR4300 subset, with a quick path in ultrarun.blood. ultrapipe.blood decides the colour of each pixel. ultrasp.blood, ultradp.blood, ultragfx.blood, ultratile.blood, ultraclip.blood, ultrapacket.blood and ultraaudio.blood contain the signal processor, rasterizer and recognised graphics/audio task paths. ultrasave.blood and ultrastate.blood handle persistent storage and snapshots.
- Ask for the name, region, symptoms and F12 report. F12 replaces Diagnostics.local.txt beside the app. Its PC trace and device counters help separate startup, interrupt, graphics and sound faults. F8 replays up to 600 frames locally. Request an F5 state only if needed. Ask before borrowing any game.
- Use the original generated Ion Run cartridge or generated fixtures. Test from a fresh boot and a checkpoint. Never add a game patch. See CLAUDE.md for current limits.

## Checking Neo Geo

- The player uses Core.Neo and the shared 68000/Z80 machine in Session.mega. Leave Mega.size at zero and Sega.board at 9. Inspect neo.blood for the bus and neobios.blood for the firmware. Never import BIOS code.
- For a headless check load a .neo image with `loadNeo(mut g,rom)`, choose the machine with `neoMode(mut g,true)` for MVS, then call `neoFrame(mut g)`. For a ZIP use `unpackGame` first. Use g.neo.pixels and g.side.fixed.pcm for output. Look at both PCs, g.neo.unknown, interrupt bits and RAM offsets FDAE and FDAF for a stall.
- The first loader supports ordinary unencrypted cartridges and single-game chip ZIPs. Special boards, encrypted or parent-dependent games and Neo Geo CD are outside this version. Check sound, startup and actual gameplay with a user-approved game next.

## Checking Game Boy Advance

- `gba.blood` holds the bus and scanline schedule. `arm7.blood` runs ARM and Thumb. `gbabios.blood` implements high-level firmware in Blood. For a stall, check r15, ps, halt, waiting, unknown, IE, IF, IME and the IRQ vector at 03007FFC. Use Restart after a firmware fix.
- For a headless check call `loadGba(mut g,rom)`, set `g.pad` to player button bits, then call `gbaFrame(mut g)`. Inspect `g.pixels` and `g.fixed.pcm`. Clock input uses Windows epoch seconds. Keep the ROM and the audio queue out of snapshots.
- Timing is approximate. Link play, sensors, some firmware services and clock writes are missing. Check real games for sound, interrupt waits, saves and resume before making broader compatibility claims.

## Making a release

1. Change the version in package.blood, main.blood (two places) and the title of README.md. Update CLAUDE.md (current release, history, number of tests, a section on what was learned) and this file.
2. Run check, lint and all tests, then build, start the program and play a demo.
3. Pack a ZIP with every .blood file, README.md and `Blood Arcade.exe`, and look at its contents.
4. The user's test copies are in `%USERPROFILE%\Saved Games\Blood Arcade 0.5.3`, one program per version, such as `Blood Arcade 0.21.0.exe`. Put a new one beside them and leave `Saves`, `orbit.ini` and the JSON files as they are.

## Ideas for what comes next

None of these has been asked for yet, so let the user choose.

- Try more real games on each system and fix what turns up. This helps most.
- The rarer Super Nintendo chips: CX4 (Mega Man X2 and X3), S-DD1 (Star Ocean), SPC7110 and DSP-2 to DSP-4. The library names the chip and refuses such games for now.
- Saves kept in step through Google Drive. This needs a wider permission than today's read-only one, and a rule for conflicts.
