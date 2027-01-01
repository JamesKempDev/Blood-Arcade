# Blood Arcade — Technical Handoff (0.21.7.33, 1 January 2027)

0.21.7.33 follows 0.21.7.32 in the same pull request. See its section at the end of CLAUDE.md. Next: how Conker runs on the real PC, then the flicker in World Driver Championship and Banjo-Tooie stalling on load.

0.21.7.32 follows e31a49a. See its section at the end of CLAUDE.md. Next: time the profiled build with `--window64 standard 1200 CARTRIDGE` on the real card with nothing else running, then look at the late frames that spend their time in Core. The .31 notes follow.

Current branch perf/n64-0.21.7.31 starts at 2e9a8ed. See the .31 sections of CLAUDE.md and N64-ROADMAP.md first. All 442 tests passed and all 16 demos matched. Accu64 is 260/260 and 1,157/1,544. The .30 investigation below is historical.

- A cold trace located the Rogue Squadron stall in stale native IMEM after speculative plan recall. Restart cold. Verify audible output next.
- The RSP now compiles six logical and six aligned transfer instructions. The VR4300 prefix compiler is opt-in through --bench64 cpujit. Continue profiling before enabling it.
- Case 775 now passes with signed-zero ADD.S timing and SI burst contention preserves 997. Case 777 includes integer multiply and divide tests. Inspect its detailed report before changing DIV.S.

## Historical handoff for 0.21.7.30

Use this document alongside `CLAUDE.md`, `AGENTS.md`, and `N64-ROADMAP.md` to pick up directly from `origin/main` at `336d05f` (**0.21.7.30**).

---

## 1. Current State

- **Repo**: `https://github.com/JamesKempDev/Blood-Arcade` (public)
- **Branch / Tip**: `origin/main` at `336d05f` (**0.21.7.30**)
- **Language / Toolchain**: Blood `0.0.25`, Windows x64 (`Clang` + Windows SDK)
- **Verification status at `336d05f`**:
  - `blood check --all-errors`: clean
  - `blood lint`: 0 findings
  - `blood test --release --timeout 120`: **435 / 435 passed**
  - `--regress demos 120 120`: **16 / 16 systems matched** (`0 need review`)
  - Ion Run `--bench64 exact` vs `--bench64 jit`: **bit-identical** (`video: 513848636`, `audio: 531867776`, `2,101 µs/frame`, `475 FPS`)
  - Accu64 `8a194410`: **260 / 260** (100%)
  - Accu64 `62972f5`: **1,156 / 1,544** (**74.87%**, `388` remaining failures, `279` default skips, `0` missing observations)
- **Release binary convention**: Track and push the release executable at `Downloads/Blood Arcade.exe` (`!/Downloads/*.exe` in `.gitignore`). Also copy versioned builds (`Blood Arcade <ver>.exe`) to the user's test folder without touching `Saves`, `orbit.ini`, or `*.local.json`.

---

## 2. Recent Releases Already Merged to `main`

| Version | Commit | Summary |
|---|---|---|
| **0.21.7.23** | `bac1109` | N64 shared RDRAM bus contention, I-cache open-row refill & word-7 overlap, dirty D-cache eviction row order, posted write timing (`ultracost.blood`, `ultracache.blood`, `ultracpu.blood`, `ultrarun.blood`). Accu64 `62972f5`: 1,137 → 1,148 (+11). |
| **0.21.7.24** | `6695dad` | Progressive 8-burst SI read DMA timeline (`siElapsed`/`siNext`), immediate-terminator vs channel-skip `joyTime`, active `Compare - Count` slice bounding (`ultratime.blood`, `ultra.blood`). Accu64 `62972f5`: 1,148 → 1,156 (+8). |
| **0.21.7.25** | `bcbf7ce` | Multicore N64 RSP on long independent spans (`ultrapar.blood`, `ultra.blood`): isolated `spRunPure` + guarded `uRunPure` with `CpuUndo` rollback. |
| **0.21.7.26** | `00df9ee` | Predecoded draw packets & 16-line strip binning (`XPlan`, `xStripMask`, `xPlanPart`, `xDrawPlanned`) in `ultracrew.blood` and `ultralarge.blood`. Moved tracked `.exe` to `Downloads/Blood Arcade.exe`. |
| **0.21.7.27** | `cc21234` | 100% Blood in-app updater (`upgrade.blood`, `upgradetest.blood`, **Settings → Updates**): checks `raw.githubusercontent.com/.../main/package.blood`, streams `Downloads/Blood Arcade.exe` incrementally, verifies PE `MZ` + size, atomically swaps via `MoveFileExA` + relaunches via `ShellExecuteA`, cleans `.old`/`.new` on startup. |
| **0.21.7.28** | `c3b04da` | Fixed latent `uRollback` I-cache (`c.code`) and `s.fcr` restoration bug in `ultrapar.blood`; enabled multicore RSP for boosted `pace >= 4`; added inline RSP fast-path for `LBV`, `LHV`/`SHV`, odd `LWC2`/`SWC2`, and unaligned DMEM `LW`/`SW` in `ultrafast.blood`. |
| **0.21.7.29** | `bd5925a` | Added **Fast GPU** mode (`F4 Graphics → Fast GPU`, `xSkipPart` in `ultracrew.blood` skips 1x CPU software RDP when GPU 2x–4x owns the target); added Phase 1 **100% Blood native Windows x64 RSP JIT** (`ultrajit.blood`, `ultrajittest.blood`) for scalar ALU, shifts, big-endian DMEM loads/stores, and branches/loops; exponential fallback backoff (`f.coolStep`) in `ultrapar.blood`; zero-copy GPU pack upload in `painter.blood`. |
| **0.21.7.30** | `336d05f` | Hotfixed `ultrajit.blood`: moved `JR`/`JALR` saved target from `r10d` → `r11d` (avoiding clobber by `LH`/`LHU`/`SH`/`LW`/`SW` delay slots), handed full remaining slice (`0xffffffff`) to `spGo` on vector/port ops instead of 1-op thrashing, and made `jitSyncImem` O(1). |

---

## 3. Priority Workstreams Next

### Workstream A: Heavy 3D N64 Performance (e.g., Conker's Bad Fur Day at 4x + 200% boost)
**Measured bottleneck** on a heavy 3D PAL scene (`640×576`, `4x` = `1280×1152`, `827,385` RSP ticks/frame = 88% of frame in RSP, `91,445` RDP words/frame):
- **RSP (`spUs`)**: `13.7 ms` (**53%** of CPU frame) — 16,864 calls/frame, dominated by vector math & vector loads/stores interleaved with scalar ops.
- **VR4300 CPU (`cpuUs`)**: `5.8 ms` (**22%** of CPU frame) — 3.75M cycles/frame at 200% boost.
- **1x Software RDP (`flush1xUs`)**: `3.8 ms` (**15%**) — already skippable via **F4 → Fast GPU** when 2x–4x GPU is on.
- **4x GPU packing (`cardPack`)**: `2.2 ms` (**8%**) — overlaps with CPU/RSP.
- **OpenGL 4x compute shader (`paintAll`)**: runs synchronously on the main thread after `advanceCrew` (91k RDP words at `1280×1152`).

**Concrete next steps**:
1. **Phase 2 of `ultrajit.blood` — Native x64 SSE2/AVX2 RSP Vector Ops**:
   - Currently `ultrajit.blood` only compiles scalar instructions and falls back to `spGo` on vector ops. Because vector-heavy microcodes interleave scalar + vector ops every few instructions, compiling the hot vector ops natively inside `ultrajit.blood` is the biggest single win.
   - `s.rsp.v` is `[i32; 256]` (32 vector regs × 8 lanes × 4 bytes = 32 bytes/reg, already passed in `r8`).
   - Add `acc` (`*i64`, 8 lanes) and `flags` (`carry`/`cond`/`extra`) pointers to `Jit.call` (or pack into `state`), and emit SSE2/AVX2 for the hottest ops first: `LQV`/`SQV`/`LDV`/`SDV`/`LLV`/`SLV`, `VMULF`/`VMULU`/`VMUDN`/`VMUDH`/`VMACF`/`VMACU`/`VMADN`/`VMADH`, `VADD`/`VSUB`/`VADDC`/`VSUBC`, `VAND`/`VOR`/`VXOR`/`VLT`/`VEQ`/`VNE`/`VGE`/`VCL`/`VCH`.
   - Keep `ultrajittest.blood` testing every new vector opcode bit-for-bit against `spStep`/`spRun`.
   - **Watch out**: Keep `spGo`'s own hot loop clean (adding `spLanes` inside `spGo`'s `match` caused LLVM register spilling earlier; always benchmark before keeping `spGo` changes).
2. **Phase 3 — Blood Native x64 VR4300 JIT** (or PGO-trained release builds):
   - Follow `N64-ROADMAP.md` for PGO (`blood build --release --pgo generate=...` → `llvm-profdata merge` → `blood build --release --pgo use=...`) for a free ~15–25% speedup with zero accuracy changes.
   - Longer term: native x64 basic-block compiler for VR4300 (`uRun`) retaining the reference interpreter for exceptions, TLB changes, and self-modifying code.

---

### Workstream B: Star Wars: Rogue Squadron Boot Stall
**What we already proved from the user's save state**:
- Boots cleanly past CIC into the N64 OS scheduler (`osMemSize = 0x00800000`, VI configured `0x3206`, `viOrigin = 0x6DD280`).
- Audio RSP tasks run continuously every frame (`audioSp` increments every frame, `ev[4] SP` fires normally).
- Main game thread (`0x80158E90`, `prio=10`) submits its first graphics task and blocks on `osRecvMesg(0x8010ED20, NULL, OS_MESG_BLOCK)`.
- Producer thread (`0x80111410`, `prio=122`, code at `0x80016330..0x800163B8`) registers `OS_EVENT_DP` (event 9) → `0x8010E938`, waits on `0x8010E938`, and sends to `0x8010ED20` upon DP completion.
- **Root symptom**: `DPC_START`, `DPC_END`, `DPC_CURRENT`, `DPC_STATUS`, and `dp.commands` are all **`0`** (`s.time.opens = false`, `s.time.awake = false`). The Factor 5 graphics RSP task ran (the scheduler cleared its pending flag at `0x8011D220`) yet **never wrote `DPC_END`**, so `DP_FULL_SYNC` (`OS_EVENT_DP`) never fired and the main thread deadlocked.
- **Next step**: Ask the user for permission / a local copy in `Games\` to trace frame 0 → stall headlessly and log every `SP` task launch (`OSTask` type/ucode/DMEM/IMEM), `SP_STATUS`, `DPC_*` write, and any unsupported RSP/CPU opcode during the first graphics task.

---

### Workstream C: Accu64 (`62972f5`) Remaining 388 Failures
Current score: **1,156 passed / 388 failed (74.87%)** (`8a194410`: **260 / 260**).

Breakdown of remaining failures by subsystem:
- `rdp`: 65 | `sp`: 43 | `icache`: 42 | `dcache`: 41 | `contention`: 36 | `rsp`: 29 | `pi`: 24 | `cpu`: 22 | `vi`: 22 | `memory`: 19 | `cop1`: 15 | `rdram`: 13 | `si`: 11 | `ai`: 5 | `boot`: 1.

**Highest-leverage next targets**:
1. **COP1 (15 failures — clean, self-contained in `ultracost.blood`)**:
   - `700, 702, 704, 706, 708, 710, 712, 714` (`LW/LWC1/LD/LDC1 invalid/clean x2`): actual `4817`, expected `[4819..4821]` (off by 2–4 clocks).
   - `748, 750, 752, 754` (`invalid-hot x2`): actual `4300`, expected `[4302..4304]` (off by 2–4 clocks).
   - `775` (`MUL.S independent-NOP x2`): actual `3268`, expected `2756` (signed-zero `MUL.S` short-path / ZSU1).
   - `777` (`DIV.S independent-NOP x2`): actual `10`, expected `9`.
   - `796` (`COP1 16.16 matrix packing`): actual `310`, expected `[480..1060]`.
2. **SP (43) + RSP (29) = 72 failures**:
   - SP DMA row geometry (`1440`), CPU I/O full & FIFO address (`1034, 1426, 1430`), DMA read bank eligibility/publication (`2489, 2490, 2494, 2495`), RSP IMEM fetch vs queued DMA (`387–399, 1046`), and `rsp.irq.fullsync-after-sp2` (`297`) — note that `297` and the SP/DP interaction may also shed light on Factor 5's Rogue Squadron stall!
3. **RDP (65 failures)** and **I-cache / D-cache / Contention (119 failures)**.

---

## 4. Essential Rules & Commands

- **100% Blood from scratch**: No imported emulator cores, no external runtime scripts, no new shaders without asking.
- **Keep `ultraFrame` (serial exact) untouched** by JIT / Fast GPU / multicore paths so Accu64 and deterministic replay stay authoritative.
- **Never commit or print private material**: ROMs, saves, settings, `Regression/`, `Card.local.txt`, `*.local.json`, tokens, or Drive IDs. Stage files by name and check `git status -sb`.
- **Merge to `main` only when the user asks**; push feature branches and open PRs until then.
- **Standard validation**:
  ```powershell
  blood check --all-errors
  blood lint
  blood test --release --timeout 120
  blood build --release -o "Blood Arcade.exe"
  Start-Process -Wait -FilePath ".\Blood Arcade.exe" -ArgumentList "--regress","demos","120","120"
  Start-Process -Wait -FilePath ".\Blood Arcade.exe" -ArgumentList "--bench64","exact","600","60"
  Start-Process -Wait -FilePath ".\Blood Arcade.exe" -ArgumentList "--bench64","jit","600","60"
  ```
- **Blood traps to remember**:
  - Unsigned subtraction below 0 panics (`(a + 256 - b) & 255`, never `(a - b + 256) & 255`); use `@overflow(wrap)` where wrapping is intended.
  - `Win` GUI subsystem builds return immediately in PowerShell unless invoked with `Start-Process -Wait`.
  - x86-64 REX prefix rule in `ultrajit.blood`: never encode `AH/CH/DH/BH` in any instruction with a REX prefix (`0x40..0x4F`), and never clobber `r11d` inside `emitScalar`.
  - Keep `spJit` and runtime-only GPU handles out of `@derive(std.Json)` snapshot structs; new saved fields must have defaults.
