# Blood Arcade — development handoff

## Start here

Blood Arcade is a native Windows x64 retro game library and player for Game Boy, Game Boy Color, NES, Master System, Game Gear, Mega Drive, 32X, Mega-CD, PC Engine, PlayStation, Super Nintendo, Game Boy Advance, Neo Geo, PC Engine CD, Saturn and Nintendo 64. The current version is **0.23.1**. Read README.md for the user-facing controls, setup and compatibility notes. Start with `git status -sb`, `git log -1 --oneline` and `package.blood`.

The 0.5.1 baseline was pushed to main as fe252eb. The 0.5.2 changes follow it on main as cff7f77, then the 0.5.3 controls, 0.5.4 controller menu, 0.5.5 library, 0.6.0 NES, 0.6.1 NES additions, 0.7.0 Sega systems, 0.8.0 Mega Drive, 0.9.0 add-ons, 0.9.1 disc loading, 0.9.2 Mega-CD message fixes, 0.9.3 sound fixes and 0.10.0 saves, sound chips, light guns and PC Engine, 0.11.0 graphics card support, 0.12.0 PlayStation, 0.12.1 a Drive page fix, 0.13.0 7z archives, 0.13.1 a PlayStation thread fix, 0.13.2 a memory card fix, 0.14.0 sharper PlayStation 3D and vibration, 0.14.1 PlayStation drawing times, 0.15.0 Super Nintendo, 0.15.1 its cartridge chips, 0.15.2 a crash fix, 0.15.3 a sound loader fix, 0.15.4 a floor edge fix and 0.15.5 a maths chip fix. Everything up to 0.18.2 is on main since PR 9, up to 0.19.5 since PR 10 and 0.19.6 since PR 11. The diagnostics branch starts at 3556001. The Nintendo 64 branch starts at the 0.20.0 commit cba8258. Check the actual working tree before editing, preserve local changes and stage only reviewed source and documentation. Track the Windows release at `Downloads/Blood Arcade.exe`. Keep other build outputs, games, credentials and local testing data outside Git.

AGENTS.md is the short version of this handoff for GPT and Codex. Keep both up to date.

## User priorities

- Write all application and emulator logic from scratch in **100% Blood**. The user approved embedded GLSL for Nintendo 64 graphics and Saturn VDP1. No imported emulator cores, wrapper front ends, external renderers or runtime scripts. The project already calls Windows APIs from Blood. PowerShell is used for development and packaging.
- Keep one coherent player across systems. Afterplay and Steam inspired the library. Each future system should supply its own machine, input mapping, native timing, framebuffer and checkpoint adapter. Reuse player controls, display settings, saves and history.
- Keep local play offline and direct Google Drive OAuth optional. Preserve saves and existing settings across upgrades. The user likes to try working Windows builds and cares about real gameplay speed.

## Build and test

Use PowerShell in the repository root. The last build used Blood 0.0.25, Clang and the Windows SDK. Local language guidance, if available, is in `%USERPROFILE%\.agents\skills\blood\SKILL.md`. Use `blood guide std` to check unfamiliar APIs.

```powershell
blood test --release
blood check
blood lint
blood build --release -o "Blood Arcade.exe"
```

The 0.5.2 release passed 39 workspace tests, check and lint on Windows. The 0.8.0 work has 111 tests. 110 passed on Linux along with check and lint. The 0.9.0 work has 119 tests and the 0.9.1 work 123, 0.9.2 124, 0.9.3 126, 0.10.0 144, 0.11.0 145, 0.12.0 150, 0.12.1 152, 0.13.0 155, 0.13.1 156, 0.13.2 157, 0.14.0 161, 0.14.1 162, 0.15.0 170, 0.15.1 174, 0.15.2 177, 0.15.3 177, 0.15.4 178 and 0.15.5 178, with the same exception. All 187 tests for 0.16.0 and 188 for 0.16.1 and 196 for 0.17.0 passed on Windows. Of the 210 in 0.18.0, 209 passed on Linux, 211 of the 212 in 0.18.1 and 212 of the 213 in 0.18.2 and 224 of the 225 in 0.19.0 and 225 of the 226 in 0.19.1 and 226 of the 227 in 0.19.2 and 227 of the 228 in 0.19.3 and 230 of the 231 in 0.19.4 and 231 of the 232 in 0.19.5 and 232 of the 233 in 0.19.6, with the same exception. They have not run on Windows. The OAuth PKCE test needs Windows libraries to link, so run the suite once on Windows. The Windows SDK XInput import library emitted a DllMain linker warning on successful builds. Check the exit status. Blood discovers source recursively, so keep temporary .blood files outside the repo or use a separate test copy. An ignored subdirectory can still affect compilation.

The optional Mooneye runner in timing.blood returns without running ROMs when its suite directory is absent. Follow README.md for the expected directory. Verify a fresh work/timing/results.txt before reporting external results. Earlier testing passed 60 DMG and 53 CGB cases, applicable Blargg instruction, memory and interrupt timing checks, and a pixel comparison against the CGB Acid2 reference. This is selected coverage, not proof of full cycle accuracy.

## Source map

| Files | Responsibility |
| --- | --- |
| package.blood, main.blood | Build manifest, Win32/GDI shell, input, library, player, slot screen, settings, fullscreen and frame pacing |
| arm7.blood, gba.blood, gbabios.blood | GBA CPU, memory, DMA, timers, cartridge backup and original high-level firmware |
| gbavideo.blood, gbaaudio.blood, gbartc.blood, gbastate.blood | Scanlines, PCM and legacy sound, serial clock and GBA snapshots |
| gbademo.blood, gbatest.blood | Comet Cove cartridge generator and GBA regression tests |
| neo.blood, neocart.blood, neobios.blood | Neo Geo memory and timing, NeoSD and chip ZIP loaders, original high-level firmware |
| neovideo.blood, neosound.blood, neostate.blood | Sprite and FIX layers, Z80 ports and YM2610, snapshots, card and battery saves |
| neodemo.blood, neotest.blood | Sky Relay cartridge and generated board tests |
| session.blood | Current handheld adapter, frame batching, checkpoint capture, restoration and validation calls |
| display.blood | Display preferences, aspect and integer layout, measured presentation FPS and emulation speed |
| controls.blood | Input model: button lists, bindings, reserved shortcuts, profile storage, stick and trigger folding, menu repeat, turbo |
| controller.blood, padhub.blood, padfeedback.blood, padprofiles.blood, controllercheck.blood, controllertest.blood | Universal controller hub (XInput + Windows Raw Input / HID for DualShock 4, DualSense, Switch Pro and generic gamepads), rumble/adaptive trigger feedback, 4-seat per-device profiles, `--controller-check` and unit tests |
| remap.blood | Controls screen, on-screen letters, polling of mapped keys, migration of the old swap line |
| menu.blood | Controller focus for the paused player: item rectangles and movement |
| catalog.blood | Names, hidden games, collections, sort order, storage, card cropping |
| library.blood | Library filtering and sorting, naming and collection dialogs, cached last frames |
| glass.blood | Drawing through the graphics card, TV look |
| sheet.blood, sharp.blood, sheettest.blood | Notes of PlayStation drawing, drawing them larger on the graphics card, tests |
| graphics.blood | Shared presentation surface, LCD grid, palette mapping, colour correction, temporal blending and tests |
| timeline.blood, slots.blood, save.blood | Generic rewind ring, numbered slot model, ROM identity, quick saves and snapshot validation |
| gameboy.blood, clock.blood | CPU, memory bus, interrupts, divider, timer and sprite DMA |
| video.blood, color.blood | LCD scanlines, sprites, windows, CGB banks, palettes, speed switch and VRAM DMA |
| cartridge.blood, zip.blood | ROM banking, battery RAM, RTC and archive unpacking |
| audio.blood, stream.blood | Four-channel audio and Windows output, high-resolution clock |
| drive.blood, covers.blood | OAuth, read-only browsing and folder links, library artwork |
| nes.blood, cpu.blood | NES bus, DMA, controller port, frame loop and 6502 |
| ppu.blood, apu.blood, pak.blood | NES picture, sound and cartridge boards |
| mmc5.blood, chips.blood, setup.blood | MMC5 board, extra sound chips, light gun and TV choices per game |
| nesmore.blood | Tests for the 0.6.1 boards, PAL, gun, second controller and chips |
| sega.blood, z80.blood | Master System and Game Gear bus, ports, boards and frame loop, and the Z80 |
| vdp.blood, psg.blood | Sega picture and sound |
| segastate.blood, segademo.blood, segatest.blood | Sega snapshots and battery files, the Coral Dive and Ember Run demos, tests |
| mega.blood, m68k.blood, megahd.blood | Mega Drive memory map, controllers, cartridge, frame loop, 68000, and 2x-4x edge-aware Scale2x/3x/4x upscaler |
| mdp.blood, fm.blood | Mega Drive picture and FM sound |
| megastate.blood, megademo.blood, megatest.blood | Mega Drive snapshots and battery files, the Aurora Reef demo, tests |
| svp.blood | The extra processor of Virtua Racing |
| sh2.blood, mars.blood, drift.blood | 32X processors, memory, picture and sound, and the Solar Drift demo |
| cd.blood, stamp.blood, wave.blood | Mega-CD memory, drive, interrupts, scaling unit and sample chip |
| bios.blood, routine.blood, show.blood | Our own Mega-CD BIOS: calls, library routines, opening show and CD player |
| disc.blood, bay.blood, discmenu.blood | Disc images, reading them from files, Mega-CD choices in the player |
| vault.blood, vaulttest.blood | Discs inside ZIP archives and their index files |
| seven.blood, sevens.blood, seventest.blood | Unpacking 7z archives, the games in them and copies of discs, tests |
| chd.blood, lzma.blood, flac.blood, zstd.blood, chdtest.blood | CHD images and their packing |
| intake.blood, fetch.blood | File picker, copying games in, progress box, disc downloads from Drive |
| cdtest.blood | A test disc and tests for the 32X and Mega-CD |
| serial.blood | Save memory chip of some Mega Drive cartridges, and which games have one |
| opll.blood, opllt.blood | FM chip of the Master System sound unit and of VRC7, tests |
| guns.blood | Light Phaser, Menacer and Justifier |
| pcd.blood, pccard.blood | PC Engine CD drive, music, samples, Arcade Card, starting discs |
| pcbios.blood, pctune.blood | Our own System Card: calls, starting games, music part |
| pcshow.blood, kanji.blood | Its show, CD player and letters, large letters from Windows fonts |
| pcdraw.blood | The drawing calls of our System Card |
| pcddemo.blood, pcdtest.blood | The Paper Harbour disc and tests |
| pce.blood, huc.blood | PC Engine memory, ports, pads, boards, and its processor |
| vdc.blood, wsg.blood | PC Engine picture, event timing, frame loop, and sound |
| pcestate.blood, pcedemo.blood, pcetest.blood | PC Engine snapshots and save files, the Neon Orchard demo, tests |
| psx.blood, mips.blood, gte.blood | PlayStation memory, interrupts, timers, transfers and frame loop, processor, 3D maths |
| psgpu.blood, psspu.blood, psmdec.blood | PlayStation graphics, sound and films |
| pscd.blood, psport.blood | PlayStation disc drive, controllers and memory cards |
| kernel.blood, kernfile.blood, psshow.blood | Our own PlayStation BIOS: calls, files and starting discs, opening show |
| psstate.blood, psdemo.blood, psxtest.blood | PlayStation snapshots, card files and start, the Crystal Run demo, tests |
| snes.blood, w65.blood | Super Nintendo memory, ports, transfers, cartridge layouts and frame loop, and its processor |
| sppu.blood, spc.blood, sdsp.blood | Super Nintendo picture, sound processor and sound chip |
| dsp.blood, gsu.blood, sa.blood | Chips on Super Nintendo cartridges: DSP, Super FX and SA-1 |
| floor.blood, tilt.blood | Notes of turned floors, drawing them finer on the graphics card |
| snestate.blood, snesdemo.blood, snestest.blood | Super Nintendo snapshots and battery files, the Lantern Run demo, tests |
| state.blood, nesdemo.blood, nestiming.blood | NES snapshots and battery files, the Nova Drop demo, optional hardware checks |
| sat.blood, vdp1.blood, vdp2.blood | Saturn memory, system controller, buttons and frame loop, shapes, planes and finished picture |
| scsp.blood, scudsp.blood, satcd.blood | Saturn sound, small signal processor, disc unit |
| satbios.blood, satsave.blood, satshow.blood | Our own Saturn BIOS: calls and starting discs, save library, opening show |
| satstate.blood, satdemo.blood, sattest.blood | Saturn snapshots and save files, the Dusk Rings demo, tests |
| ultra.blood, ultracpu.blood, ultrarun.blood, ultrafp.blood | Nintendo 64 memory, ports and frame loop, its processor, the quick path through it, and floating point |
| ultracache.blood | Caches of the Nintendo 64 processor, the windows of its addresses |
| ultratime.blood, ultrasprite.blood | What is still under way (controllers, transfers), telling graphics programs apart and the sprite program |
| ultrasp.blood | Nintendo 64 signal processor |
| ultrasound.blood, ultrasoundtest.blood | Sound output of the Nintendo 64, read from the memory as it plays, tests |
| ultragfx.blood, ultraclip.blood, ultrapipe.blood, ultratile.blood, ultrapacket.blood, ultradp.blood | Nintendo 64 display lists and shapes, clipping, pixels, texture memory, embedded triangles, display processor and finished picture |
| ultracost.blood, ultracosttest.blood | What each instruction of the main processor costs, tests of that and of the late inputs of the drawing chip |
| ultrafast.blood, ultraexact.blood | Quick path of the Nintendo 64 signal processor, drawing with the console's own arithmetic |
| ultracrew.blood, ultrascreen.blood | Lists of exact graphics drawn by several workers, the console's picture output |
| ultracart.blood | Cartridge port of the Nintendo 64: speeds, transfers in pieces, writes that wait, ports that repeat |
| ultraline.blood | The store in which the Nintendo 64 picture output keeps a line, as programs see it |
| ultraporttest.blood | Tests of both and of other small rules that were measured on consoles |
| ultrameasure.blood | Tests of drawing rules that were measured on consoles |
| ultralarge.blood, ultralargetest.blood | Drawing Nintendo 64 pictures with more lines and dots, tests of that and of the clock |
| ultracard.blood, cardtext.blood, painter.blood | Packing that drawing for the graphics card, its programs (GLSL), running them and comparing both ways |
| ultraraw.blood, ultrabright.blood | Lists made by a game's own graphics program, the graphics program of Conker's Bad Fur Day |
| ultrasave.blood, ultrastate.blood, ultrademo.blood, ultratest.blood, ultramore.blood | Nintendo 64 save chips, snapshots, the Ion Run demo, tests |
| ultrajit.blood, ultravectorjit.blood, ultranative.blood, ultranativecheck.blood | Nintendo 64 signal processor as x64 machine code: older blocks, whole programs (AVX2), and comparing them with the plain description |
| ultraspin.blood | Leaving out the waiting loops of the Nintendo 64 main processor |
| bench64.blood, audit64.blood, profile64.blood | Nintendo 64 benchmark, Accu64 reader, times of the window thread |
| diagnostics.blood, regression.blood | Reports, input recordings and their replay, and runs of many games in a row |
| demo.blood, verification.blood, timing.blood | Homegrown fixtures and tests. Other files also contain tests. |

Session owns a handheld Machine, an Nes, a Sega, a Mega, a Pce, a Psx, a Snes and a Saturn. Its kind (Core) says which one is in use, and main.blood reaches them only through the adapter functions in session.blood. Another core needs another field, a Core and Point variant and its own answers there. systemNames lists the systems, SYSTEMS counts them and the library sections and Drive shortcuts follow from it, but the sidebar positions, icons and demo games are still listed by hand in main.blood.

## Important implementation details

- 0.4 introduced the library overhaul, read-only Drive browsing and per-system folder shortcuts. Local and Drive copies share a save key computed from unpacked cartridge bytes. Drive saves remain local. Directory requests can block briefly.
- 0.4.1 fixed timing and memory-access issues. 3-D Ultra Pinball needed the first DMA block to run when armed during HBlank, before the next bank change. 4x4 World Trophy depends on precise LCD register reads. Retest both games plus Tetris and Tetris DX after timing changes.
- 0.4.2 fixed a separate Windows slowdown. Scaling the whole UI every frame reduced maximized 4x4 to about 43.5 FPS. Retaining the panel and drawing only the game region restored about 59.7 FPS. Preserve panelKey invalidation, resize and paint handling. Test a maximized window as well as the default size. No verified original-hardware video comparison was obtained.
- 0.5.0 added six numbered screenshot slots, overwrite confirmation and rewind. Tab/Y opens slots. F5/F9 remain separate. Hold R/LB to rewind. Snapshots omit immutable ROM data. Loading replaces cartridge RAM and clears the rewind branch. Keep older .orbit and .resume files readable.
- 0.5.1 added F2 display controls, F3 telemetry, G scaling, F10 game-only and F11 borderless fullscreen. F/RB toggles the selected 2x, 4x or 8x speed. Preserve the original five orbit.ini lines when extending preferences. Native is the default. Integer falls back to aspect fit when space is insufficient.
- Use session dimensions and rate/period for sizing and pacing. The meter counts frames submitted by the app and emulated frames separately. In a scripted Windows 4x4 run, the overlay tracked about 100%, 200%, 400% and 800% at roughly 60 presentations per second. Fullscreen restored normal and maximized windows on the test PC.
- Rewind stores one checkpoint every four frames, default 20 seconds. Off releases memory. Longer settings can consume hundreds of MiB. Test wraparound, shrinking, branching, game changes and loading slots.

### 0.5.2 graphics update

- Press F4 or click Graphics to change effects while playing or paused. Hold C to preview the original. Settings apply immediately. The grid only appears at 3x enlargement or above on both axes. Game Boy offers seven palettes. Game Boy Color offers Off, Soft and LCD colour correction. Both can use three strengths of grid and ghosting.
- The first nine orbit.ini lines retain the previous layout. Line one now accepts palette indices 0–6. Lines 10–12 add grid, ghosting and colour correction. Missing or unsupported values fall back to no effects. Reset graphics clears the shared effects and the active system's colour choice.
- main.blood presents the output of filterFrame in graphics.blood. Surface owns the filtered pixels and history. Keep original framebuffers and snapshot previews unfiltered. The player passes the default palette into the handheld core. The monochrome mapper also recognises the three legacy palettes in older states. A future core should supply its own source-format adapter if needed.
- Ghosting blends successive presented frames, including at fast-forward. It freezes while paused and resets on discontinuities such as loading, rewinding or switching games. Colour correction is a visual approximation. The grid uses a shaded 3x or 4x tile per pixel before final scaling.
- Separate Windows tests exercised both Graphics panels and ran 4x4 World Trophy with the strongest effects at about 59.7 presentations per second in maximized and borderless modes. Tetris and Tetris DX ran through the filtered presentation pass. The unfiltered Acid2 frame still matched all 23,040 reference pixels. Private test files are excluded from the repo.

### 0.5.3 controls update

- F6 opens Controls from the library or a game. Each system has a Profile of key and pad bindings. session.blood names a system's buttons in controlsFor and lists systems in systemNames. remap.blood still assumes rows 4, 5, 8 and 9 are A, B and their turbo versions when migrating the old swap, and rows 0–7 for the player panel labels.
- orbit.ini keeps lines 1–12. Line 13 is the turbo half-period in emulated frames (2, 3 or 4). After it comes one `System=key:pad,...` line per system, found by name. A damaged or conflicting line restores that system's defaults. Line 2 is now derived from the Game Boy mapping so older versions still read it.
- reservedKey and reservedPad list the player shortcuts that cannot be mapped. Add any new shortcut there too. The Controls screen uses fixed keys, so reset always works.
- Fast-forward calls advance once per emulated frame so turbo keeps its rhythm. Buttons that closed a menu are muted until released.
- 0.5.2 bound LB to both rewind and pause, and RB to both fast-forward and leaving the game. Pause moved to right stick click, and B returns to the library while paused.
- Checked under Wine 9 with a simulated controller. The 0.5.3 build also started on the user's Windows PC. Google Drive controller shortcuts were not exercised because they need a sign-in.
- Blood can cross-build from Linux with `blood build --release --target windows-x64` when LIB points to lower-case copies of the x64 Windows SDK, UCRT and MSVC libraries.

### 0.5.4 controller menus

- While paused with a controller in use, run() points the shared Pen at the focused rectangle from menuItems and turns A into a click. Every control keeps its one mouse code path. When a player button moves or is added in main.blood, update menuItems to match.
- a.steer is true only while the controller drives the panel. a.padded records which input was used last. The keyboard and a mouse click take over at once.
- B closes fullscreen, then a panel, then returns to the library. Paused controller presses are muted until released so they never reach the game.

### 0.5.5 library

- library.local.json holds the Catalog, keyed by the save key. history.local.json is unchanged so older versions still read it. New Catalog fields need defaults.
- visible() in library.blood runs every frame. Titles are cached in a.titles and a.folded. Call refreshTitles after changing names, keys or labels.
- a.view is 0 for all games, -1 for hidden and 1 and up for collections. It applies only to the Library section and is not saved.
- Cards decode at most one .preview file per frame and keep the pixels in a.shots. dropShot runs after a new frame is written. Previews are still a bare pixel list, sized by screenOf.
- Dialogs collect text through WM_CHAR, so names follow the keyboard layout. TranslateMessage runs only while a dialog is open.
- LB and RB now move to the previous and next section. They were reversed.
- A Wine run with 300 generated cartridges used about 16% of one CPU core in the library.

### 0.6.0 NES

- The core is driven by bus accesses. Each nesRead or nesWrite runs three picture dots and one sound clock, so never read or write the bus just to look at a value. Use busPeek for that.
- Two dots run before an access and one after. Interrupts are sampled at the end of a cycle and acted on one cycle later. Sound interrupts are sampled before the sound unit ticks. The blargg timing programs depend on all three.
- Nes.fixed (Parts) holds the cartridge image, tables, finished pixels and samples. Snapshots swap it out, so anything that must survive a load belongs outside it. ppu.screen stores 9-bit colour numbers, which keeps checkpoints near 150 KB.
- arrange() in pak.blood works out every bank window from regs. To add a board, extend boardName, arrange and pakRegister. validNes must bound any new field, because snapshot files can be damaged.
- MMC3 counts lines through ppuBus, which only runs when pak.watch is set. MMC2 and MMC4 use tileLatch.
- The 82 public programs in nestiming.blood and the nestest trace passed on Linux. No commercial NES game was tested.
- nesdemo.blood stores assembled 6502 bytes with a comment per routine. Tile 4 is the ship, 8 the gem and 16 onwards the digits.
- Graphics has no colour setting for a console, so menuItems has a separate kind 3 for it.

### 0.6.1 NES additions

- Bank offsets at or above MARK mean cartridge RAM. In pak.nt they mean tile ROM. traits() derives the per-board flags, and it runs on mounting and on loading a snapshot, so add new flags there.
- MMC5 keeps its extra RAM at ppu.names 2048 and its fill screen at 3072. mixed routes tile fetches through fiveTile and fiveByte. The line counter hooks in at dot 4.
- ppu.last is 261 for American and 311 for European machines. It selects the PAL dot ratio, sound tables, frame counter and emphasis bits. tune() in session.blood sets it with the session rate. installNes keeps the player's TV and gun choice.
- chipLevel runs once per CPU cycle for boards in chipKind. Levels use the same scale as the console mixer. VRC7 is not written.
- Player 2 is a row in systemNames but not a system a game can have. Swapping exchanges both inputs in player().
- With the gun on, a click in fullscreen fires. aiming() decides this. gameArea() gives the picture rectangle for both drawing and aiming.
- nes.local.json is separate from the catalog so older versions never see fields they do not know.
- MMC5 was checked with two public demos and a bank test. The other new boards have only generated tests, because no public programs for them were at hand.

### 0.7.0 Master System and Game Gear

- One Sega struct covers both. small means Game Gear, which changes colours, window, stereo and the Start button. Time passes in spend, which the Z80 calls inside each memory access, so picture and sound are always up to date.
- vdpRun orders events within a line on purpose: the line number and frame interrupt, the line interrupt one cycle later, the frame flag at cycle three. The SMS VDP test by FluBBa checks this. In the last NTSC run every data and sprite check passed, and every misc check except VINT flag HCount.
- ZEXALL passed in full. It ran through a CP/M stand-in on the flat board (9), which exists only for that kind of test. Neither program is bundled, and the runner is not in the repo.
- Windows of 8 KB come from banks through segaMap. Offsets at or above MARK mean cartridge RAM. validSega must bound any new field.
- A Master System game can change its picture height, so read session.height each frame. shotArea works out the height of a stored preview from its length. panelKey includes the height so the borders are redrawn.
- systemOf needs the file name, because many Sega games have no header. openGame returns the name inside a ZIP. Library rows store the system, and bootAs uses it.
- A cartridge does not say if it has a battery. A .sav appears once the game turns its RAM on.
- Buttons are matched by mask, not by row, when copying controls or labelling the player panel. Button 2 shares its mask with A. Player 2 was called NES Player 2 before, and its old settings line is still read.
- Tabs are 0 Library, 1 Favorites, 2 Recent, 3 to 8 systems, then TAB_DRIVE and TAB_SETTINGS. The first DEMOS games in every list are the demos. A demo that is new to a library follows the hidden state of the others.
- The Setup panel stores Master System choices in nes.local.json too, because entries are keyed by cartridge.
- segademo.blood stores one assembled Z80 program for both demos. Its layout, colours and art are written into the image separately.
- No commercial Sega game was tested. The FM sound unit, light gun and Game Gear serial memory are not written.

### 0.8.0 Mega Drive

- Mega.side is a whole Sega struct with board 8. It holds the cartridge image, the Z80, its 8 KB of RAM, the tone generator and the FM chip. segaRead, segaWrite, spend and segaIrq branch on that board.
- Time is counted in 68000 cycles in g.ticks. After every instruction mdpRun and megaCatch bring the picture and sound up to it. Each bus access costs four cycles and is charged as it happens.
- A line is 3420 clock ticks, so lines alternate between 488 and 489 cycles. A line starts as the previous picture ends and is drawn 110 cycles later. The frame interrupt comes at that same point.
- g.size is how much of the image word68 may read directly. It drops to 512 KB once a banked cartridge moves a window.
- A transfer from memory stops the processor for the time the chip would take. Fills and copies finish at once and only report themselves busy. Writes never wait for the queue.
- vdp.list copies the sprite list as it is written, because the chip caches it. Screen numbers hold nine bits of colour and two of shade.
- The FM chip makes one sample per 1008 clock ticks. Silent voices are skipped. The CSM mode is not written.
- g.flat turns memory into 16 MB of plain RAM with no interrupts or tracing, for processor tests only.
- The 68000 matched the public SingleStepTests vectors in registers, memory and cycle counts, apart from the STOP address, two cycles on some CHK exceptions, and address errors, which were skipped. Pictures matched the reference frames of the public AYTHER test cartridge, apart from frames caught halfway through an update. Neither is bundled.
- FM was not compared with a recording or another emulator. No commercial Mega Drive game was tested. Double height is untested.
- .md is also a text format. strayFile keeps notes and disc images out of the library.
- readProfile fills in buttons that a saved line does not have yet. Player 2 grew from 10 rows to 14.
- megademo.blood stores one assembled 68000 program. Its scenery is calculated when the cartridge is built.

### 0.9.0 32X, Mega-CD and Virtua Racing

- All three live inside Mega: g.svp, g.mars with g.master and g.slave, and g.cd. Each has a there flag, and the memory functions in mega.blood branch on it.
- The Mega-CD's second 68000 uses the same interpreter. swapCpu exchanges g.cpu, g.ticks and g.size with the ones in g.cd and sets g.sub, which routes memory to subRead and subWrite. Always swap back before returning.
- Our BIOS is a small image of stubs. Each stub holds a line-F opcode that m68k.blood hands to biosCall, so the calls themselves are Blood code. It must never contain Sega text, pictures or code. The user asked for that. The words checked on a disc are only read, never shown. formattedSaves holds the standard save signature, and is used only with an original BIOS.
- The user requires region-free starts. discEntry finds where a game's own program begins after the security block of each region, and wantedDisc sets the console to match.
- The core never opens a file. wantDisc says which sectors are needed, bay.blood reads them and feedDisc stores them. feedSession does this before every emulated frame. The drive waits if a sector is missing.
- g.disc belongs to the player and is left out of snapshots. cd.mark holds the key of the disc that was in, and matchDisc puts the right one back.
- An original BIOS uses the save key with -bios at the end. Its preview and history stay under the plain key.
- QuickStart, DiscBios and FastDiscs are lines in orbit.ini. nes.local.json is unchanged, because older versions reject fields they do not know.
- Rewind keeps a checkpoint every twelve frames for the add-ons and shows each three times as long.
- SYSTEMS counts all systems. 
- The SH-2 matched public instruction vectors apart from cases that depend on the test board. The SVP ran public samples. The test disc covers reading by processor and by transfer, saves, the scaling unit, the timer and the library routines. No original BIOS was tested. The save cartridge and CD+G are not written.

### 0.9.1 disc loading

- The user wants zipped discs to stay zipped. vault.blood reads them in place. stepReading unpacks a new archive once, checks its CRC32 and notes the unpacker's state about every megabyte at a block boundary. The index goes to Saves/Discs, named by the archive entry's checksum and sizes, so renaming the ZIP is fine.
- A path inside an archive is written Games/Tale.zip>Tale.cue, because > cannot be in a Windows name. All disc reads go through vaultPiece and vaultSize, which pass plain paths on. Use besides instead of folderOf for such paths. An archive with several discs gives one library entry each.
- App has queues that run one step per library frame: intake (files to copy), zips and reading (archives to index) and fetch (a Drive download). Nothing runs during a game. Starting a game closes the download connection and stepFetch resumes it with a Range header.
- pickFiles gets raw addresses for OPENFILENAMEW from lstrcpyW. The compiler frees a Vec after its last use, so each text must still be used after the call.
- CHD covers version 5 CD images without a parent. Sync and error correction bytes are rebuilt. 14 files made with the public chdman tool matched the original sectors, and damaged files were refused without a crash.
- wantDisc returns bytes 0 for a gap the file does not hold, which means silence.
- A 470 MB zipped disc was indexed in about 5 seconds on Linux, and 400 random reads matched the unpacked image. Under Wine the picker, copying, indexing and playing from a ZIP worked. The download was run against a local server that dropped the line once. It was not run against Google Drive itself.
- Library files that hold no game are no longer listed. 0.9.0 showed them as Game Boy games.

### 0.9.2 Mega-CD start-up fixes

- Final Fight CD (Europe) stopped at a black screen. Three faults in our own BIOS caused it. Games now start with the processor's interrupts on (SR 0x2000), as they rely on the screen interrupt from the first instruction.
- Calls 0x350 to 0x35C each store one message in work memory at FDE0. Their places are 0 for the drive (0x350), 8 (0x354), 12 for sound (0x358) and 4 for the program (0x35C). The place for 0x354 is a guess, as the game does not use it.
- Call 0x344 (trade in routine.blood) sends the messages once and copies the replies to FDF0 each time the second processor flips bit 1 of its flags. FDDF keeps those flags, and bit 1 of FDDE says that new replies arrived. This was worked out from how the game's code uses them.
- The game then ran for 9,000 frames on Linux with scripted buttons: opening, title, character select and the first stage, with music, speech and disc loading. Sound was only checked for level, not heard. Nothing from the game is in the repo.
- To debug such a stop, the .resume file is JSON with all processor and memory state.

### 0.9.3 sound

- The user heard a lot of crackling. There were three causes: no reserve of sound in the Windows output, CD music read at uneven moments, and samples lost while the main processor was held by a transfer.
- stream.blood keeps about four pictures of sound waiting (CUSHION), so sound is about 65 ms behind the picture. After starting or running dry it sends silence first. Each block is stretched or shortened by at most three samples to follow the sound card's clock. A whole block is only dropped when the queue is full.
- cd.blood sums the sample chip (wave.made) and the music (discTone) for every 384-cycle step of the Mega-CD clock and puts the pairs on g.side.tape. hearTape in mega.blood reads that tape at the output rate, eight pairs late, between its samples. Do not read the latest sample directly again.
- A sector's music counts from when the sector was due (now in driveStep), not from when the emulator got to it.
- The Wine check used PulseAudio with a null sink and parec on its monitor. In ten seconds of a sine from an audio CD, 0.9.2 had about 750 ms of silence and 3,800 clicks. 0.9.3 had none of either, and the noise went from 8 dB to about 43 dB below the tone.
- Snapshots from 0.9.2 and earlier still load.

### 0.10.0 saves, sound chips, light guns and PC Engine

- more.local.json holds PadChoice per game: pad, FM sound and multitap. nes.local.json keeps the gun and TV choices, because older versions reject fields they do not know. Wanted carries what the cartridge or name asks for.
- serial.blood finds the chip from the product number, or from the header for boards without one. A .sav of the wrong size is copied to .sav.old before it is replaced. States from before 0.10.0 still load.
- THREE lists games that misread a six-button pad. The player can override it.
- opll.blood follows the openMSX measurements of the YM2413. Patches 1 to 15 differ between the two chips. Loudness against the other channels follows hardware surveys for VRC7 (about 10 dB over a pulse wave) and is a guess for the Master System. Nothing was compared with a recording by ear.
- Port F2 only answers as an FM unit while s.unit is set. Games look for it once, at start-up.
- The Light Phaser pulls TH low when the beam is near the aim on a bright spot, and stores the line position. On the Mega Drive gunBeam raises the level 2 interrupt and stores the counters. The offsets in gunBeam differ per game and come from published notes. No commercial light gun game was tested.
- The PC Engine counts time in ticks of 21.48 MHz. pceSpend adds them for each access and calls pceCatch when e.due is reached. Change e.due through pceDue whenever something could happen earlier.
- The line interrupt comes at the end of the visible part of the line before. drawVdc draws a whole line at its start. A write to the vertical scroll takes effect on the next line plus one, as on the console.
- A frame ends as the display ends, so input is fresh for the frame interrupt. The picture is as wide as its widest line, 240 lines tall, or 480 with each line twice for the 512-dot mode. shotArea works the shape out from the length.
- e.fixed.flat turns memory into 2 MB of plain RAM, for processor tests only. The SingleStepTests huc6280 vectors matched in 51,199 of 51,200 cases with cycle counts. The one left is a block transfer over its own code or stack. Block transfers over 4000 cycles were skipped.
- .pce files have no header, so only the name tells them apart. DEMOS is 10, the new system is last in systemNames because Drive shortcuts are stored by position.
- pcedemo.blood stores one assembled program. Its scenery is calculated when the cartridge is built.

### 0.11.0 graphics card

- glass.blood uses the fixed features of OpenGL 1.1 through opengl32.dll. There were no shader programs until 0.21.7.14, which has three for larger Nintendo 64 pictures.
- The picture is a child window over the game area, switched off (WS_DISABLED) so clicks reach the player. The parent has WS_CLIPCHILDREN. It is hidden for the library, dialogs and save slots, and painted is cleared when it hides.
- Nothing drawn on the parent shows above the child, so the meter and rewind bar go through noteGlass, which draws them with GDI into a bitmap first. Any new overlay needs the same.
- filterFrame still does palettes, colour correction and ghosting at the original size. The card does scaling, grid and TV look. With the card off or missing, the old GDI path does everything except the TV look.
- openGlass tries once per run. It refuses software renderers from Microsoft. Mesa's llvmpipe is accepted, so the path can be tested under Wine.
- Loading nvapi64.dll first wakes the NVIDIA card on laptops with two cards. This was not confirmed on the user's PC.
- SwapBuffers may wait for the screen. The pacing loop then drops at most a fraction of a percent, which the sound stretching absorbs.
- GraphicsCard and TvLook are named lines in orbit.ini.

### 0.12.0 PlayStation

- Time is counted in processor cycles (33.87 MHz) in p.ticks. stepMips runs until p.due, then psCatch deals with lines, timers, transfers, the port, the drive and sound. Call plan after anything that could happen earlier.
- The session rate is the clock times 11, because a line is 3413*7/11 cycles.
- Our BIOS never contains Sony code, text or pictures. Its calls are Blood code behind opcodes that begin with 0xfc, handled by kernel in kernel.blood, only while kern.ours is set. Games that patch or read the original's code may need more.
- kern.phase counts the steps of starting a disc. The processor waits until phase 6 and the end of the show. kern.want is the sector the BIOS needs, otherwise feedSession reads around cd.place. kern.trouble is a message for the player.
- The disc says which console it is for (psDisc). Its licence text decides 50 or 60 Hz (psEurope). p.letter is the market a disc answers with, which follows the original BIOS if one is used.
- Snapshot files begin with a sum of their text instead of having every field checked. Change psPoint and installPsx together when a field belongs to the player.
- cardAt holds the save key whose card files a game uses. cardHome works it out from the disc number in the title.
- Sound is 44.1 kHz here and 32.8 kHz elsewhere. soundRate tells the player, which reopens the output.
- On this system the controller shortcuts need Back held down, because games use every button. reservedPad takes the system for that reason.
- Checked on Linux: 1,100 3D maths results and the processor vectors matched real-console data, and five of the ps1-tests pictures matched exactly. Lines differed in 64 pixels. Timer 0 sync modes, the texture-disable bit and running code in I/O space still differ. Fifteen PSn00bSDK examples looked right. None of these are bundled.
- 3D scenes took 3 to 7 ms a picture on the build machine. Drawing is done by the processor at the original resolution.
- No commercial game and no original BIOS was tested. A test disc can be made in Blood with stationImage in psxtest.blood.

### 0.12.1 Drive page fix

- In 0.12.0 every way into the signed-in Drive page crashed, because its button positions were lists with nine entries for ten systems. driveSpots in drive.blood now holds one entry per system, and a test compares it with SYSTEMS.
- The page only draws its buttons with a token. To test it without an account, set a.cloud.token and a.cloud.tried after readPin in a separate copy.

### 0.13.0 7z archives

- The user's files are .7z. seven.blood parses the list and unpacks LZMA, LZMA2, stored data and the delta filter (7-Zip adds it to .wav files by itself). The order of the two coders varies, so crumbFolder goes by which output is unbound. PPMd, BZip2, Deflate, BCJ and passwords are refused with a message from sevenTrouble.
- The unpacker needs a window as large as the dictionary, often 64 MB, so the note scheme of vault.blood cannot work here. Discs are unpacked to Saves/Discs/7z<id>-<file number>, where the id comes from the first 32 bytes of the archive. COPIES limits their total to 20 GB. roomFor removes the ones not played for longest and spares a paused game and the other discs of its set.
- archives.json in Saves/Discs remembers key, details and system of each game in an archive (Known), so a scan does not unpack anything twice and a disc without its copy stays listed.
- a.zips is the queue for both kinds of archive. Starting a disc without its copy puts it first (awaitCopies), and launchReady starts the game when it is there.
- Checked against archives made by 7-Zip 23 with nine sets of options, by checksum. Unpacking ran at about 28 MB a second on Linux. Under Wine a 470 MB disc took about 30 seconds.

### 0.13.1 PlayStation threads

- Metal Gear Solid (USA, disc 1, rev 1) stopped at a black screen. It asks the BIOS for memory (B0 call 0), moves the thread and event tables there and changes the pointers and sizes at 0x100 to 0x124. Our BIOS counted with its own numbers and refused the fifth thread. eventRoom and threadRoom now read the sizes from that table.
- The cause was read from the user's quick save, which is JSON after its first line and holds all memory. With the missing thread added by hand, the game went on to ask for its first sectors. It has not been run with its disc here, because the file is over the 400 MB limit for copying from the user's PC.

### 0.13.2 PlayStation memory card answers

- With 0.13.1 the same game got to its memory card check and froze there. Our BIOS ran the game's event handler inside the card call, and an interrupt in the middle left the thread going round at 0x54. cardSays now only notes the answer, and exception() delivers it with the next picture interrupt, before the clocks, which may end the interrupt early.
- callGame keeps interrupts off while a handler runs. kern.nest counts the exceptions entered since, so that a system call in a handler is not taken for leaving it.
- Continued from the user's save, the game passed the check and asked for sector 166652. It has still not been run with its disc here.

- The user confirmed that 0.13.2 plays the game, from a local .cue and from a .7z on Google Drive.

### 0.14.0 sharper PlayStation 3D and vibration

- psgpu.blood still draws everything at the original size, and games, saves and textures only use that. With gpu.sheet.on it also notes each command in sheet.blood. drawSheet in sharp.blood replays the notes once per picture into a texture of 1024x512 times the scale, which stands for the whole video memory. drawGlass shows part of it (sheetView).
- Still no shader programs. The newer fixed functions (drawing into a texture, subtracting) are called by address, which needs "@indirect" in package.blood and std.Unsafe in main.
- Textures are unpacked in squares of 64 by 64 when first used and again when stamps say that the memory below changed. Palettes are told apart by a sum of their colours. Alpha 0, 128 and 255 stand for see-through, half see-through and solid texels.
- Any change to video memory needs its sheet call and sheetTouch. After loading, rewinding or a full list, sheetWhole sends all of the memory, so the picture has the original size until it is drawn again.
- Steady shapes takes the parts of a pixel that gte.blood drops (fineX, fineY) and the distance. They are found again by the memory word a point was stored in, or by the pixel it fell on. Flat upright rectangles keep to whole pixels.
- The sheet belongs to the player: psPoint and installPsx leave it out of snapshots.
- Guard bits (maskTest) are only followed for solid shapes. Drawing that uses the screen as a texture reads the original size.
- Vibration follows the motor bytes only after a game has set them up with command 4D (motors). shake packs both for XInputSetState. It was not felt on a real controller here.
- Checked under Wine with Mesa's llvmpipe: at 1x, 20 public programs were compared with the original drawing. In 13 no pixel was more than 12 of 255 away, the rest differed along edges and in small textures. Not run on a real card or with a commercial game.

### 0.14.1 PlayStation drawing times

- Tekken 3 (USA) showed about 4 new pictures a second at full emulation speed. Its drawing list was counted as 780,000 cycles, more than the 564,000 of a picture, so the game drew each picture again and again. Three faults in g.cost: the fixed cost per shape was in cycles of the graphics chip and not of the processor (7/11), parts outside the drawing area counted, and so did both fields in the interlaced mode.
- shownHalf halves the time when both fields are shown and bit 10 of the draw mode is off, as the console then leaves out the lines on screen. We still draw every line.
- Continued from the user's quick save without the disc, the game drew a new picture in every frame over 900 frames, at about 350,000 cycles each.
- If a game crawls while the meter says 100%, compare g.busy with the clock at the end of each picture.

### 0.15.0 Super Nintendo

- Time is counted in ticks of 21.48 MHz, 1364 to a line. Every access of w65.blood goes through snRead, snWrite or snIdle, which add 6, 8 or 12 ticks and call snCatch when s.due is reached. b and k hold the banks already shifted to bits 16 to 23.
- s.fixed.map leads each page of 8 KB to the cartridge (below SN_RAM) or to memory, saves or ports. s.fixed.pace holds the speed of each page. Both are made on loading, so snapshots leave them out.
- A line is drawn at once at tick 560 and the line transfers follow at 1104. A frame ends as the last visible line does, so input is fresh for the frame interrupt. A long transfer can cross the end of a picture inside one instruction.
- snChip names an extra chip that is missing here, and loadSnes refuses those cartridges.
- The console's loader for the sound processor is imitated in bootSpc. It contains none of the original's code. Sound is 32 kHz.
- In the fine modes the dot of the back screen comes first and is mixed with the front dot before it (mixLine).
- busyPad in controls.blood lists systems whose games use every controller button. Their shortcuts need Back.
- Snapshot files begin with a sum of their text, like those of the PlayStation.
- floor.blood works while w.floor.on is set. Each row of mode 7 notes its place on the floor, and each dot how much of the floor it holds (alpha) and what to add. tilt.blood draws the floor and lays those dots over it, so windows, shadows and haze come out as on the console. Rows in the extra-layer mode, with large squares, with other colours than the first row, or in fine and interlaced pictures keep the original. A test adds both up again and compares with the console's picture.
- The sidebar rows are 23 pixels apart now, and My Drive moved up beside Refresh, to make room for the eleventh system.
- Checked on Linux: SingleStepTests vectors for both processors (block moves, waiting and stopping skipped, and in the old mode the stack page was corrected first), and 98 programs of PeterLemon's collection, 83 of them against its pictures. None are bundled. One picture (InterlaceFont) sits about three lines higher than its reference. The sound was only checked for pitch and level.
- snesdemo.blood stores one assembled program. Everything else in it is calculated when the cartridge is built.
- A picture takes 1 to 2.5 ms on the build machine. No commercial game was tested.

### 0.15.1 chips on Super Nintendo cartridges

- snMap calls mapMaths, mapDraws or mapTwin, which give a chip its pages. SN_DSP and SN_CALLS are page kinds of their own. snRing decides whether anything interrupts the console, so change cpu.irq through it.
- dsp.blood is our own maths from the published descriptions, in plain f64. It contains nothing of the original's program, so last digits can differ, and near the horizon the limit of the look (most in lookAt) is an estimate. DSP-2, 3 and 4 are told apart by title and refused.
- gsu.blood runs up to the console's time in catchDraws, which every access to shared memory calls. While it owns the cartridge the console reads heldRom, whose bytes lead interrupts into its own memory.
- sa.blood runs its processor through w65.blood: tradeCpu swaps cpu and ticks and sets s.sub, and snRead, snWrite, snIdle and snSleep then go to the chip. runSa always swaps back before returning. Transfers finish at once and are charged for. The write protection of the large memory is not followed.
- installSnes runs snMap again, because the windows of an SA-1 are part of a snapshot.
- Checked on Linux: 55 of the 58 Super FX programs in PeterLemon's collection match their pictures exactly. The other three (PlotPixel at 256x192) show two rows fewer at the top. Their program asks for 19 dark lines, which is what we show and what its six sibling programs match, so the reference pictures seem to come from another version. The DSP and SA-1 have only our own tests, as no public programs for them were at hand. No commercial game was tested. A chip adds about 1 ms a picture.

### 0.15.2 Super Nintendo crash on launch

- Super Mario World and Star Fox closed the player as they started. While a game loads its sound program, bootSpc compared two numbers with an unsigned subtraction that went below zero whenever the game paused for more than 16 cycles between bytes. The demo and the public programs never paused there. Blood stops the program on such an overflow, so write (a+256-b), not (a-b+256).
- Random stress runs (snStorm in snestest.blood) reproduced it. They also found a frame that never ended when a game changes the picture height on every line, now covered by s.ended. Run snStorm with other seeds after changing the core.
- Neither game was available during the 0.15.2 investigation. The user later confirmed both start in 0.15.5. This does not isolate which fix resolved each crash.

### 0.15.3 Super Nintendo sound loader

- Super Mario Kart stayed black. Its quick save showed the sound processor stopped in rubbish: some bytes of its program had the value of the byte before. Games store the number and the byte with one 16-bit write, so the byte arrives a moment after the number, and bootSpc read both at once. It now notes the number first (seen) and reads the rest five cycles later, as the console does.
- States saved with older versions keep the damaged sound program. Restart such a game.
- The game has not been run here.

### 0.15.4 edges of turned floors

- The user runs Super Mario Kart with 0.15.3, so its sound loader fix is confirmed. They reported that the track map at the bottom glitches for a few seconds as a race loads.
- The game repeats one small tile beyond the edge of the floor (spin 192), and the sharper floors stretched the outermost dots instead, which gave coloured stripes. spinLine now marks such dots with 0x40000, and floorShare leaves them as the console drew them.
- Checked by redrawing the track map from the user's quit save. The glitch the user meant was a different one, see 0.15.5.

### 0.15.5 status of the maths chip

- The user also confirmed that Star Fox and Super Mario World start in 0.15.5. Gameplay, sound and save restoration still need checking. Try the first stage of Star Fox for Super FX rendering and timing, then a level of Super Mario World as a comparison without Super FX.

- In Super Mario Kart the map, the camera and the karts jumped about for the first 40 frames of a race. The chip's command for the rows of a floor (0x0a) goes on until 0x8000 is written over the last number. The game takes that 0x8000 from a 16-bit read of the chip's status. We answered 0x8484, so the command never ended and swallowed the next ones.
- The status has two halves. Reads now take turns: 0 first, then 0x80, or 0x84 while the chip waits for a command (late in dsp.blood). floorRow no longer gives 0x8000 as its last number by itself.
- The user lent the game for this check, and it was deleted afterwards. Ask again for any other game. With scripted buttons it ran from the start through 28 seconds of a race on Linux: menus, fade-in, map, rear view and pause looked right in stills. Sound was not checked. The user then confirmed that it runs perfectly.

### 0.16.0 Game Boy Advance

- Twelfth system, thirteenth demo. The sidebar and page heading read **GB Advance** to leave room for the cloud icon and Link folder. The system identifier stays **Game Boy Advance**. GBA is appended before the Player 2 profile so the existing Drive bookmarks retain their indices. Check the parallel names, systems, keys and metadata arrays in scan when adding another demo. Both bumpers belong to GBA, so controller shortcuts use Back.
- The cartridge loader accepts .gba files up to 32 MiB, single-game ZIPs and 7z entries. The in-memory Drive download limit is 33 MiB. The tests exercise ZIP extraction and cartridge identity. Live Drive remains unverified. The user later reported good graphics in real GBA games.
- Boot enters ARM system mode at 08000000. The built-in firmware handles the IRQ trampoline, waits, reset, maths, affine setup, memory copies, bit unpacking and decompression. It does not contain Nintendo code or require a BIOS image. Inspect g.unknown for an unsupported SWI and g.waiting for blocked interrupt waits. r15 points to the next fetch between instructions.
- Each frame has 228 lines of 1232 cycles. The first 160 produce 240-pixel rows. Reset affine references before independently testing the same scanline. Audio at 32768 Hz crosses a sample boundary every 512 cycles. Check for crossings even when a scheduler step does not land exactly on a boundary.
- SRAM is the default. Flash and EEPROM use cartridge markers. EEPROM requests finish at DMA boundaries and the save allocation is 8 KiB. RTC reads use Windows UTC seconds since 1601. Save slots and resume have sealed JSON with the pixel buffer and ROM identity. Immutable ROM data, drawing scratch and queued host audio stay outside the point. Rewind defaults to one point per six frames.
- The original Comet Cove demo uses ARM instructions, CpuFastSet, IRQ, VBlankIntrWait, mode 3, sprites and keypad input. An isolated Windows run showed 59.8 FPS and 100% speed while steering the boat. This was a muted visual check of Comet Cove only. Tests also exercise Thumb, sound DMA, save devices, the clock, modes 0–5 and restoring a session. Bus timing, audio and the BIOS service set are approximate. Clock setting, link play and sensor accessories are absent.

### 0.16.1 Game Boy Advance keypad

The player maps keyboard and controller directions to Right, Left, Up and Down in bits 0–3. Shift all four together into bits 4–7 before inverting KEYINPUT. The original separate shifts reversed Up and Down even though F6 showed the correct bindings. The new regression test checks all ten default bindings against the emulated register and checks release. Comet Cove only uses horizontal movement, so playing it alone missed this bug. Preserve user profiles.

### 0.17.0 Neo Geo

- System thirteen, demo fourteen. Neo Geo uses Core.Neo in session.blood and shares the Blood 68000 and Z80 through Mega and Sega. Keep Mega.size zero to avoid direct Mega Drive instruction fetches. Sega.board 9 enables Neo Geo sound. Other boards retain their own I/O. No external core, firmware, sample library or shader is needed.
- Accept .neo files with six little-endian region sizes at offset 4 and data from 4096, or one ZIP with numbered P, S, M, paired C and optional V chips. The ZIP reader checks lengths and CRC, interleaves sprite lanes and assembles a cartridge in memory. Program byte order follows the cartridge signature and USER jump. The 2 MiB half swap is detected by looking in both halves. Other layouts may fail. The cap is 128 MiB. No encrypted games, split sets, special protection chips or Neo Geo CD.
- AES is the default. F7 stores MVS as PadChoice.pad 1 on the cartridge key and applies it at launch. Restart is required. Mode mismatch rejects old snapshots. The firmware starts USER request 0 for initialization, 2 for attract and 3 for an MVS title with credit. Inspect g.neo.unknown and RAM FD80, FD82, FDAE, FDAF and FDB4 for startup faults. Some BIOS calls including message output are incomplete.
- The board schedules 264 lines of 768 main CPU cycles. The visible lines are 16–239. Sprite columns are composed before FIX. Pixel-level shrinking, raster IRQ timing, FM, SSG and ADPCM remain approximate. Z80 bank reads need the high byte of the port. The player samples at 32768 Hz.
- Each game has local MVS backup RAM, virtual card data, a private directory and a mirrored score block in a 71713-byte .sav. This is not an interchange card image. Snapshots detach all cartridge regions, audio buffers and FM tables. Six slots, quick save, resume and rewind use the shared player.
- All eight new tests use generated data. The muted Windows smoke test showed about 59 FPS at 100% speed in Sky Relay. The Neo Geo tab filtered correctly and the F7 MVS choice persisted through Details → Restart. Sky Relay runs code on both CPUs. The ZIP fixture splits its cartridge into chips, reverses the P lanes and verifies reconstruction and CRC rejection. Real cartridges and live Drive transfers remain unverified. Ask before borrowing a game.

### 0.17.1 Neo Geo Start controls

- The user reached a P1/P2 Start prompt in a real game. Confirm gameplay next. Defaults are Enter / P for Start and Shift / Y for coins in MVS. Release Back before pressing Start on controller.
- F6 → Neo Geo shows both players through bindingGrid in remap.blood. The additional rows reference the shared Player 2 profile. Polling, reset, copy and serialized profile sizes are unchanged. The panel and Start / Select rows follow the player swap.
- All 198 Windows tests passed, including remapping, persistence and independent hardware and firmware Start edges. Verified P2 Start remapping in Sky Relay. No BIOS changes.

### 0.17.2 Neo Geo games start

- The user could not start any game, and Metal Slug X showed "This ROM cartridge is for use with original SNK boards only". The user lent four games. Working copies were deleted. Ask again for any other game.
- PLAYER_START (0x128) must be called at home too, without credits. In arcade mode a credit calls DEMO_END (0x12e), which usually only returns, and the firmware itself then starts the title (request 3). 0.17.1 called DEMO_END in every frame and never got further. COIN_SOUND (0x134) is called first, and the title counts down thirty seconds and then starts player 1. NG_MORE and NG_TITLE are return points of our own.
- Metal Slug X has a chip at 2FFFE0 to 2FFFEF that hands out a table of the program bit by bit (ngGuard). It is recognised by game number 0x250.
- Arcade boards have a watchdog (NG_WATCH, writes to 300001 feed it). Pulstar starves it on purpose during request 0 and shows the same warning if nothing happens. After the restart the firmware must find the game in the backup memory and skip request 0. ngKnown keeps that list: D00124 for number and block, D00220 for settings, D00320 for the block of the game. Older .sav files are moved over.
- C00400 and C00401 answer with machine and country. Calendar calls give a fixed valid day, because games refuse an invalid month.
- Run headless for about 900 frames at home and in arcade mode: Metal Slug X, Neo Drift Out, Pulstar and Alpha Mission II reached their games, and Metal Slug X ran through part of the first mission with music and speech playing. Sound was only checked for level. Bootleg sets such as lans2004 are refused.
- States saved on the warning screen keep it. Use Restart.

### 0.18.0 PC Engine CD

- System fourteen, demo fifteen, last in systemNames because Drive shortcuts are stored by position. It uses Core.Pce. e.cd (Pcd) is everything the add-on brings, board 3 is a System Card 3 with 192 KB at banks 68 to 7F and the Arcade Card at 40 to 43. Its 2 MB are only made on the first write.
- The disc belongs to the player (e.fixed.disc) and is left out of snapshots. cd.mark names it, and matchDisc puts the right one back. Disc.pce is set in openDisc from the second sector of the first data track, and only then is that sector part of the disc's key.
- Our System Card is an image of stubs. Each entry at E000+3n holds the opcode 0x63 with a number, which huc.blood hands to pcBios. It must never contain NEC or Hudson code, letters, waves or volume curves. Do not read disassemblies of the card. ownWave and ownCurve are our own design.
- Long calls (reading a disc) run again and again until done: waitCall moves the program counter back, so interrupts carry on. bios.phase: 1 to 5 start a disc, 0 is the game, 9 the CD player. pcStarting tells the shell to draw our own 320 by 240 picture.
- The interrupt stubs follow the switches at 20F5 and the hooks at 2200. The card's work memory (20DC to 20FF and 2200 to 2284) has the places games know.
- cd.bios.unknown keeps the last call that is not written, plus 0x100 for the music part and 0x200 for the drawing part. Look there first if a game stops. Then look at the bus phase, cd.req, the interrupt mask and bios.phase.
- Not known for certain: which pages the two music banks go to (4000 and 6000 are assumed), and the shape of the built-in volume curves.
- The drive is 1x: 75 sectors a second with a guessed seek time (headTime). Snapshot files begin with a sum of their text (pceSealed), those of cartridges do not.
- kanji.blood draws 8836 letters in two sizes with MS Gothic when the first disc starts. The list belongs to the player. It is empty under Wine without Japanese fonts.
- Checked on Linux with eleven discs built from the public HuC tools and one that wants a SuperGrafx: the drive's bus test, loading by the card and by the program's own fast reader, streamed samples, overlays and a small shooter. Under Wine a disc was started from the library. Random programs with calls into the card run in the tests. No commercial game and no original System Card was tested. None of the discs are bundled.
- The demo calls only the card, never a port of sound or disc. harbourDisc keeps all of its 20 sectors in memory.

### 0.18.1 Neo Drift Out

- The game went back to its menu as a race began. The settings list of a cartridge (address at 0x11A) holds two times and two counts, then ten choices with the usual one in the high digit and the number of choices in the low digit. The firmware copied those bytes as they were to FD84. Games want the choice alone, so the game took difficulty 56 for 3, read past a table and hit an address error, which its handler answers with a restart. The copy at D00220 is renewed on each start.
- States saved before 0.18.1 keep the wrong number. Use Restart.
- Columns of sprites have two halves of 256 lines. The second is shrunk towards its end (ngShrunk in neovideo.blood), and columns of 33 tiles repeat. Drawing them from the top alone doubled a strip of the road. Shrinking inside a half is still even, not the console's own pattern.
- Run headless: practice and most of stage 1 at home, up to the countdown of the practice race in arcade mode, and the starts of the other three lent games again.
- If a game drops back to its start, note the vectors below 16 in trap68. Its own error handler often hides a crash.

### 0.18.2 drawing calls of the System Card

- pcdraw.blood holds call 0x49 with its sixteen parts, written from the published Hu7 BIOS manual. The start address is kept at 2616, the font at 2618 and the paint stack at 20E4, so snapshots hold them. The paint stack itself is not used.
- The manual does not say these things, so they are our choice: squares go row by row, 32 to a row. Part 0x0a fills the joined area of the colour it starts on. Part 0x0b stops at colours whose bit is set in BX. Part 0x0c puts squares at the same place on the background. In the size byte of 0x0f the low digit is the width and 0 counts as 1. If a game shows its picture in scrambled squares, look at drawWord and part 0x0c first.
- Fonts of the game's own (type 4, or 3 in part 0x0f) are not drawn and leave 0x20e in cd.bios.unknown.
- Drawing is done at once, then the call waits for a guessed time (owed), so interrupts carry on.

### 0.19.0 Saturn, first version

- System fifteen, demo sixteen, last in systemNames because Drive shortcuts are stored by position. Core.Sat, s.sat (Saturn) with master, slave and b (Board). Everything both processors share is in b.
- sh2.blood is now generic over the trait ShBus, so the 32X (Mars) and the Saturn (Board) use the same interpreter. busCall answers our BIOS opcodes on line 15. A change there needs the 32X tests as well.
- Time counts in cycles of the main processors. satRun lets them take turns of 128 cycles. A line is 1708 cycles, 1820 in the 352-dot modes, and a frame ends as the last visible line is done. b.due is the next outside event; go through satDue.
- b.side is a Mega whose memory functions branch on scsp.on. It holds the 68000 of the sound side and its 512 KB.
- Transfers happen at once and report later (scu.ends). scu.busy stops a transfer from starting others, and a list stops after 4 MB.
- Our BIOS is an image of stubs with line-15 opcodes, answered in satCall. It must never contain Sega code, text, pictures or waves, and nobody may read disassemblies of the original. bios.phase: 1 to 4 start a disc, 9 is trouble (bios.trouble says why), 0 is the game. bios.unknown keeps the last call that is not written and bios.wild the last exception nobody took. cd.unknown does the same for the disc unit. Look there first if a game stops.
- workTable writes the vectors, the table of calls and the interrupt masks to 6000000. The second processor has its own vectors at 6000400.
- satsave.blood keeps saves in the usual layout of 64-byte blocks. The constant is SAT_BLOCKS. BLOCKS belongs to stream.blood and is something else.
- The .sav file is the 32 KB of save memory, one for each game (cardAt, as on the PlayStation).
- The original BIOS files of the PlayStation and the Saturn have the same size. fitsBios tells them apart by their first bytes. SAT_BIOS is only a name for the list.
- Snapshots leave out b.disc, the sound tables, v2.work and the finished picture, which slots and quick saves store beside the snapshot. The file begins with a sum of its text.
- satdemo.blood stores assembled SH-2 code. Everything else in the demo is calculated when the disc is made.
- Checked on Linux: the demo (both processors, floor, planes, shapes, sound, transfers) through the session, saves, rewind, disc commands, save library, one signal processor program, a small 68000 program, windows and mixing, discs from the library in two regions, and random writes and programs. A picture takes 5 to 7 ms on the build machine. Under Wine the demo ran from the library.
- Not checked: any commercial game, public test program or original BIOS. The effect processor of the sound chip, FM voices and most colour modes only passed the random runs. Not written: the video card for films, save cartridge, analog pad, gun, mouse, multitap, and the processors' cache as memory of its own.

### 0.19.1 three Mega-CD games

- The user reported black screens in Silpheed and Sonic CD and broken graphics in Batman Returns. The causes came from their quick saves.
- Batman Returns: TAS drops its write on the Mega Drive's own bus only. The second processor of the Mega-CD, the Neo Geo and the Saturn's sound processor do write. The game marks its list of objects with it, so every object landed in the same place until the program ran wild.
- Sonic CD: it asks for the sound processor's memory without ever starting that processor. readyMain now leaves it running in a loop of its own.
- Silpheed: at the start nobody has handed the shared memory over (register 3 is 0). Both processors are brought to the same moment whenever the first one touches the registers between them (catchSub). After the first has given the memory away, RET stays hidden from it for 300 cycles (givenAt), because the game looks twice and a screen interrupt between the two hid a quick answer.
- Run headless: Silpheed from its logo through the intro, title, film and first stage to the end of the game. The user lent the file, and it was deleted afterwards. Ask again for any other game. Batman Returns and Sonic CD have not been run with their discs. Some shapes in space in Silpheed are plain blue; it is not known whether that is right.
- Quick saves made at the stops keep the broken state. Use Restart.

### 0.19.2 public Saturn demos

- Ran the 74 demo discs of the public Jo Engine samples (joengine-samples-bin) headless and compared them with the preview pictures of their sources. All start. Three differed and are fixed, 30 were also played with scripted buttons. None are bundled.
- scudsp.blood: a reading transfer goes on by a word with every step setting but 0. Before, the usual setting 2 read the same word again and again.
- satbios.blood: call 14 (the table entries 0x274 and 0x298, about the film card) answers ALL, which means no card. 0 meant that there is one.
- vdp2.blood: the table of scales of a turned plane can name a line colour for each dot (bit 4 of its control, tint). finish2 uses it in place of the colour of the line.
- Demos load for some seconds, and a button pressed then is lost. The anti-gravity racing demo looked frozen for that reason only.
- No commercial game and no original BIOS was tested.

### 0.19.3 pausing in Silpheed

- The user reported that shooting with C stopped the game at a blinking WAIT for good. Two faults in our Mega-CD BIOS:
- The start-up program has to set the direction of the controller ports (openPorts). Silpheed never does so itself, so it read the same half twice: C counted as Start as well, and Start did nothing.
- After a pause the game sends the drive to a place without reading (call 0x18) and waits until the status word of call 0x81 is 0x0505. The high half is the drive, the low half the reading of data: 5 paused, 8 seeking, 1 reading, 0 done. bios.left is -1 after such a seek and 0 after a finished read. We gave 0. What we answer in the high half while data is read (8) is unchanged and may differ from the console.
- installMega repairs both in older snapshots, so they carry on without a restart.
- The user lent the game again and it was deleted afterwards. Continued from the user's own slot it paused and resumed several times and ran through 4,000 frames of the first stage with all three buttons.
- The user's save of Sonic CD made with 0.19.2 shows the end of the first act, so that game starts and plays.

### 0.19.4 first commercial Saturn games

- The user reported that Sega Rally, Panzer Dragoon Saga and Sonic 3D Blast all fail the same way. Their quick saves showed our start-up show running again and again: each game left through the call at 0x26c moments after its start.
- HIRQ bit 0x20 says that the lid was opened. beginSat set it, and games leave as soon as they see it. It is now 0xbc1.
- A disc that waits (status 1) still gives its position with every sector, so satDrive rings 0x400 then too. Both lent games wait for it before their first command.
- startSh2 sets the values the bus registers have after a reset. Sega Rally tells its processors apart by the sign of BCR1 (FFFFFFE2). With 0 there, both used the same work area.
- The second processor keeps a loop of up to 64 bytes as its cache would hold it (shLoop, loopAt, loopTo, loopOps in sh2.blood). Sonic 3D Blast loads a new program over the loop that processor waits in. The rest of the cache is still not modelled: a longer stretch of old code that a game relies on would fail.
- workTable now also fills 0x260, 0x284, 0x288, 0x29c and 0x2dc. The meaning of 0x288 (start the next disc) and 0x29c (0 is good) was worked out from how games use them.
- The user lent the data tracks of Sonic 3D Blast and Sega Rally, with silence in place of the music. They were deleted afterwards. Run headless: Sonic from the logos through film, title and map into Green Grove Act 1, Sega Rally through its opening, menus and the first seconds of a race. Disc music was not heard. Panzer Dragoon Saga was not run, as its disc is over the copying limit. It had the first fault too.
- A picture of a Sega Rally race takes about 13 ms on the build machine, of the 20 ms a European console has.

### 0.19.5 trails in Panzer Dragoon Saga

- The user confirmed that Sonic 3D Blast and Sega Rally play in 0.19.4. In Panzer Dragoon Saga Edge left copies of himself wherever nothing is drawn behind him.
- The game asks for the shown side to be cleared only while the screen is dark: it sets bit 3 of the first register of the shape chip in the interrupt at the end of a picture and takes it back as the next begins. We looked at that bit before the interrupt had run. vdp1Swap now looks at it as the sides change, and vdp1Blank is gone.
- Continued from the user's quit save without the disc for 480 frames in all directions, without trails. The dark seams in the walls are drawn by the game. In the recording a strip of an older picture stood below a film. It fits the same fault, but the film was not run here.

### 0.19.6 Dragon Force

- The user confirmed Panzer Dragoon Saga with 0.19.5. In Dragon Force, parts of the opening logo flickered around the film, and the start menu was sluggish.
- Both had one cause. Games ask for the other side (3 in the second register of the shape chip) in the interrupt that begins a picture. We changed sides just before that interrupt, so the change came one frame late. Games ran at half speed, and Dragon Force wrote its next list over the one that clears the second side. vdp1Swap now runs at the end of the first line (3/4 into it), before that line is drawn.
- Clearing in the dark (0.19.5) moved to vdp1Dark, which still runs at the start of that line, before the interrupt takes the switch back.
- The leftovers only show if the logo is skipped while it flies in. Skipping at 480, 520 and 560 frames gave them every time before, and not now. In the menu, presses of four frames were lost before and all three count now.
- Continued from the user's saves, Panzer Dragoon Saga changes its picture 30 times a second. That costs more time on the PC: about 12 ms a frame on the build machine.
- The user lent the disc. It ran from the start through country select into the first talks, and was deleted afterwards. Battles were not reached. Ask again for any other game.

### 0.20.0 Universal diagnostics

- Passed 235 Windows tests. Confirmed a 17-frame live replay, report and rating on an isolated copy of Sky Relay.

- diagnostics.blood reads the shared Session, Meter and Stream. F3 shows process CPU time per elapsed time and pre-volume audio peak when there is room. F8 pauses for the last reading. Idle warnings combine sparse picture sampling and a 16-address history. Never treat this heuristic as a crash or update ratings automatically.
- The F8 recorder clones the active session without its rewind history. It records up to 600 resolved input frames, including both pads, clocks, sticks and gun coordinates. Replay uses a second clone, feedSession and advance without battery, slot or resume writes. Full image and sound checksums plus the primary PC and fault flag catch differences. Static setup and accessible disc data are assumed. Clear the trace to free its copies.
- F12 overwrites Diagnostics.local.txt with measurements only. Ratings use the library key plus .rating and show in Details. Leave old history and setup schemas alone. Test all adapters with the diagnostic replay test and keep user game data out of fixtures.

### 0.21.0 Nintendo 64

- Branch `feature/n64-0.21.0`. System 16, demo 17. All 249 tests passed on Windows with check and lint clean. The user will test commercial games. Development used only generated programs. No commercial compatibility claim. All emulator and firmware logic is Blood. Hardware references for task layouts include the Nintendo 64 Programming Manual and Hack64 command field tables. No external emulator code, ROMs or firmware are included.
- ultra.blood normalises byte order up to 64 MiB and loads the first MiB of payload at the entry address with 8 MiB RDRAM. The startup is a post-boot approximation. The VI runs a fixed 320 by 240 presentation at 50 or 60 Hz. CPU Count, interrupts, RSP slices and audio run from the same loop. ultracpu.blood interprets MIPS III with integer, branch delay, COP0, TLB and floating-point operations. The timing, exception and cache model is incomplete. Check EPC, Cause, PC and the last instruction class first.
- ultrasp.blood handles DMA, scalar and partial vector execution. Standard task headers live at DMEM FC0, microcode data at FD8, list address at FF0. ultragfx.blood recognises some Fast3D-family tasks, transforms vertices and rasterizes triangles. ultradp.blood handles raw commands, image formats and scanout. Texture memory, filtering, combiner, clipping, lighting, depth and vector accuracy need more work. ultraaudio.blood implements a subset of the standard audio task commands and approximate ADPCM, resampling and mixing. Other programs fall back to SP interpretation. Device work limits prevent runaway transfers and drawing.
- F7 reuses PadChoice.pad for Controller Paks and .fm for EEPROM size. ultrasave.blood keeps the first 32 KiB of the per-game file for SRAM, followed by 2 KiB EEPROM, 128 KiB FlashRAM and two 32 KiB Paks. ultrastate.blood omits the ROM and stores only nonzero memory pages. Rewind is sparse. Different byte orders have different save keys.
- ultrademo.blood generates Ion Run, which controls SI, VI, AI and the display processor through CPU instructions. The first live run measured 60.3 FPS and exposed excessive audio peaks. Scissoring the road to the framebuffer stopped the moving markers overwriting the audio buffer. ultratest.blood checks independent guest programs, hardware tasks, storage, ZIP intake, startup, state restoration and both TV timings.

### 0.21.1 Nintendo 64 compatibility

- Branch feature/n64-0.21.1 follows d5b229c. 255 tests passed on Windows, check and lint clean. Six new generated regressions cover TLB faults, branch delay recovery, wired mappings, tiles, lighting, colour cycles, blending and strip budgets. Ion Run started and steered in the Windows build.
- GoldenEye 007 was executing unmapped memory after a missing TLB exception. ultracpu.blood now handles refill, invalid and modification faults, page sizes, ASIDs and wired replacement. A frozen 0.21.0 checkpoint is already inside an exception. Use Details → Restart. A fresh boot ran 2,200 frames in the isolated harness. Start and A reached the Select Mission / Multiplayer menu.
- Super Mario 64 resumed a 0.21.0 title-screen quick save. Start and A reached the opening letter in 1,020 frames. The face is visible again, though shading is approximate. Neither test verifies in-level play, performance or sound. No cartridge changes, game-specific branches or snapshot format changes.
- ultratile.blood models task-local texture storage in logical row order, signed addressing, lighting, colour combining and overlays. ultragfx.blood adds perspective correction, packed four-triangle commands, culling and partial mode writes. Charge rectangles for the clipped pixels drawn. Charging by screen position discarded the lower strips and subsequent geometry. ultradp.blood estimates the height of intermediate-width images from a 4:3 ratio. Check full VI scaling, texture filtering, LOD, fog, clipping and audio next.

### 0.21.2 Nintendo 64 textures and instruction fetch

- Branch feature/n64-0.21.2 follows 7d4608a. GoldenEye's mission-select portrait was scrambled on alternating rows. ultratile.blood now tracks DXT parity per loaded 64-bit word. Indexed textures use a task-local palette loaded from both TLUT coordinates and the destination bank. Check RGBA16 and IA16 modes separately. Raw RDP and 32-bit split banks are still approximate. Fast3D tile slots 1 to 7 no longer fall through to the raw unsupported-command counter. Previous snapshots may retain an old counter. Fog colour (56) is still unsupported.
- Checked the file and mission menus from a fresh boot, then an isolated Dam resume through the switch to first-person. The 0.21.1 Windows report measured 32.6 FPS and 54% speed. A separate 300-frame headless run of the newer resume took 8.63 s before the fetch cache and 3.76 s after, with the same rolling pixel and PC checksum. The muted 0.21.2 Windows copy using the latest Dam resume measured 57.9 to 59.4 FPS and 97 to 99% in short F3 samples through the intro and first-person view. Dark sky and some geometry gaps remain. No full mission, sound or multiplayer verification. Ion Run ran at 60 FPS. Windows passed all 259 tests with clean check and lint.
- ultra.blood allocates UFetch on the stack per frame. ultracpu.blood caches only successful 4 KiB instruction page translations. Reads still fetch live RAM. EntryHi writes, TLBR, TLBWI and TLBWR must invalidate. No snapshot change. F8 input recording is memory-only. F12 writes a diagnostic summary, not a recording.

### 0.21.3 Nintendo 64 rendering and audio

- Branch feature/n64-0.21.3 follows 7167e16. User F12 reports showed good speed and changing images despite a repeated PC in Mario. The old report counted only recognised audio lists. Both games send type 2 tasks through the RSP interpreter. Keep those jobs on that path. F12 now separates the paths and reports DMA transfers, pending stereo time, short frames and trims. Rendering counters include clipped input triangles, filtered and fogged raster triangles, embedded packets and skipped display commands. Counts can overlap.
- ultraclip.blood clips homogeneous vertices against the eye and six frustum planes before perspective division. ultragfx.blood handles the Fast3D look-at vectors, fog coefficients, fog colour and blend threshold. ultratile.blood uses three-point sampling after tile shifts and origin offsets, then wraps each neighbour. ultrapacket.blood decodes RDP triangles carried by the older half-command stream. Check packet length and terminator before consuming any tail. The Dam sky uses a 40-word shaded textured triangle. Full RDP depth, LOD, blender, fog and antialiasing accuracy remain open.
- ultra.blood tracks the fractional stereo DMA phase, interpolates samples and estimates AI length with two host frames reserved. AI completion interrupts are still immediate. Old resumes can carry over 200 ms of delayed audio and trigger one trim. UltraMetrics defaults when loading older JSON. Keep counters and phase in checkpoints. Test stereo continuity and F8 replay after changes.
- In isolated 600-frame runs using 0.21.2 resumes, the Dam showed a continuous road and textured clouds. The castle bridge and HUD were visible in Super Mario 64. GoldenEye issued 300 SP audio jobs and Mario issued 600. Each reported one initial trim, zero subsequent short frames and zero skipped display commands. Both runs were offline. In isolated, muted Windows checks, Ion Run started, the Mario bridge measured 59.9 FPS and the busy Dam scene sampled 52.4 to 57.8 FPS. The Dam F12 export showed SP audio, 2 ms of internal stereo pending, zero short frames and zero skipped display commands. F3 measures host presentation. No full level or listening verification. Profile the renderer before adding more per-pixel work. All 265 tests passed with a 120-second timeout after a drive stress test timed out at 30 seconds during a parallel build. Check and lint passed. Six new regression tests use generated inputs only.

### 0.21.4 large ZIP DEFLATE block limit and N64 RGBA32 tile loads

- Branch `feature/zip-deflate-0.21.4` follows 592b710. `inflate` in `zip.blood` previously capped DEFLATE streams at 4,096 blocks, which caused valid 32 MiB N64 `.z64` ZIP archives (e.g. Ocarina of Time with 5,737 blocks) to fail unpacking and be rejected on import.
- The block cap now scales with the expected output size (`4096 + limit / 512`), allowing large N64 (up to 64 MiB) and Neo Geo (up to 128 MiB) ZIP archives while still rejecting runaway empty-block streams.
- `uLoadTile` in `ultratile.blood` now scales `stride` and `start` by 2 for 32-bit RGBA32 textures (`depth == 3`), matching `uTexel` and N64's split-TMEM `line` units. Previously, multi-row RGBA32 tile loads (such as Ocarina of Time's title logo strips) overwrote the second half of each row and left the lower rows reading stale TMEM. `uDisplay` in `ultragfx.blood` also handles F3DEX2/F3DZEX `G_MOVEMEM` (`0xDC`) LookAt X/Y vectors (`G_MV_LIGHT` offsets `0` and `3`).
- `uScreen` and `uClip` in `ultraclip.blood` and `uRaster` in `ultragfx.blood` now use 1/16-pixel (`12.4`) subpixel coordinates with pixel-center sampling, canonical inside-to-outside edge intersection order during frustum clipping, clamped `[0, 65535]` Z-buffer writes, and `ZMODE_DEC` (`0x0C00`) decal tolerance to eliminate floor polygon cracks, Z-fighting, and coarse vertex-snapping shimmer. Updated the F12 report header in `diagnostics.blood` to `0.21.4`.
- `ultraVideo` in `ultradp.blood` now respects `VI_V_START` (`s.io[138]`) and `VI_Y_SCALE` (`s.io[141]`) with black overscan padding when fewer than 240 active scanlines are configured, preventing row 239 from reading past the active framebuffer into the second buffer when `VI_ORIGIN` is offset by a scanline (the flickering bottom line in Ocarina of Time). `ultratile.blood`, `ultragfx.blood`, and `ultradp.blood` also add 2-cycle `TEX1` (`(tile + 1) & 7`) multi-texture sampling with cycle-2 `TEX0`/`TEX1` swapping, N64 hardware mipmapping/LOD (`G_TL_LOD`, `G_TEXTURE` mip levels, per-pixel UV derivative footprint, and `LOD_FRACTION` trilinear blending), `PRIM_LOD_FRAC` (`Cc == 14` / `Ac == 6`) from `G_SETPRIMCOLOR`, RDP additive blending (`CLR_IN * A + CLR_MEM * 1`) in `uBlend`, 4×4 Magic-Square/Bayer RGB dithering in `dpPixel`, the VI dither filter (`VI_STATUS` bit 16, `0x10000`), the VI divot 3-tap median filter (`VI_STATUS` bit 4, `0x10`), and coverage-based VI silhouette AA (`RGBA5551` bit 0 when `AA_EN` is set).
- `uCachedStep` in `ultracpu.blood` now checks `CP0.Status` bit 29 (`CU1`) on `COP1`, `LWC1`, `LDC1`, `SWC1`, and `SDC1`, raising a Coprocessor Unusable exception (`ExcCode = 11`, `CE = 1`) when `CU1` is clear so `libultra` lazy FPU context switching properly saves and restores `$f0..$f31` and `FCR31` across interrupts (fixing the GoldenEye 007 Start-button fault during the Dam flyover).
- `uDisplay` in `ultragfx.blood` now supports `S2DEX` `G_LOAD_UCODE` (`0xDD`), `G_BG_1CYC` (`0x09`), and `G_BG_COPY` (`0x0A`) pre-rendered 2D backgrounds (`uBgDraw`), and `spVectorMemory` in `ultrasp.blood` adds `LTV`/`STV` (`kind == 11`, with `LTV` DMEM byte-offset rotation) transpose and `LHV`/`SHV` (`kind == 8`) stride-2 vector transfers needed by RSP JPEG decoders (such as Ocarina of Time's Link's House and pre-rendered interiors).
- `dpRect` in `ultradp.blood` now rounds up fractional 10.2 exclusive `xl`/`yl` bounds in 1-cycle/2-cycle mode (`(coord + 3) >> 2`), fixing GoldenEye 007's 1-pixel-tall gunbarrel rifling strips (`y.00` to `y.75`). `ultraVideo` and `session.blood` (`fitPicture`/`shotArea`) now output native hi-res N64 frames up to `640×480` (including GoldenEye's `440×330`) with 1:1 readout while keeping older `320×240` saves compatible (`outW`/`outH` defaults). `uDisplay`, `ultraFrame`, and `spStatus` also defer `SP_IRQ`/`DP_IRQ` for large graphics tasks (`>= 65,536` rasterized pixels, capped at 1.2M Count ticks with immediate `SP_SET_YIELD` support for audio) so heavy hi-res frames pace at authentic hardware speed (~30 FPS during GoldenEye's gunbarrel walk, 0 short audio frames across 2,200 frames).
- Added nineteen generated regression tests in `zip.blood` and `ultratest.blood`. All 284 tests pass on Windows with clean check and lint. The user confirmed the Ocarina of Time title screen, floor, and Link's House interior fixes; GoldenEye's hi-res rifling and pacing await live user testing.

### 0.21.4 Nintendo 64 flicker and speed

- Branch claude/project-thread-gft7gd follows 0.21.3 on main (PR 12). The user reported clipping and flickering in GoldenEye 007. Four causes: corners were rounded to whole pixels and shapes were cut at the sides of the picture, so neighbours no longer met. Depth was stored too coarsely, so markings fought with the ground. Smaller copies of textures were ignored, so distant ground shimmered. Games leave the outermost dots of a line undrawn, which the console hides.
- uRaster in ultragfx.blood keeps corners in sixteenths of a pixel and uses edge functions. Opaque shapes reach an eighth of a pixel further (uEdge), because games let shapes share an edge without sharing its corners. See-through shapes follow the top-left rule so no pixel is blended twice. ultraclip.blood cuts sides only at twice the picture (U_CUT) and the scissor does the rest.
- depthPack and depthOpen hold the console's 14-bit depth. Decal mode compares with a tolerance from the slope. ultraVideo repeats columns 1 and 318 at the edges.
- ultrapipe.blood works out the combiner, texture tiles and blending once per shape (uPipe) and keeps decoded texels in g.texels. Whatever changes texture memory, palettes or tiles must call uStale. A list without the table (UDraw{}) decodes every time, which the tests use for comparison.
- ultrarun.blood is the quick path of the processor. It keeps registers in local variables and hands anything unusual, faults included, to uCachedStep, which stays the complete description. Changes to an instruction belong in both, and a test runs random programs through each. uForget must follow any change to the TLB or EntryHi. A branch to itself followed by NOP now ends the slice in mapped memory too.
- spMath has a quick path for multiplications and logic. spMathAll is the full one, again with a comparing test.
- The user lent GoldenEye 007, Super Mario 64 and Ocarina of Time for testing. The working copies were deleted afterwards. Ask again for any other game.
- On the build machine an average frame of the Dam fell from 23.8 to 15.1 ms (worst 36.1 to 23.7), the castle bridge of Super Mario 64 from 12.2 to 6.6 ms, and the start of Ocarina of Time from 13.8 to 9.7 ms. A cold start of GoldenEye 007 kept 99% speed under Wine. The new version has not run on the user's PC.
- 270 of the 271 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The suite took nine minutes on four cores.
- Ocarina of Time (F3DEX2) runs through its menus to the opening text. The first room shows flat dark colours instead of its textures, before and after this release. That is the next thing to look at. No full level was played and sound was not heard.

### 0.21.5 Nintendo 64 completion interrupt ordering

- Branch fix/n64-zelda-0.21.5 starts at c63277e on feature/zip-deflate-0.21.4. GitHub main at 39977f5 contains a separate 0.21.4 implementation. Both descend from 592b710. Review the divergent renderer and CPU changes before any merge.
- 8107f06 deferred large tasks but G_RDPFULLSYNC (E9) inside a Fast3D list still triggered DP_IRQ immediately via dpSetting. The later scheduled completion could signal a second time. uDisplay now counts E9 and leaves delivery to task completion. Preserve direct FIFO FullSync, small task completion and the yield path. All 286 release tests passed with a 120-second timeout and clean check and lint. Generated tests exercise early, pending, acknowledged and direct interrupts.
- Reproduced Ocarina of Time stuck after one task from both fresh boot and the user's snapshot. The frozen snapshot cannot replay the lost scheduling event. Use Details → Restart. A fixed cold boot reached the title and file selection with 658 graphics tasks in 1,320 frames. The repeated idle PC alone does not imply a stall. GoldenEye reached 1,606 graphics tasks in 2,200 frames, 2,130 frames at width 440, with deferred work still observed and zero short audio frames. No full-level or listening test.

### 0.21.6 Universal regression testing and N64 accuracy

- Branch feature/regression-0.21.6 starts at local 877c0ad. It follows the Zelda fix on the feature line, separate from main. The user confirmed 0.21.5 restored play.
- Run `--regress demos 120 120` twice on the release executable. Allow each run to finish. Inspect Regression/latest-demos.txt and the numbered results.json and BMP files. F8 keys 5, 6 and 7 save the current recording, test demos and test local Games. README covers custom frame budgets, screenshot intervals and explicit baselines. Regression/ is private. Never commit its jobs, test cases, screenshots or reports.
- main.blood dispatches before player startup. regression.blood starts the same executable in a fresh Windows process per game with a deadline of 60 seconds plus 200 ms per requested frame. Workers use bootTrial, feedSession, advance, observe, native picture and audio, then the newest matching saved test via loadCheckpoint and replayFrame. No Drive, battery, quick save or history writers. The cold run uses default settings. Keep the demo adapter, save key assignment, session and checkpoint adapters and all-system round trip test in sync for future cores.
- The standard F12 report remains separate. A persisted F8 case includes private machine data and resolved inputs. A changed checksum can be an improvement. A still menu can trigger a warning. Investigate mismatches with a generated fixture before changing any core.
- N64 changes include signed arithmetic overflow, TRAP variants, instruction and data alignment with delay-slot EPC, VCO-aware vector comparisons, unknown vector instruction diagnostics, S2DEX2 task identification and F3DEX2 G_CULLDL. Unknown microcode still relies on the incomplete SP interpreter. PI status slot 196 uses bit 32 to distinguish pending Count ticks from legacy status writes. PI data still copies eagerly. The scheduler shortens slices near pending PI and DP completion. Preserve 0.21.5 FullSync ordering.

- All 293 release tests passed with a 120-second timeout. Check and lint were clean. Windows validation covered two 120-frame runs with all 16 demos matching, a truncated cartridge reported as Boot failed, and a 10-frame Ion Run case saved in F8 and matched by the background runner. MemFs checks checkpoint replay on every system. The culling fixture must clear all vertex words including Z because the Ion Run startup copy contains graphics there.
- Ocarina of Time completed 1,320 cold frames with 574 graphics tasks. G_CULLDL reduced skipped commands from 9,458 to zero with unchanged rolling video and audio checksums. GoldenEye completed 2,200 frames with 1,719 graphics tasks. Both ended with zero skipped commands and zero short audio frames. No full mission, sustained play or listening verification.

### 0.21.7 Nintendo 64 graphics accuracy

- Branch feature/n64-graphics-0.21.7 starts at the local 0.21.6 commit 6869393. The merge notes below supersede this branch history. No save format change. No game-specific drawing rules.
- ultragfx.blood applies the top-left rule after clipping, so a pixel centre on a shared triangle edge blends once for either winding. Flat shading copies the first colour before clipping without mutating cached vertices. G_MODIFYVTX handles RGBA and ST. Screen XY/Z edits remain unsupported. Linear texture generation uses the angle between the transformed normal and LookAt axes, with clamping at the poles.
- ultradp.blood, ultratile.blood and ultrapacket.blood share primitive depth tests and forced blend selections. The software depth buffer uses twice the integral 15-bit primitive Z. Primitive delta contributes to decal tolerance. This still approximates RDP depth compression and coverage. Primitive depth and blend colours live in the draw context and can reset between lists. Ordered alpha thresholds are deterministic. Noise, memory alpha and intermediate two-cycle blending are approximate.
- Scaled S2DEX backgrounds retain fractional coordinates through clipping and horizontal flip. With no configured mux, use the sampled colour directly. A test caught the previous white shade fallback when triangle texturing was disabled. The average filter uses four samples at the midpoint and three elsewhere. Paired YUV shares chroma through the direct, tile and background paths with fixed conversion coefficients. Programmable SETCONVERT is still missing.
- Compare matching frame budgets and use explicit baseline IDs on repeated runs. The 120-frame demo includes Ion Run but its direct drawing does not exercise Fast3D. The generated pixel tests and commercial cold runs complement it. Look for water seams, shadow overlap, reflection orientation, background seams, cutscenes and transitions in real gameplay next.

- Release checks passed on Windows with 301 tests including 59 N64 tests, zero lint findings and a clean check. Ion Run played in the Windows interface. All 16 demo results matched 0.21.6 at 120 frames and the previous Ion Run checkpoint replay matched.
- Cold regression runs against 0.21.6 completed 2,200 GoldenEye frames (1,719 graphics tasks) and 1,320 Ocarina of Time frames (574 tasks). No short audio frames or skipped display commands. Both audio checksums matched and both video checksums changed. Sampling every 220 frames showed 18 to 327 pixels changed in five of ten GoldenEye pictures and no differences in the six Zelda pictures. The rolling video checksums repeated on consecutive 0.21.7 runs. This is startup coverage only. No hardware comparison, sustained gameplay or listening verification.

### 0.21.7 merge with the flicker and speed work

- main at 39977f5 and feature/n64-graphics-0.21.7 at c800805 share 592b710. Both 0.21.4 changes are now in the same tree. Earlier test results describe the individual builds.
- Keep uRun and uCachedStep consistent. Signed operations that trap, misaligned accesses and CU1-disabled floating point operations go to the full interpreter. PI completion and scheduled FullSync still run around each CPU slice. The fast SP maths delegates comparisons to spMathAll.
- The scanline renderer uses the wider clipping planes and packed depth from main, canonical intersections, centre sampling and 0.21.7 coverage, blending and dither. Primitive depth now uses the same packed representation as triangles. Old snapshots retain their previous depth words until the game clears the buffer. Check with a fresh boot.
- ultrapipe.blood caches texture samples and prepares the combiner. Preserve tile, palette and texture invalidation, midpoint averaging, both texture inputs and the second-cycle swap. The VI repeats the two border pixels at native width. Regression results live outside Git.

### 0.21.7.1 the rest of the 0.21.6 plan

- The number stays below 0.21.8, which the user's plan reserves for sound. package.blood holds it as 0.21.7+1, because the Windows build refuses four parts. The player shows 0.21.7.1. Branch claude/project-thread-gft7gd after PR 14, which merged 0.21.5 to 0.21.7 into main.
- ultrafp.blood: ultraFp returns true if the instruction interrupts the program (cause 15), and then only the control register has changed. Both processor paths rely on that, as the quick one runs it a second time through uCachedStep. Tiny inputs and half of the NaNs are left to software by the console (FP_MISSING). fpFinish takes the nearest double and the direction of the exact result, which covers all rounding directions.
- Unknown instructions cause exception 10 instead of stopping the player, so s.bad now only comes from the work limits. metrics.reserved and metrics.fpTraps count both kinds. Look there in F12 first if a game hangs: a correct game has none.
- ucontrol keeps the fixed bits (uFixed). s.ahead is the progress inside a slice, so that Count moves with every instruction. It is always 0 between slices.
- spMathAll describes every vector instruction. Reserved ones give zero. spInverse and spRoot calculate the two tables. The clips (VCL, VCH, VCR) need carry, cond and extra from each other. spMath clamps from the wrapped 48 bits like the full version.
- ultratime.blood holds the time that is left for the controllers (si), the signal processor's transfer (sp, one more may wait) and the two sound buffers (ai). Data is still copied at the start. Slices in ultraFrame end at the next of these moments. A running signal processor counts its own transfers.
- The sound interrupt comes as a buffer begins. aiLead compares what waits for the host with what the console has yet to play and nudges the length of a buffer by 1/512. It replaces the reserve of two pictures in AI_LEN. 0.21.8 took all of that out again, see there.
- uProgram reads the label of a graphics program: 0 Fast3D, 1 F3DEX, 2 F3DEX2, 5 and 6 the sprite programs of the last two. The real label of the newer one is S2DEX with version 2, which 0.21.7 sent to the interpreter. uDisplay changes the program at 0xdd or 0xaf if the label named before is known, otherwise it counts a skipped command. Sprites are two triangles (g.whole: no wider edges, copy mode allowed). Render mode flags of sprites are ignored.
- Three commercial games lent by the user ran 2,400 frames from a cold start with scripted buttons, without a reserved instruction, floating point error or skipped command. None of them uses the sprite program or changes programs, so that part has only generated tests. The copies were deleted. Ask again for any other game.
- 319 of the 320 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos for 120 frames under Wine.
- Not written: the watch exception, and stopping the main processor while a transfer runs.

### 0.21.7.2 caches and 64-bit addresses

- ultracache.blood holds both caches (16 KB of instructions in lines of 32 bytes, 8 KB of data in lines of 16, written back late) and every CACHE instruction. Lines are picked by the program's address and compared by the place in memory. Only the main memory is cached. Other devices read memory itself, so a program that forgets to write back shows old bytes there, as on the console.
- The lines live in UFetch while a frame runs. uTake and uGive move them from and to s.cache, which is what snapshots hold. Tests that change the program or look at memory use uPlain (no caches) or uFlush.
- A miss costs no time. One instruction still counts as one step of Count, which is two cycles and stands for the average with misses.
- utlb answers with the place in memory, the mark U_HOT if it goes through the caches, or U_MISS, U_INVALID, U_LOCKED or U_WRONG. uWindow knows the address map, uMode the level of the program and its 32 or 64 bits. In 32-bit mode an address must carry on its top bit, otherwise it is an address error.
- pc, next and the control registers 4, 8, 10, 14, 20 and 30 are full 64-bit numbers now, so 0x80000400 is written 0xffffffff80000400. installUltra widens those of older snapshots, which it knows by their missing caches.
- The quick path only runs kernel programs. Everything else goes through uCachedStep.
- c.wait remembers a branch to itself, so later slices return at once until an interrupt moves the program counter. Copying the registers in and out 8,400 times a frame had cost more than the caches do.
- ultraVideo shows black while the register for the horizontal range has no width. Games do that at start-up and between scenes. loadUltra sets the usual range, because the start-up program would have.
- GoldenEye 007, Super Mario 64 and Ocarina of Time ran 3,900 frames with the same sound in every one of the first 1,800 and the same pictures, apart from frames that are black now. Per frame on the build machine: 8.5 to 8.2 ms, 7.2 to 6.6 ms and 12.3 to 12.3 ms.
- 326 of the 327 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine.
- The user allowed these three for this work. The copies were deleted. Ask again for any other game.

### 0.21.7.3 five more Nintendo 64 games

- The user reported black screens in Banjo-Kazooie, Paper Mario and Majora's Mask and scrambled pictures in Star Fox 64, and lent these four and Perfect Dark (Europe). The copies were deleted afterwards. Ask again for any other game.
- uChip in ultra.blood tells the security chip by the CRC32 of the startup program (bytes 0x40 to 0xfff). Chips 6103 and 6106 start the program 0x100000 and 0x200000 below the address in the header.
- Games check what the startup program leaves behind. uLeave copies the part it moves to the bottom of the memory, whose range is read from its own code. Chip 6103 also fills the signal processor's memory with ones and puts 6103 at the start of its program memory, chip 6105 fills it with 0xa4002000. Each leaves its number at 0x310. Without these, Banjo-Kazooie has no sound program and a view cut off near and far, and Perfect Dark stops. The state for 6106 is a guess, as its program is enciphered.
- A drawing task may have an empty list length (Majora's Mask).
- uProgram returns 3 for Perfect Dark's version of Fast3D, known by a sum of its data (uDataSum). Corners take 12 bytes, and command 7 names the list of colours (g.short, g.hues). Another edition of the game may have another sum. Then it falls back to the slow path, whose colours are wrong.
- ultraVideo follows the gamma switch (bit 3 of the status). Star Fox 64 is the only one of the five that sets it.
- uBigSave lists the games with 16 Kbit EEPROM by the two letters of their code. PadChoice.fm is 0 for automatic, 1 for 16 and 2 for 4 Kbit. The list is from memory apart from Perfect Dark, so a missing game needs F7.
- To tell whether a drawing fault is ours, let uTask answer 9 for every program. The interpreter then runs the game's own program, with rough colours but true shapes. This showed that the walls missing in Banjo-Kazooie came from the game's own numbers.
- Run headless with scripted buttons: Banjo-Kazooie into Spiral Mountain, Paper Mario into the castle, Majora's Mask through its opening, Star Fox through part of Corneria, Perfect Dark into a combat arena. No faults were counted. Sound was only checked for level. Majora's Mask takes up to 20 ms a frame in its file menu on the build machine, which is over the 16.7 it has.
- 331 of the 332 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine.
- GoldenEye 007, Super Mario 64 and Ocarina of Time were not run again with this version.

### 0.21.7.4 Perfect Dark menus

- The user reported a graphics glitch at the start of Perfect Dark. In their quick save the cable beside the menu left smears over a sharp, old picture of the room. The game draws a blurred copy of the room behind its menus in every frame, exactly on the near plane. Rounding puts it 2/65536 in front of that plane, and we cut it away, so nothing covered the old picture.
- Some graphics programs do not cut at the near plane. They only cut behind the eye and hold the depth at its least value. uNearCut in ultrasprite.blood finds them: NoN in the label, or for Fast3D the last of six planes at 0x70 of its data, which is 0,0,0,1 for the eye. Perfect Dark's program is of that kind, as its code and planes showed. g.near holds the answer. Ocarina of Time and Majora's Mask bring NoN labels too.
- ultraVideo squeezed the 264 lines of European pictures into 240 and left out every eleventh, which cut through letters. Such pictures now have their own height (241 to 288 lines) at 320 dots. shotArea knows them.
- Continued from the user's two saves without the cartridge: the language and Controller Pak menus look right, and Attempt Repair works. The damaged pak message is the game's answer to our new, unformatted paks. The user did not want the cartridge used for this, so the game past the menus was not checked. Look at the reddish triangles on the floor of the first room and the red square at the ammunition display. No other game was run with this version.
- To continue a save without its cartridge, decode the JSON, call installUltra and give it an empty image. Loading from the cartridge then gives zeros.
- 333 of the 334 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures.

### 0.21.7.5 Conker's Bad Fur Day and Rogue Squadron

- The user reported a black screen in Conker's Bad Fur Day and broken graphics in Star Wars: Rogue Squadron (Europe), with a save of each, and lent Conker. The copy was deleted. Rogue Squadron was not in the Games folder, so only its language menu was seen, continued from the save. Ask again for any other game.
- Conker measures the time since the console was switched on. Count began at 0, so its waits never ended. loadUltra sets it to 15,000,000, about what the original startup takes.
- Conker draws into pictures of one byte a pixel. They were written as two bytes and overran its memory. dpFill, dpUnder and dpPixelCov know all sizes now.
- ultrabright.blood: its F3DEX2 packs four triangles into a command (0x10 to 0x1f) and has lamps with a place and a reach. uProgram returns 4 for it, known by two entries of its table. The formulas were read from its program and agree with the exact route in the pictures compared.
- The exact route is a game's own program run by the signal processor, whose lists dpList draws. dpShape draws those triangles with the same pixels as the short route. s.raw keeps textures and combiner between pieces and is part of a snapshot. s.texels is not.
- Loading goes by the texel size of the picture (dp.grain), not by a tile set in between. All small texels go through the palette while it is switched on. Four byte texels swap pairs on odd lines as the others swap halves (the torn PAUSED sign). K4, K5 and the key constants reach the combiner.
- A pixel with alpha 0 is only left out if its own alpha is its weight in the blender (uReject). The backdrop of Rogue Squadron has alpha 0 everywhere and was never drawn.
- Interlaced pictures: ultraVideo joins both halves if a line of memory is twice as wide as the picture (laced, vWeave). s.low remembers the first half.
- Conker ran 9,000 frames with scripted buttons without a skipped command: logos, opening film, pause menu and a wooden passage. On the build machine a frame takes 12 to 14 ms on average and 44 at worst, and 20 ms on the exact route. Sound was only checked for level. A few white dots near Conker's eyebrows remain unexplained.
- 345 of the 346 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine. No other commercial game was run with this version, although the texture and blending fixes reach all of them.
- The user asked on 30 December 2026 to make the exact route faster next and to aim for full accuracy, before the sound work of 0.21.8.

### 0.21.7.6 the exact route

- The user wants the most accurate emulation possible. **F4 → Exact graphics** (PadChoice.tap 1 for a Nintendo 64 game, s.exact) leaves every task to the signal processor. It is off at the start. main.blood sets s.exact in every frame, and a snapshot carries it so that replays agree.
- ultrafast.blood: spRun is to spStep what uRun is to uCachedStep. It returns early after a port was used, as that may stop the program or start a transfer. A test runs random programs through both. spPick holds the sums and comparisons that spMathAll describes.
- ultraexact.blood draws all lists of the display processor in one and two cycle mode, also on the usual route when a game's program is not known. Fill and copy mode still go to dpShape and dpRect. Facts come from chapter 15 of the Nintendo 64 Programming Manual, the n64brew wiki and the fast64 notes. No emulator source was read.
- What it does as the console: nine bit colours in the combiner (256 is one, up to 383 counts as 255, more as 0), five bit weights in the blender without holding the sum, both blender cycles, eight samples of coverage for a pixel in a checkerboard, coverage in memory, depth of 14 bits with a slope of 4 bits and the Nearer, Farther and InFront tests.
- s.hidden stands for the ninth bits of the memory, two for a half word, with a sum of the half word so that a write by the processor is noticed. Snapshots leave it out, so the first picture after loading can differ at edges.
- Missing in 0.21.7.6 (see 0.21.7.7 for what is left): the order of bytes in texture memory (ours is by lines), the console's table for perspective, colours at the first covered sample, depth between crossing shapes, noise, dithered alpha, colour keys, K0 to K3, the time drawing takes, and the edge filter of the picture output, which only looks at the lowest coverage bit.
- Compared in stills with the usual route: Banjo-Kazooie, Star Fox 64, Paper Mario, Majora's Mask and Perfect Dark from cold starts (1,200 to 3,000 frames). All drew correctly in those scenes. There was no console picture to compare with, so exact is what the documents say and not a measured match. The user allowed these games for this work, and the copies were deleted. Ask again for any other game.
- Per frame over the first 500, on the build machine, usual and exact: Banjo-Kazooie 12.6 and 15.1 ms, Star Fox 64 8.4 and 6.9, Paper Mario 2.8 and 4.3, Majora's Mask 10.3 and 11.8. The figures swing by a quarter between runs. Single frames take up to 60 ms.
- The Windows release is built with a profile (--pgo use=FILE), which made the Linux build 10 to 20% faster. The profile comes from a headless build (--pgo generate=DIR) that ran the games both ways and is not in the repo. A plain build is correct, only slower. The compiler drops the profile of functions whose code differs on Windows, spRun among them.
- 350 of the 351 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures.

### 0.21.7.7 more of the exact route, on several cores

- dpList only collects. s.queue holds the commands and s.queueDp the settings before the first. A FullSync or a full queue sets queueDue, ultraSome returns, and xFlush or xFlushCrew draws. Both also run at the end of a frame, so snapshots never hold a queue. uTask flushes before the usual route draws.
- xParts cuts a list where it changes the picture or depth buffer, or loads a texture from what it has drawn. Each worker (xPlay) goes through the whole stretch with its own texture memory and draws strips of 16 lines, y/16 modulo the number of workers. It keeps lines in w.c and w.z (value times 4 plus the two extra bits), and xStore puts them back. Results must not depend on the number of workers: noise comes from the place of the command and the pixel (salt), never from a running number.
- Threads come from std.tasks. Only main and tests can provide PoolTasks, so main.blood calls advanceCrew. Everything else (replays, the regression runner) uses advance, which draws alone and gives the same.
- Texture memory is now laid out as on the console: odd lines with exchanged halves, four byte texels and film pictures split over both halves, palettes four times in the upper half (uTmem, uColour). There is no palette list and no swap list any more. rawTake converts those of older snapshots.
- ultrascreen.blood follows two patents. US 5742277: six neighbours, second brightest plus second darkest minus the pixel's own colour is the background, and the middle of three beside an edge. US 5699079: every brighter neighbour adds one and every darker one takes one. It is only used with s.exact.
- xDraw starts its values at the exact place of the long edge. 0.21.7.6 dropped the fraction, which shifted lines by up to a pixel and let hidden sides shine through in Banjo-Kazooie.
- Film pictures only convert with the filter bits of the mode off, K0 to K3 count in 128ths (Programming Manual, gDPSetConvert). Keys replace the alpha and pass on the first input of the combiner, which is our reading. X_PART holds our own sums for one over distance.
- dpTicks is an estimate of the drawing time, and s.time.dp what is left of it. FullSync reports its end only then. The signal processor never waits for it.
- Copy mode leaves out holes only if the comparison of alpha is on.
- Still missing or guessed: the drawing time and waiting for a full queue, the console's own noise and its table for one over distance, the place of the first covered sample for textures, crossing shapes (kind 1) are our own formula, the horizontal and vertical scaling of the picture output, its gamma noise.
- Five games lent by the user ran 2,600 to 4,200 frames each on this route without a skipped command and were compared in stills. The copies were deleted. Ask again for any other game. No console picture was at hand.
- Per frame over the first 900 on the build machine with four threads, usual and exact: Banjo-Kazooie 14.3 and 13.5 ms, Star Fox 64 7.1 and 10.5, Majora's Mask 12.3 and 10.1, Paper Mario 4.8 and 4.0, Perfect Dark 9.4 and 13.1.
- 356 of the 357 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures, and Ion Run was played there with exact graphics on.

### 0.21.7.8 timing of the signal processor

- The user reported that Conker's Bad Fur Day slows down with exact graphics as he walks into the main menu, and wants such faults fixed in the hardware model, never for one game. Their save showed the cause: the signal processor ran one instruction for each step of Count and was busy all the time, so 240 frames held 48 new pictures.
- spPlan in ultrafast.blood goes through the program memory once after it changed and notes for every instruction its number to branch on and the steps since the one before (0 means both start together). Whoever writes program memory must clear s.plan. Snapshots leave it out.
- The rules come from the page on the pipeline at n64brew.dev: 62.5 MHz, one plain and one vector instruction together unless they share a register or flag, vector results after 4 steps, loads after 3, a taken branch loses a step, a store exactly two steps after a load waits one. The plan knows only the order in memory, so waits across a taken branch are not counted. That a branch not taken loses nothing, and that the store waits a single step, are our reading.
- Four units are a tick of Count and three a step of the chip. s.time.skew keeps the rest, so the result does not depend on how time is cut into slices. A test checks that.
- spGo runs the program with std.simd: eight lanes in one register, the accumulator as top (32 bits) and low (16), flags as 0 or all ones. s.rsp.v holds i32 lanes for that. spMathAll is the one full description of the vector maths. spMath and spPick are gone.
- vRows in ultrascreen.blood makes some lines of the finished exact picture, so ultraVideoCrew can share them out. ultraVideo does the same alone.
- Continued from the user's save, 240 frames now hold 75 to 76 new pictures (19 a second). The usual route shows 121, because it does its work in no time. The console's own rate in this room is not known. Per frame on the build machine with four threads: 27.8 ms before and 24.4 now, although far more is drawn. The usual route takes 17.1. Of the 24.4, 21 are both processors, which run on one thread.
- The room looks the same as with 0.21.7.7. The usual route draws its walls much brighter, so the lamps of ultrabright.blood are probably too strong there. Not examined.
- No other commercial game was run with this version. The faster chip changes the pace of every game in exact mode, and of those whose sound program runs on it in both modes.

- 359 of the 360 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures, and Ion Run was played there with exact graphics on.

### 0.21.7.9 the drawing chip's clock and the picture output

- The user asked to close the remaining gaps of the exact route. Sources: the wiki at n64brew.dev (pages on the video interface and the drawing chip's registers), the Nintendo 64 Programming Manual, and the times Thar0 measured on a console (github.com/Thar0/RDP-Timing-Tests). No emulator source was read.
- ultratime.blood: DP_SHOWN and DP_HIDDEN hold the time of eight pixels by what a mode reads and writes. dpList guesses the time (dpTicks), as nobody knows yet what will be hidden, and dpSettle corrects it after the drawing (XWork.cost). Everything due is kept as a point in s.time.asked: the ends of lists, the reports (syncs) and the turn of a waiting list. dpMove shifts what was due at the very end.
- dpStatus, dpCurrent and dpCounter answer for the chip. Programs write their lists into a ring and wait for its position. A start that is followed by an equal end is an empty list and still answers the start. Without that three games waited for good.
- The clock counter runs from the start and never stops. The task starter of games with chip 6105 checks once what the startup program left in registers 4, 5, 6 and 11 of the signal processor. If it is wrong, it changes its own first word, and from then on spoils eight bytes of memory whenever the clock ends in seven zeros. loadUltra sets the four registers (of number 5 only the upper digits are known). uDisarm repairs older snapshots, which s.time.fresh tells apart.
- ultraVideo makes 640x480 (640x576 for tall European pictures) with s.exact: vStretch mixes with five bits of fraction, first down, then across, places the picture by the start registers, then takes the square root and its noise. The size of session pictures therefore changes with the switch.
- Crossing shapes (kind 1) adjust their coverage only where the pixel is full together with what memory holds (Programming Manual 15.7).
- While the main processor waits for an interrupt (uWaits), a turn may last until the end of the line and ends early with an interrupt. Drawing time passes with each run of the signal processor. The addresses of a transfer no longer leave the quick path (kind 45).
- Checked with eight games lent by the user, 1,800 frames each with scripted buttons, exact and old side by side in stills, four of them on the usual route too, and with the user's save of Conker's Bad Fur Day (73 new pictures in 240 frames, 75 to 76 before). The copies were deleted. Ask again for any other game. There was no console to compare with and sound was not heard.
- Speed in Conker's room on the build machine with four threads and a profile: 21.0 ms a frame before and 20.2 now. Both processors take 16.7 of it on one thread (17.8 before), drawing 2.3 and the larger picture 1.3. The signal processor runs 1.2 million instructions a frame there, so more needs another way of running it, not another small change.
- Not settled by any document found: the console's noise, the exact digits of its one-over-distance table, whether textures too use the first covered sample at edges, the fraction bits of the stretching, the time to set up a triangle and what a texture load waits for. Ours are guesses there. These need a console or a new measurement.
- 363 of the 364 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures. Super Mario 64 was played there with the switch turned on and off, with quick save, slot and rewind.

### 0.21.7.10 Yoshi's Story

- The user reported a black screen, with a save, and lent the game (Europe). The copies were deleted. Ask again for any other game. The user also said that World Driver Championship works in 0.21.7.9.
- The save showed the main thread stopped by a load from address 4. The game loads its objects only if the first word of the signal processor's memory was all ones at the start. It also wants 6104 (not 6106) at the start of the program memory and at 0x310, and 0x01ec6021 at 0x164, which is part of the startup program. loadUltra leaves these for chip 6106. The rest of that program is enciphered, so uLeave still moves noise there. Older saves of the game keep the crash. Use Restart.
- To find such checks: the thread list in memory (state 1 is a thread stopped by a fault), then the code around its program counter, then who wrote the word it depends on.
- First game here with the sprite program (S2DEX 1.06, changed by command 0xaf). The low half of the command for the matrix is the place to write to: 0 is the whole matrix, 2 only its last part. We took it for a length, so the whole one never arrived.
- Texels of the kind that names colours of a palette are plain numbers while the palette is switched off (tTexel). The game puts its scenery together that way, in pictures of one byte a pixel. That a small number carries the number of its palette in the upper half is our reading.
- Run headless with scripted buttons for 5,500 frames in both graphics modes: logos, title, menus, the first level with enemies, losing a Yoshi and choosing the next. Both modes show the same scenes. No skipped commands and no short sound. Sound was only checked for level.
- 364 of the 365 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures. No other commercial game was run with this version, although the two drawing fixes reach all of them.

### 0.21.7.11 Banjo-Tooie

- The user reported a black screen and lent the game (Europe). The copy was deleted. Ask again for any other game.
- The game keeps the set-up of its scenes locked. It writes a question to 0x30 of the controller chip's memory with command 2 in its last byte, reads the answer back and opens the file with it. uAnswer gives the answers, only for cartridges with chip 6105. The arithmetic comes from a talk about the chip itself (Ryan, McMaster and marshallh, Recon 2015), not from an emulator. Three files of the game open with it and unpack to exactly the size they name. The last nibbles of the fifteenth byte are not used by the game.
- After that the opening showed its scenery without actors, for good. The game compares two words of memory at 2fb1f4 and 2fe1c0 (its code at 8001d534). They are left there by the startup program, whose last transfer from the signal processor writes 24 pieces of 8 bytes, 0xff0 apart, from 2fb1f0 on (registers set at 0x848 to 0x86c of the cartridge). uScatter does the same. That the pieces begin at 0x738 of the cartridge follows from the two words, the other 22 pairs are therefore likely but not checked by this game.
- Such a check does not stop a game, it only spoils it. If something is missing without a fault, look for reads of the uncached memory (0xa0000000 on) during the start.
- Older saves of the game keep the fault. Use Restart.
- Command 2 is answered at once. How long the chip takes is not known.
- Run headless with scripted buttons: 24,000 frames in the usual mode through logos, title, save choice and eight minutes of the opening story, and 5,000 with exact graphics up to the card game. The demos that follow the title ran too. Both modes show the same scenes. No skipped commands and no short sound. The user's own control of Banjo was not reached, and sound was only checked for level.
- 366 of the 367 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures. No other commercial game was run with this version. The pieces of the startup program now lie in the memory of every game with chip 6105.

### 0.21.7.12 higher resolution and console speed

- The user agreed to both as extras on top of the exact base, off at the start and kept per game (Extra in setup.blood, extra.local.json, as older versions refuse new fields). chooseUltra sets s.fine, s.pace and s.exact in every frame. Resolution switches the exact route on.
- ultralarge.blood: xFlush draws each stretch of a list twice, once as before and once with XWork.scale into a copy (ULarge) of the picture and of its depth. xGrown multiplies a shape. Both run in the same crew. Textures are always read from the memory, in the usual size.
- The memory never learns of the copy. ULarge.was holds what the memory had after the last drawing, and largeTake replaces eight pixels in the copy where it differs. A list that draws into the depth marks its lines as stale (largeKeep), so that no part of an old shape stays at an edge.
- Copies hold eight bits per colour without dithering, also for pictures of 16 bits. The lines a worker keeps are packed now (xAt), for both sizes.
- Rectangles never look past the texel of their last usual pixel (lastX, lastY), or seams would show between tiles. Unfiltered ones keep the texel of the usual pixel.
- Pictures below 256 dots a line, with 8 bits, or that the program writes itself have no copy. No copy gets more than 1360 dots a line, so a game that already draws 640 stops at 2x (largeScale).
- largeOpen finds the copy for what the video output shows and makes s.wide with 320 times 2, 3 or 4 dots. Snapshots, slots and previews hold a 640 dot version (largeShrunk, shotPicture). After loading, the first picture is coarse until it is drawn again.
- s.pace counts quarters. uRun gets more instructions for the same ticks, spRun more units, and dpBusy shorter times. Count, transfers, sound and the picture keep real time. s.ahead counts instructions, uAhead turns them into ticks. The usual route is sped up only on the processors, as its drawing takes no time.
- Ran headless with games lent by the user, whose copies were deleted. Ask again for any other game. GoldenEye 007, Super Mario 64, Ocarina of Time, Banjo-Kazooie, Paper Mario, Majora's Mask, Star Fox 64 and Perfect Dark for 1,200 frames at 3x: the memory at the end was the same byte for byte as at 1x. These, Yoshi's Story and Banjo-Tooie looked right in the stills seen. A thin dashed line showed at the frame of a picture in Star Fox 64, where two shapes no longer hide their seam.
- At 200% nine of them ran 2,100 frames without a fault. GoldenEye 007 made 1,319 new pictures against 901. The others gained 0 to 15% in these scenes, as most wait for the screen.
- Cost on the build machine with four threads, Majora's Mask over 700 frames: 7.6 ms at 1x, 19.9 at 2x and 34.8 at 3x. It is nearly all pixel work in xDraw and spreads over up to 16 threads. The profile for the Windows build is ultra10, the one of 0.21.7.9 with runs of the generated scene added.
- 374 of the 375 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures, and both switches were used there in Ion Run. No sound was heard, and nothing ran on a real graphics card.

### 0.21.7.13 Jet Force Gemini

- The user reported a stop in the first scene of the intro, with a save, and lent the game (Europe). The copy was deleted. Ask again for any other game.
- The save showed the drawing thread stopped by an instruction that cannot be there. The eight bytes at that place were bytes of the sound program. That is the trap described under 0.21.7.9: the starter of tasks spoils memory if its check of the start failed. This game has a newer edition of it.
- The newer check also adds up register 13 of the vector unit. Part of the startup program of chip 6105 runs on the signal processor and is in the memory from 0x284 on (uLeave). It adds up the first 4 KB of the game, eight sums side by side, and leaves them there. uAddUp does the same. The sum over the game's own code (b61a) lies in the range it accepts, and the starter from the save took the right way with it and the wrong one without.
- The first word of the starter tells which way it went: 08000440 is good and 08000443 is bad. In the older edition these are 08000436 and 08000439.
- Older saves of the game keep the damage. Use Restart.
- Run headless with scripted buttons: 12,750 frames with exact graphics, through menus, a new game and the story into the first level, where Juno walked and the menu opened, and 6,000 in the usual mode up to the story. The usual mode does not know the game's graphics program, so both draw it the exact way. No skipped commands and no short sound. A frame took 13.6 ms on average on the build machine, of the 20 a European console has, and 65 at worst while other work was running. Sound was only checked for level.
- With exact graphics a thin light line can stand at the very right edge of the picture, in the column that games leave undrawn and televisions hid.
- 375 of the 376 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures. No other commercial game was run with this version. The registers now hold the sums in every game with chip 6105.

### 0.21.7.14 larger pictures on the graphics card

- The user reported massive slowdown at 4x with 200% console speed and allowed any language for the graphics card.
- xFlush only notes the larger drawing now (LJob in ultralarge.blood): commands, settings, what the program wrote into the picture, and the 4 KB pages that textures are loaded from. ultraFrameCrew does the jobs of the last picture beside the next one. If the picture to be shown is one that still waits, largeWaits has them done first, so nothing is shown late.
- The dots of the copies belong to the workers (LBack.lots, strips of sixteen lines) and are drawn where they lie. The number of lots is set with the first job. Results never depend on it. Tests read a dot with largeDot after largeCatch.
- With s.card.on the jobs become packs of plain numbers (cardPack) and painter.blood runs them. The order of numbers in a state (96 words) and a shape (64) is shared by ultracard.blood and cardtext.blood. Shapes are sorted into squares of 16 by 16 dots, and each dot goes through those of its square in order.
- Only the player sets card.on (choosePainter). Snapshots, replays and the regression runner never use the card; ultraFrame switches it off and starts the copies anew. paintAll has to follow every advanceCrew, before the picture is looked at.
- `"Blood Arcade.exe" --card-check` draws 40 scenes both ways, 34 of them with random settings (paintStorm), compares every dot of picture, copy and depth, and writes Card.local.txt with times. All were the same under Wine with Mesa's llvmpipe. Run it after any change to xDraw, xCycle, tapFilter, tTexel, vExact or largeLines. glslangValidator accepts the three programs.
- A list that reads the memory without loading a texture first cannot go to the card (card.off), and the processor takes over. The same happens after 60 turns if the card takes more than 12 ms on average (PAINT_SLOW). F12 names who draws, the time and the reason.
- The check found two faults in xDraw, which are fixed: the first cycle could see the last pixel's result, and a mode that keeps coverage without smoothing did not read it. Both reach exact graphics at the usual size, in rare modes.
- Times of the generated scene at 4x on the build machine with four threads: the larger drawing took 35 to 44 ms before and 15 to 25 now with the processor. Packing for a card takes about 0.5 ms. The card itself was never timed, as there is none here. No commercial game was run with this version.
- Console speed still depends on one thread, which runs both processors of the console. More would need them translated into the computer's own code.
- The Windows build uses the profile n64-0.21.7.14, the one before with runs of the generated scenes added.
- 377 of the 378 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The Windows build ran all 16 demos under Wine with unchanged pictures. Ion Run was played there at 4x and 200%, with saves, rewind, a matching replay and the switch to the processor, but with a software card only.

### 0.21.7.15 timing of the main processor

- The user asked for the finished larger picture to stay on the card, for the timing of the processor and for small drawing details. They want everything to stay inside the emulator and left out translating game code for now.
- Sources: the documents of Accu64 (github.com/rcombs/Accu64, docs only), which hold measurements on two consoles, and the headers of libdragon. No emulator source was read.
- uRun now gets cycles, two to a tick of Count. UFetch.k counts them, and what an instruction takes beyond the slice is owed by the next one (s.time.over). Everything is charged in ultracost.blood, by both paths alike, and only with UFetch.timed. uBegin sets that. Tests that count instructions leave it off.
- s.ahead counts ticks at the usual pace. In a timed slice that is half of k.
- Charged: multiplying 5 cycles (8 with 64 bits), dividing 37 and 69, floating point by kind and with its short ways (fpCost), one cycle for a result of a load or of floating point that the next instruction reads (UFetch.held), a line of data 40 more and 36 right after another, of instructions 44, 32 for a changed line that has to go back, 32 for a read of memory past the caches, 10 for the interrupt registers, 21 for other chips, 213 for the cartridge, 2959 for the controller chip, and four waiting writes of 15 each.
- Our reading: the 36 for a line within eight cycles of another, 15 for a write in every case, and that MTC1 comes late too. Not charged as nobody measured it: exceptions, ERET and the table of pages. Not modelled: other chips that use the memory at the same time, which can double a read.
- LCard.there says that the window's texture is the picture, LCard.stale that s.wide is not. paintKeep copies the drawing into the texture on the card. paintFetch brings it to the memory for saves, previews, recordings, rewind points and ghosting. Whoever looks at s.wide in the player has to call it first. The card's time now comes from its own clock (paintClock), as nothing waits for it any more.
- Drawing: with two cycles the first one's alpha is compared. Coverage from alpha counts 255 as 256 and nothing else. Without smoothing the first sample decides alone, and a count of nothing is stored as seven. A step back between texels counts one less (xApart). A block of 2 KB takes 820 steps to load and each load 65 more. Triangles have no time of their own beyond their lines.
- Three faults of the chip are only drawn at the usual size: the second texture input of the last cycle is the first texture of the next pixel, the shade's alpha in the second cycle of the blender belongs to the next pixel, and memory in the first one to the pixel before (lateTexel, lateShade, lateUnder in xDraw). Next is counted from the long edge of a shape. What the last pixel of a line sees is our guess.
- Still guesses, as no document settles them: the console's noise, the digits of its one-over-distance table, key colours between whole steps, the time of tile loads by line.
- The generated scene of Ion Run takes 2.4 ms a frame at 1x and 5.2 at 4x on the build machine, 5.0 and 8.0 before, as the processor waits like the console's instead of asking the picture output all the time. Games do that less.
- No commercial game was run with this version: the user had not answered yet whether the uploaded ones may be used, nor whether the drawings of Accu64's test program may be compared with ours. Ask first. If a game stops, set UFetch.timed to false in uBegin and halve the cycles in ultraSome to see whether the timing is the cause.
- 382 of the 383 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine with the same pictures as 0.21.7.14, and Ion Run was played there at 4x with saves, rewind, fullscreen, a recording and its replay, on a software card only. The Windows build uses the profile n64-0.21.7.15.

### 0.21.7.16 measured against a console

- The user allowed two things: testing the timing of 0.21.7.15 with the eleven games they had uploaded, and running the drawing tests of Accu64 (github.com/rcombs/Accu64) through the player. Its expected values were qualified on consoles. Only its documents, expected values and decoders were read, not its generators and no emulator source. The cartridge was built here from its source and is not in the repo.
- The eleven games (Banjo-Kazooie, Star Fox 64, Majora's Mask, Paper Mario, Perfect Dark, GoldenEye 007, Super Mario 64, Ocarina of Time, Yoshi's Story, Banjo-Tooie, Jet Force Gemini) ran 2,100 frames each from a cold start with scripted buttons, in both graphics modes, beside 0.21.7.14. No stops, reserved instructions or skipped commands, and the same scenes in the stills. Sound was only checked for level. The copies were deleted. Ask again for any other use of a game.
- Exact graphics matched 35 of the 73 drawing tests before and all 73 now. They cover drawing results only. Its roughly 1,700 tests of processors, memory and timing were not run, as the user was only asked about the drawings.
- What was wrong, all in the shared model:
  - Levels of a texture are also looked for with perspective off and with a single level. The part is 255 from the last level on, but only without sharpen and detail. The least level counts for sharpen too (xLevel).
  - A factor of 256 in the combiner stands for -256.
  - The colour key uses the whole product with its fraction, and widths with four bits of it (xKey).
  - With the switch that puts coverage in place of alpha, that value is compared as well, and alpha times coverage keeps its fraction bits. Without the switch the alpha stays as it was.
  - Beside the coverage in memory the other weight loses its two lowest bits, and coverage counts as four times itself plus three. The difference of the slopes shifts them (xLess). The tests show the shift for the memory's side only. That the pixel's side does the same is our reading. This is what makes edges look a little different in every game.
  - A place held at the edge of a texture still goes through the mask, and places shifted up keep 16 bits.
  - A palette holds each colour four times, and each of the four texels of the filter reads its own (tPicked). Texels of two and four bytes name a colour with their upper byte while the palette is on. Loading a palette from a picture or into a tile of an unusual size leaves the console's gaps (tPalette).
  - Copying into a picture of one byte writes the upper half of the palette's colour (tHigh) and compares that byte.
  - Three bits of brightness become eight by repeating them, not by dividing.
- uAgain in ultracache.blood: the first register of the interrupt unit can ask that the next write fills up to 128 bytes. Programs made with libdragon refuse to start without it.
- The usual route shares tTexel, uWrap and tPalette, so palettes, masks and brightness changed there too.
- 390 of the 391 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine with the same pictures as 0.21.7.15, and resumed a save of that version in Ion Run at 4x. It uses the profile n64-0.21.7.15.

### 0.21.7.17 all of Accu64

- The user asked whether we can beat the best published emulator score on Accu64's 260 tests (172 exact, 15 different, 12 of 12 timings in range) and wants a like-for-like score without shortcuts. The first published version of that cartridge has 260 tests (commit 8a194410 of github.com/rcombs/Accu64), later ones about 1,800. Only its tests, documents and expected values were read, no emulator source and none of its generators.
- Final run in the finished Windows build under Wine, exact graphics on, started from the library like a game, cartridges built here from source. First version, 260 tests: 173 exact, 0 different, 12 timings in range, 0 outside, 74 only record a value, 1 expected fault, nothing skipped. Version of the day (62972f5): 1,038 passed and 506 failed by its own count, with 837 exact and 309 different, 162 timings in range and 197 outside, 253 recorded and 4 missing, and 279 that the cartridge leaves out by itself. That run takes over two minutes, and its result shows for a few seconds.
- On the 260 tests a console itself has 172 and one difference, which comes from the flash cartridge it was started from.
- What changed, all in the shared model:
  - Floating point: with 16 registers the first operand of an odd number is the register below it. Results fill all 64 bits. Singles are rounded once, tiny results are found before rounding, minus zero when rounding down.
  - Main processor: addresses that fail leave the registers of the table of pages behind too (uBlame). A program outside the kernel with 32-bit addresses only gives the lower half. LWR keeps the upper half unless it loads a whole word. MULT takes 35 bits of its second number, DIV of long numbers its console result (uProduct, uShare). SC keeps its link. The watch exception (code 23), the other byte order for user programs and reserved instructions are there. A missing control register shows the last number that was moved to any.
  - Count stands still for a moment after a write. The line of the interrupt unit shows in Cause at once, not only between slices.
  - Data cache: 33 cycles for a line of the open row of the memory, 39 for another, 4.5 more for a store, and the start waits for the next beat of the other chips (1.5 cycles). An old changed line goes back behind the new one while the program goes on (UFetch.quiet). uPayLine and uPayBack hold this.
  - Controllers: a read takes about 43,000 ticks with one and 75,600 with four places asked (joyTime), four times what we had. A second transfer while one runs is refused and marked in the status. Ion Run did exactly that and now waits, so its cartridge and with it its save key changed.
  - Sound chip: its divider only counts in steps of two (uDivider).
  - Signal processor: addresses of a transfer are noted when written and taken as it starts. Its registers show how far a running one has come (spCursor). Nothing answers above 8 MB.
  - Drawing chip: a list has a place of its own for start and end. While a program holds the chip back (freeze) one list is held and one more waits (held, heldNext). Without the second Banjo-Kazooie, Banjo-Tooie and Perfect Dark stopped after three pictures, as their program writes its lists into a ring while the chip is held back.
- Accu64 did not find that last fault, the games did. Always run the games as well after a change to a chip's registers.
- Still different from a console: what several chips cost each other when they use the memory at the same time, how the signal processor's transfers wait for rows of the memory, exact phases of the picture output, instruction cache lines, some widths of posted writes. The tests of these are numbers 1010 to 1043, 1152 to 1160, 1241 to 1293 and most from 2300 on.
- The usual route reports the end of a list at once. If the program holds the chip back at that moment, the report now waits until it is let go (dpTold, s.time.owed). Without that Banjo-Tooie stopped after two pictures in the usual mode.
- The eleven games lent by the user ran 2,100 frames each from a cold start with scripted buttons, in both modes: no stops, reserved instructions or skipped commands, and the same scenes as 0.21.7.16 in the stills. Super Mario 64 has 14 short pieces of sound as it starts, as before (17). Sound was only checked for level. The copies were deleted. Ask again for any other use of a game.
- 394 of the 395 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine: 15 are the same as in 0.21.7.16, and Ion Run counts as new because its program changed. It uses the profile n64-0.21.7.15.

### 0.21.7.18 small rules and near misses of Accu64

- The user asked where more points of Accu64 could be won and agreed to the quick wins: missing small rules and times that are off by a little. The rules themselves were fixed, nothing was fitted to a single test. Sources are the documents, tests and expected values of Accu64, no emulator and none of its generators.
- Result in the finished Windows build under Wine, exact graphics on, started from the library: first version of the cartridge (260 tests) again 173 exact, 0 different, 12 of 12 timings, 74 only recorded, 1 expected fault. Version of the day (62972f5): 1,117 passed and 427 failed by its own count (1,038 and 506 before), with 896 exact and 251 different, 194 timings in range and 176 outside, 252 recorded and 5 missing.
- ultracart.blood: a transfer from the cartridge takes the time that the four numbers of its speed give (the startup program takes them from the first word of the cartridge) and arrives in pieces of up to 128 bytes. A program that looks early sees the old memory. s.time.pi* holds what is under way, s.io[196] the time to the next piece. Odd places and lengths lose or shift bytes as measured. A write by the processor is posted (s.time.io), every read answers with it meanwhile, and a second one is an error (piFault). Loading takes longer now than before, as on the console, so games reach their scenes a little later. Tests call portDone where they only want the result.
- ultraline.blood: the 128 words in which the picture output keeps a line, with the registers 4400038 and 440003c. It is empty and costs nothing until a program first writes to 4400038.
- With pixel type 0 the beam stands still at the top and gives no interrupt. Switching the type on again starts a new picture (s.time.restart), so ultraSome may run more than one picture for the host in a frame, at most eight times. The sound of the part before is dropped, otherwise the lead of the sound grows and its pace changes (test 417 found that). rowOdd and rowFrom keep the refresh of the memory in step with the lines.
- Main processor: UFetch.rows is the open part of the memory for each megabyte, UFetch.last how long the memory counts as busy (after 16 quiet cycles a line takes 1.5 more). A waiting write takes 16 cycles. CACHE has a table by kind, hit and change (uCacheCost). uNeeds compares only the places of register numbers in an instruction, as the processor does, so it also waits before a register is written over. A store that finds its line holds the next load or store for a cycle (U_STORED). A test that rebases k by hand has to rebase last as well.
- A watched place that is hit inside an exception handler interrupts as soon as the handler is done (s.time.watched). SPECIAL 57 and 61 do not exist.
- Whoever writes to memory besides the drawing chip clears the extra bits of what it writes (uBare).
- Signal processor: a fourth number for its vector control registers shows what was on the way last, store numbers that do not exist act like their neighbours, SHV takes nothing beyond byte 15.
- Four tests that passed before do not any more: 282 (only in the full run), 798 and 799 (a fill of clean lines across pages takes 2,318 instead of at most 2,300 cycles, since a quiet memory costs a little more) and 1112 (second transfer to the same place of the instruction memory).
- Most of what is left needs the chips to share the memory cycle by cycle: transfers of the signal processor against its own fetches, refresh, picture output and sound taking turns, and the phases of the controller chip. Another group are cache lines of instructions that are used while they still arrive.
- The eleven games lent by the user ran 2,100 frames each from a cold start with scripted buttons, in both modes, beside 0.21.7.17: no stops, reserved instructions or skipped commands. The stills show the same scenes or, where buttons fell on another moment, other menus of the game. Super Mario 64 has 15 short pieces of sound as it starts (14 before). Sound was only checked for level. The copies were deleted. Ask again for any other use of a game.
- 401 of the 402 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine with the same pictures as 0.21.7.17. It uses the profile n64-0.21.7.15. Two games timed on the build machine take the same time a frame as before.

### 0.21.7.19 more small causes of Accu64

- The user asked for any further quick wins and a new run. The rules themselves were fixed, nothing was fitted to a single test. Sources are the documents, tests and expected values of Accu64, no emulator and none of its generators.
- Result in the finished Windows build under Wine, exact graphics on, started from the library: first version of the cartridge (260 tests) again 173 exact, 0 different, 12 of 12 timings, 74 only recorded, 1 expected fault. Version of the day (62972f5): 1,137 passed and 407 failed by its own count (1,117 and 427 before), with 929 exact and 214 different, 207 timings in range and 193 outside, 256 recorded and 1 missing.
- The memory renews itself once a line of the picture, right as the line begins, and stands still for 81 cycles (U_RENEW). uRenew holds up the main processor if it wants the memory then, uRenewing lengthens transfers of the signal processor and drawing, uStood takes the pause out of the position that spCursor shows. A line that began before the renewal is finished first (U_HOLD). DP_SHOWN and DP_HIDDEN come from measurements that contained the renewals, so dpSpan takes 1.3% off. loadUltra sets the register 4700010 as the startup program leaves it (0x7e3634). With bit 17 off there are no renewals.
- s.time.cut: a write that starts a chip (transfer, list, sound buffer, controllers) ends the slice of the main processor, so the chip begins at that moment. It only counts while the signal processor stands still and the pace is 100%. UFetch.ran says how far uRun came. A write to the status of the signal processor does not end the slice, because the tests of its start got worse with it.
- dpPlain: filling and copying take 34.5 steps a line and 1.16 for each 8 pixels of one byte, in tenths. It fits the measured times at 320 and 512 dots.
- dpCurrent: the drawing chip reads its list up to 240 bytes ahead of what it draws.
- Reading the memory of the signal processor costs the main processor 27 or 28 cycles, fetching instructions there 29 and the wait for the beat. The registers of the memory chips answer only in the mode of the interrupt unit that names the upper half (uChipWord), as four chips of 2 MB.
- Tests that passed before and do not any more: 399 and 2525 (what a register shows at one moment), 964 (a time against the picture output) and 1146 (start of the drawing chip by a program of the signal processor). 24 others pass now.
- Still off in groups: instructions 700 to 754 (two loads in a row, two cycles short; raising the first line after a quiet memory breaks 783 and 790), 4078 to 4106 (times of the exchange with several chips), 1525 and 1595 (what the memory's interface notes about its open rows).
- The eleven games lent by the user ran 2,100 frames each from a cold start with scripted buttons, in both modes, beside 0.21.7.18: no stops, reserved instructions or skipped commands, and the same scenes in the stills. In Ocarina of Time the buttons fell on another moment and opened other menus, as each version did in one of the modes. Super Mario 64 has 17 short pieces of sound as it starts (15 before), Yoshi's Story one (none before). Sound was only checked for level. The copies were deleted. Ask again for any other use of a game.
- 404 of the 405 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine with the same pictures as 0.21.7.18. It uses the profile n64-0.21.7.15.
- When a score is read from pictures of the window, look at their times first. A folder of the last run looks the same.

### 0.21.7.20 speed

- The user chose three things from a list: a new compiler profile, decoding instructions once and skipping more waiting loops. A second core for the signal processor was not part of it. They want to try that with GPT on a branch of its own.
- Everything here has to give the same result bit for bit. The sum of all pictures and sound of a run says whether it does.
- uMark in ultracost.blood turns an instruction into one number: what to branch on (64 and the function for the first kind, 65 for nothing), the two registers it waits for, and whether it needs the data cache. UFetch.mark keeps it next to the code cache, and uFillCode clears it. uRun has one match for both kinds of instruction. uMarked has to agree with uNeeds, which the complete path still uses, and a test compares them.
- spTurns marks a branch that leads back over at most eight instructions that only calculate and ask (bit 15 of a plan). If a whole round left all registers as they were, spGo counts the rounds that still fit instead of running them. The clock register is left out, as it moves by itself.
- The same for the main processor worked, but its check cost more than it saved in most games, so it is not here.
- spRecall keeps the plans of the last eight programs of the signal processor with a copy of each program. Snapshots leave them out.
- mixAll in ultrapipe.blood does the four parts of the combiner at once, vSmooth in ultradp.blood eight pixels of the picture filter.
- Compare variants only with a profile of their own. Without one, the same change looked useless or harmful. Linking with --lto full or --opt 3 gained nothing.
- Time per frame on the build machine, each version with its own profile. Usual mode over eleven games, one thread: 7.3 ms before and 6.2 now (12 to 24% less for each). Exact graphics on one thread: 10.2 and 9.7. Exact graphics with four threads, both processors alone: Banjo-Kazooie 8.7 and 7.3, Perfect Dark 10.9 and 9.1, Super Mario 64 6.2 and 5.7. The whole frame there fell by 13, 11 and 6%.
- The eleven games lent by the user gave the same checksum of all pictures and sound as 0.21.7.19 over 2,100 frames each, in both modes. The copies were deleted. Ask again for any other use of a game. Sound was not heard.
- Accu64 in the finished Windows build under Wine: both cartridges gave every count as in 0.21.7.19 (173 exact, 0 different and 12 of 12 timings of the 260 tests, and 1,137 passed and 407 failed for the version of the day, 62972f5).
- 408 of the 409 tests passed on Linux, with the usual OAuth exception, and check and lint were clean. The card check found no dot that differs. The Windows build ran all 16 demos under Wine with the same pictures as 0.21.7.19. It uses the profile n64-0.21.7.20, recorded from the eleven games in both modes, three of them at 2x or 3x, and the generated scenes.

### 0.21.7.21 performance and accuracy baseline

- Read [N64-ROADMAP.md](N64-ROADMAP.md) for commands, all failing IDs and the proposed sequence. Worktree branch perf/accu64-investigation starts at a456012. The old local main had a pending merge. It remains untouched with local recovery branches baseline/pending-0.21.7 and baseline/0.21.7.20-a456012. No new shader or emulation changes.
- main.blood dispatches two offline switches before library setup. bench64.blood uses the production serial and crew frame functions directly. The optional parts pass mirrors the serial boundaries at 1x with extra host timestamps. Update it if ultraFrame changes. Win.benchMemory reads the process lifetime peak working set. Process time includes hashes and is coarse on short runs. A clock test caught warmup time leaking into the stage breakdown. Timers now reset at the first measured frame, and a regression test checks the sum. Each invocation replaces a latest report. Run commands sequentially and keep Regression/ and Card.local.txt private.
- audit64.blood checks the length and CRC of two official builds for the external observer only. It waits for show_summary after the default countdown, then reads the CPU view including dirty data without a guest read, eviction or write. The first build uses static rows, the second a pointer to a table on the stack. Each row is five big-endian words. Use the exact corresponding ELF, src/report.c, src/accu64.h and src/main.c before adding a new layout. A different revision cannot use an old layout merely because the same number of tests exists.
- On 8a194410 all 260 rows passed, with 173 exact matches, 12 in range, 74 observations and one expected fault. On 62972f5 the 1,823 rows gave 1,137 passes and 407 failures (73.64% of scored rows), 279 default skips and no pending tests. Of the failures, 214 differ and 193 are outside timing bounds. The 929 exact matches include dual results that have separate timing assessments. The missing observation belongs to failed ID 282. Compare rows by ID and keep the default skips visible. Counts alone hide regressions.
- Private inputs were read in place, without save or Drive access. One candidate fell outside the loader size limits. Another had a blank screen and short audio after startup. On the unchanged control, 1,565 of 1,800 frames at the end were blank. Exclude that case from performance claims and investigate separately with permission. These local cases are cold boots with neutral input. Earlier eleven-game figures used a different machine and scripted buttons.
- Windows release tests passed 414/414, including signed timing, cached result inspection, combined scoring, percentile ranks, serial stage parity and warmup accounting. Blood 0.0.25 check and lint were clean. The Windows SDK emitted the known XInput DllMain warning. The installed LLVM profile merger reads format 11. An older tool from another SDK only read format 10. Use matching tools and train each variant afresh.

- The final PGO build matched all 16 demos for 120 frames against a fresh unmodified a456012 release. Both complete Accu64 reports were byte-identical to the plain build. The RTX 4080 Laptop GPU matched all 40 card-check scenes with zero differing dots. See N64-ROADMAP.md for measured times and the limits of those runs.

### 0.21.7.22 memory and rendering

- Starts at 578f6a0 on perf/n64-memory-0.21.7.22. Read [N64-ROADMAP.md](N64-ROADMAP.md) for measurements. Keep 0.21.7.21 as a control. This is a host-side optimisation in Blood. There are no changes to timing, saved state, the GPU shader, or suite scoring.
- In ultradp.blood, vClose used to clone all pixels independently for dither, divot and silhouette smoothing. Dither reads an original row. Divot carries the original left pixel even when it skips the centre. Silhouette smoothing replaces each tap in the row above only after reading it, carrying the original left pixel as it goes. Scratch is local to the call. It can never appear in rewind data or persist across resolution changes.
- In ultrascreen.blood, vStretch writes into s.pixels directly on the serial path. Clear stale borders even for windows narrower than V_DARK. In the crew path return a compact strip and duplicate rows at placement. Replicate the final line after noise and mixing. vBright makes one shared table per picture, using 256 roots when noise is off. Bypass marks, neighbour rows and the slice copy when the screen mode disables repair.
- xPlayPart mutates UDraw directly in serial work including the crew threshold fallback. xPlay still clones per concurrent strip. After joining, store the rows and larger picture before moving out the first worker state. Both ultracard.blood and ultracrew.blood now pass a borrowed command to xTriangle. xCoeff must agree with uCoeff for both halves and all channels.
- ultramemorytest.blood checks twelve 0.21.7.21 generated picture hashes, including a resolution change, odd width, vertical padding, 16/32-bit pixels, noisy gamma and individual filters. The border test starts with a white buffer. The coefficient and gamma tests compare the two representations. All 417 release tests passed on Windows. Check and lint passed.

- Both Accu64 reports matched 0.21.7.21 in every field except the version. All 16 demos matched and the RTX 4080 Laptop GPU had zero differences over 40 generated scenes. All 100 paired and diagnostic reports agreed with the original checksums and warning counts. Three paired runs per case gave 2.7 to 6.0% lower serial exact mean frame times on A to C. Parallel p95 rose slightly. Do not claim an across-the-board speedup. The blank case is unchanged. See N64-ROADMAP.md for the paired table, memory calculations and limits.

### 0.21.7.23 shared memory bus and instruction-cache timing

- Starts at b6d4ff7 (0.21.7.22) on `feat/n64-bus-icache-0.21.7.23` in a separate worktree. All changes are 100% Blood (`ultracost.blood`, `ultracache.blood`, `ultracpu.blood`, `ultrarun.blood`, `ultra.blood`, `ultracosttest.blood`). No shader, save-format or guest-clock changes.
- Instruction-cache refills (`uPayCode`) now drain posted writes, wait for in-flight dirty D-cache writebacks (`c.quiet`), wait for RDRAM refresh (`uRenew`), track open 2 KiB RDRAM rows (`uOpen`: `U_CODE_LINE=85` half-cycles / 43–44 cycles open vs `U_CODE_FAR=100` / 50–51 cycles closed, aligned to the 1.5-cycle RCP beat), and overlap multi-cycle integer/FP execution (`uPayExec` / `UFetch.overlap`) on cold line crossings while keeping `uRun` and `uCachedStep` slice-invariant.
- Dirty D-cache evictions (`uPayLine`) check open-row locality for the incoming line before updating the bank's open row with the victim written back behind it (`uFillData` passes the victim address). `uPayBack` now waits for RDRAM refresh (`uRenew`).
- Uncached RDRAM reads (`uPayRead` and `uPayFetch`) now receive the real physical address (fixing the old `0` passed on uncached instruction fetches), wait for `c.quiet`, track open vs closed RDRAM rows (`31`/`32` vs `40`/`41` cycles), and arbitrate with active SP DMA (`U_SP_BUS=29`) and RDP (`U_DP_BUS=20`) RDRAM traffic via `UFetch.spBusy`/`dpBusy` populated in `ultraSome`, clamped to the remaining transfer/drawing duration.
- Posted writes (`uPayWrite`, `uSetNext`, `uStoreNext`) now open the target RDRAM row, charge `10` cycles for SP DMEM/IMEM vs `16` for RDRAM/MMIO, and add `+2` cycles on uncached 64-bit RDRAM stores (`SD`/`SDC1`/`SCD`).
- Three new generated tests in `ultracosttest.blood` cover I-cache open-row/word-7 execution overlap, clamped SP/RDP bus contention, and DMEM vs RDRAM 32-bit/64-bit posted writes. All 420 Windows release tests, `blood check --all-errors`, `blood lint`, and all 16 system demos (120 frames) passed.
- Accu64 `8a194410` remained 260/260 (173 exact, 0 different, 12/12 timings, frame 717). Accu64 `62972f5` improved from 1,137 passed / 407 failed (73.64%) to **1,148 passed / 396 failed (74.35%, +11 net)** with 279 default skips unchanged: 13 newly passing (`804, 805, 946, 947, 952, 953, 958, 959, 979, 980, 1017, 1158, 2508`) and 2 regressions (`997` `mem.si-load.delta.min` at -45 vs [-40..220], and `4073` `pi.dma-across-count-change`). Ion Run unprofiled exact 600-frame benchmark ran at 1,990 µs/frame (502 FPS, 0 late, 0 short audio). Commercial games, PGO training and `--card-check` were not run for this build.

### 0.21.7.24 event scheduling and SI read burst timeline

- Starts at bac1109 (0.21.7.23) on `feat/n64-events-0.21.7.24`. All changes are 100% Blood (`ultratime.blood`, `ultra.blood`, `ultraporttest.blood`, `ultratest.blood`). No shader, save-format or guest-clock changes. New `UltraTimes` fields (`siRam`, `siRead`, `siWrite`, `siDone`) carry safe defaults and `uTimes` bounds so older snapshots still load.
- `SI_PIF_ADDR_RD64B` (`0x4800004`) no longer writes all 64 bytes into RDRAM at transfer start. Instead, `siElapsed` publishes eight 8-byte bursts every 220 ticks (`40 + (7 - siDone) * 220` before `MI.SI`), updating `SI_DRAM_ADDR` (`s.io[224]`) on each burst while `DMA_BUSY` remains set and `MI.SI` clear. `SI_PIF_ADDR_WR64B` updates `SI_DRAM_ADDR` to `p + 56` at completion.
- `siNext` bounds `ultraSome` slices to the next SI burst or completion edge. `joyTime` distinguishes immediate-terminator PIF packets (`s.pif[0] == 254`, 6,830 ticks) from channel-skip no-wire packets (`0x00...0xfe`, 31,500 ticks).
- `ultraSome` now bounds every slice by CP0 `Compare - Count` (`(s.cp[11] + 4294967296 - s.cp[9]) & 0xffffffff`) even when the CPU is not in an idle wait loop.
- Added a generated SI 8-burst / immediate-terminator test in `ultraporttest.blood` and updated the old eager-write assertion in `ultratest.blood`. All 421 Windows release tests, `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.23 video and audio checksums at 120 frames, and Ion Run exact 600-frame video/audio checksums (`513848636` / `531867776`) were identical.
- Accu64 `8a194410` remained 260/260 (173 exact, 0 different, 12/12 timings, frame 716). Accu64 `62972f5` improved from 1,148 passed / 396 failed (74.35%) to **1,156 passed / 388 failed (74.87%, +8 net, 0 missing observations)** with 279 default skips unchanged: 9 fixed (`282, 545, 546, 552, 553, 554, 557, 997, 4030`) and 1 regressed vs 0.21.7.23 (`1158`, which had also failed in 0.21.7.22). Commercial games, PGO training and `--card-check` were not run; host wall-clock timings were collected on power-saver and are not directly comparable to plugged-in 0.21.7.21/22 runs.

### 0.21.7.25 multicore RSP on long independent spans

- Starts at 6695dad (0.21.7.24) on `perf/n64-multicore-rsp-0.21.7.25`. All changes are 100% Blood (`ultrapar.blood`, `ultra.blood`, `ultrapartest.blood`). No shader, save-format or guest-clock changes. Serial `ultraFrame` is untouched.
- `ultra.blood` factors the single-slice body of `ultraSome` into `ultraSlice` and adds `ultraSomeCrew` for `uRunCrew`. When `ultraParSpan` finds a safe independent span (`>= 384` ticks aligned to 96-tick chunks, RSP active, CPU not idle, `pace == 4`, no pending SP/PI/SI DMA, no imminent AI/Compare/DP-sync IRQ, and adaptive cooldown `f.cool == 0`), `ultraSpanCrew` forks `spRunPure` on an isolated `SpWork` copy of DMEM/IMEM + RSP state while the main thread executes guarded `uRunPure` with a compact RDRAM/cache undo log (`CpuUndo`).
- `spRunPure` stops before any COP0 port read/write (`43`/`45`), `BREAK`, or slow fallback without touching shared `Ultra` state. `uRunPure` stops before any MMIO/SP access, CP0 op, `CACHE`, exception, idle branch, or undo overflow (`PAR_MAX_UNDO = 256`). If either side hits a hazard, `uRollback` restores CPU registers, D-cache/I-cache tags, and logged RDRAM words, sets `f.cool = 8`, and falls back to exact serial `ultraSlice`.
- `ultrapartest.blood` adds three generated tests verifying bit-exact serial-vs-multicore parity on long independent spans (confirming `parSpans >= 4, parFallbacks == 0`), clean rollback on RSP `BREAK` and CPU `MFC0 Count` hazards (`parFallbacks >= 1`), and repeated full-frame scheduling stress under `std.tasks.PoolTasks`.
- All 424 Windows release tests, `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.24 at 120 frames (0 need review). Ion Run `--bench64 exact` and `--bench64 crew` produced identical 600-frame video/audio checksums (`513848636` / `531867776`; crew `2,334 µs/frame`, 428 FPS, 0 late, 0 short audio). Accu64 `8a194410` remained 260/260 (frame 716); `62972f5` uses serial `ultraFrame` and was not re-run. Commercial games, PGO training and `--card-check` were not run.

### 0.21.7.26 parallel rasterisation (predecode once and strip-bin)

- Starts at f01f917 (0.21.7.25) on `perf/n64-parallel-raster-0.21.7.26`. All changes are 100% Blood (`ultracrew.blood`, `ultralarge.blood`, `ultrapartest.blood`). Release executable is now tracked at `Downloads/Blood Arcade.exe` (`!/Downloads/*.exe` in `.gitignore`). No shader, save-format or guest-clock changes.
- `xPlanPart` in `ultracrew.blood` decodes every triangle (`xTriangle`) and 1/2-cycle rectangle (`xRect`) once per `XPart`, computes a 64-bit worker strip bitmask (`xStripMask`) from clipped `[y0, y1)` bounds, and records each worker's final draw index (`last[k]`).
- `xFlushCrewWith` skips thread dispatch when `plan.active <= 1` (single-strip HUDs) and otherwise runs `xPlayPlanned` / `xDrawPlanned` across `n` workers: each worker skips non-intersecting draws with a single bitmask check, borrows predecoded `XShape`s directly, and stops after `last[k]` for `k > 0` (worker `0` finishes state/TMEM updates for the next `XPart`). `largeWorkCrew` in `ultralarge.blood` uses the same `xPlanPart` / `xDrawPlanned` path at 2x–4x resolution.
- Added a generated test in `ultrapartest.blood` verifying bit-exact parity across worker counts `1, 2, 3, 4, 6` (framebuffer, hidden coverage bits, `time.asked`, `dp.seed`) plus single-strip HUD detection (`plan.active == 1`).
- All 425 Windows release tests, `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.25 video/audio checksums at 120 frames. Ion Run `--bench64 exact` and `--bench64 crew` matched bit-for-bit (`513848636` / `531867776`). RTX 4080 Laptop GPU `--card-check` passed all 40 scenes at 2x–4x with 0 differing dots. Accu64 `8a194410` remained 260/260 (frame 716). Commercial games and PGO were not run.

### 0.21.7.27 in-app updater

- Starts at b9bb16b (0.21.7.26) on `feat/in-app-updater-0.21.7.27`. Implemented in 100% Blood (`upgrade.blood`, `upgradetest.blood`, `main.blood`, `intake.blood`) using existing WinINet (`Net`) and Win32 (`Win.commit` / `MoveFileExA`, `Win.openPath` / `ShellExecuteA`) bindings—no external scripts or helper tools.
- Adds an **Updates** row in **Settings** (`Check now` → `Download` → `Install & restart`, with `Cancel` and sidebar progress bar in `fetchBox` while downloading).
- `stepUpgrade` checks `https://raw.githubusercontent.com/JamesKempDev/Blood-Arcade/main/package.blood`, parses and compares the version against `APP_VERSION`, and downloads `Downloads/Blood Arcade.exe` incrementally (~25 ms budget per library frame, with `Range` resume on retry) into `<exePath>.new`.
- Before replacing the running executable, `swapUpgradeFiles` validates PE `MZ` magic bytes and minimum file size (`1 MB`), renames `<exePath>` → `<exePath>.old` and `<exePath>.new` → `<exePath>` (rolling back on failure), launches the new executable, and exits cleanly. `cleanOldUpgrade` deletes leftover `.old`/`.new` files on next launch.
- All 430 Windows release tests (including 5 new updater tests in `upgradetest.blood`), `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.26 at 120 frames (0 need review). Live end-to-end GitHub download and self-restart were not executed against `main` yet (will be exercisable once PR #26 and #27 are merged so `Downloads/Blood Arcade.exe` is on `main`).

### 0.21.7.28 RSP fast-path & multicore rollback fix

- Starts at cc21234 (0.21.7.27) on `perf/n64-boost-rsp-0.21.7.28`. All changes are 100% Blood (`ultrafast.blood`, `ultrapar.blood`, `ultrapartest.blood`). No shader, save-format or guest-clock changes.
- **Fixed latent `uRollback` I-cache + FCR corruption in `ultrapar.blood`**: `CpuUndo` now saves and restores `c.code` (`[u32; 4096]`) for evicted I-cache lines and `s.fcr` (floating-point condition register), preventing stale `c.code` execution after a rolled-back multicore span.
- **Enabled multicore RSP for boosted CPU/RSP pace (`s.pace >= 4`)**: `ultraParSpan` and `ultraSpanCrew` now support boosted pace (`150%`/`200%`), raise `PAR_MAX_UNDO` to `1024`, and use a longer cooldown (`f.cool = 64`) on fallback so port-heavy RSP microcodes do not churn retries.
- **Expanded RSP fast-path (`spGo`, `spRunPure`, `spLoad`, `spSave`)**: Added inline handling for `LBV` (`kind == 0`), `LHV`/`SHV` (`kind == 8`), odd-aligned `LWC2`/`SWC2` (`kind <= 5`), and unaligned DMEM `LW`/`SW` (`kind == 35`/`40`), eliminating expensive `spStep` bounce-outs and register-file unpack/repack churn on custom audio/graphics microcodes.
- Added 3 generated tests in `ultrapartest.blood`: boosted `pace=8` multicore parity, I-cache eviction + `s.fcr` rollback parity, and `spGo` vs `spStep` bit-exact parity for `LBV`/`LHV`/`SHV`/odd vector/unaligned `LW`/`SW`.
- All 432 Windows release tests, `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.27 at 120 frames (0 need review), and Ion Run `--bench64 exact` vs `--bench64 crew` matched bit-for-bit (`513848636` / `531867776`). On the private 4x + 200% boosted N64 test save, frame time dropped from `57.7 ms` (17 FPS) to `13.7 ms` (73 FPS) with GPU packing, and `78.6 ms` (12 FPS) to `22.3 ms` (44 FPS) in 4x software.

### 0.21.7.29 Fast GPU mode & Blood native x64 RSP JIT block compiler

- Starts at c3b04da (0.21.7.28) on `perf/n64-rsp-backoff-0.21.7.29`. Written in 100% Blood (`ultrajit.blood`, `ultrajittest.blood`, `ultracrew.blood`, `ultra.blood`, `ultrapar.blood`, `painter.blood`, `setup.blood`, `session.blood`, `main.blood`, `bench64.blood`). No shader or save-format changes; serial `ultraFrame` (used by Accu64) is untouched.
- **Fast GPU mode (`F4 Graphics → Fast GPU`)**: Optional per-game setting (`Extra.fastGpu`, default `false`) when 2x–4x + GPU is active. `xSkipPart` in `ultracrew.blood` advances RDP state (TMEM, tiles, combiner, fog, blend, primitive depth) without running 1x CPU software pixel rasterization when `largePart` has queued the target for the GPU, while small render-to-texture targets (`width < 256`) still rasterize in 1x CPU into RDRAM.
- **100% Blood native Windows x64 RSP JIT (`ultrajit.blood`)**: Compiles RSP scalar ALU, shifts, big-endian aligned & unaligned DMEM loads/stores (`LW`/`SW`/`LH`/`LHU`/`SH`/`LB`/`LBU`/`SB`), and branches/jumps with delay slots + native backward self-loops directly into x86-64 machine code in W^X `VirtualAlloc` pages (`PAGE_READWRITE` → `PAGE_EXECUTE_READ`), invoked via `@indirect` (`Jit.call`) from `spRunJit` in `ultraFrameCrewJit`. Automatically invalidates on IMEM change and exits cleanly with exact `(pc, next, used, count)` for vector/COP0/`BREAK` instructions.
- **Exponential fallback backoff & zero-copy GPU pack**: `ultraSpanCrew` backs off `f.coolStep` (`16 → 1024`, reset on success) on port-heavy RSP microcodes; `paintAll` in `painter.blood` moves `packs[i].data` instead of cloning multi-MB GPU buffers every frame.
- All 434 Windows release tests (including `Fast GPU` state parity in `ultrapartest.blood` and full native x64 RSP JIT vs `spRun` bit-exact test in `ultrajittest.blood`), `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.28 at 120 frames (0 need review), and Ion Run `--bench64 exact` vs `--bench64 jit` matched bit-for-bit (`513848636` / `531867776`). Vector SIMD ops in the RSP JIT and VR4300 JIT remain future phases.

### 0.21.7.30 RSP JIT hotfix (JR/JALR delay-slot register clobber & vector-heavy slice handoff)

- Starts at bd5925a (0.21.7.29) on `fix/n64-jit-jr-and-conker-0.21.7.30`. Fixes three bugs in `ultrajit.blood` found right after 0.21.7.29:
  1. **`JR`/`JALR` target clobber**: `jitCompileBlock` saved the indirect jump target into `r10d` before emitting the delay slot, which `LH`/`LHU`/`SH`/`LW`/`SW` (unaligned) clobbered. Moved the saved target to `r11d` (untouched by `emitScalar`) and updated `emitExitDyn`. Added a regression test in `ultrajittest.blood`.
  2. **1-op `spGo` thrashing on vector-heavy RSP microcodes**: `spRunJit` previously called `spGo(..., 1)` (one instruction per call) whenever it hit a vector instruction, unpacking/repacking all 32 scalar regs + 8 SIMD accumulators + 4 flag masks on every single vector op and causing severe juddering. `spRunJit` now hands the full remaining slice (`0xffffffff`) to `spGo` when encountering vector/port ops.
  3. **Per-block IMEM scan**: `jitSyncImem` previously scanned all 1,024 IMEM words on every `jitGet` call (~17M comparisons/frame). It now only runs when `s.plan` was invalidated or `j.code[0] != s.sp[1024]`.
- All 435 Windows release tests, `blood check --all-errors`, and `blood lint` passed. All 16 demos matched 0.21.7.29 at 120 frames (0 need review), and Ion Run `--bench64 exact` vs `--bench64 jit` matched bit-for-bit (`513848636` / `531867776`).

## Local data and releases

The executable changes its working directory to its own folder. The repo executable and the player's installed copy therefore have different local data. Versioned test copies live under `%USERPROFILE%\Saved Games\Blood Arcade 0.5.3`. Each release has a portable archive named like `Blood-Arcade-0.21.7.22-Windows.zip`. Check paths and running instances before replacing files. Use isolated copies for automated gameplay. Never close an active game or overwrite user progress for testing.

Private material exists locally. Never print, commit or distribute client JSON, tokens, Drive IDs, ROMs, saves, history, settings or work directories. OAuth uses a desktop client, PKCE, a loopback callback and Windows Credential Manager. The app expects google-client.json under `%LOCALAPPDATA%\Blood Arcade`. Leave the existing sign-in intact.

Update version strings in package.blood, main.blood and README.md together. Package only reviewed production .blood files, README.md and the release executable. Inspect the ZIP contents. Keep Games, Saves, orbit.ini and local JSON intact when updating the installed copy.

## Suggested next milestone

Start with user N64 reports and make a failing generated test for each reproducible issue. Keep the diagnostics replay checks passing across all sixteen systems. Then go on with Saturn games the user tries, as the quick save shows where one stops. Sega Rally, Sonic 3D Blast and Panzer Dragoon Saga are confirmed. Dragon Force awaits the user's try of 0.19.6, above all a battle. Batman Returns (Mega-CD) still needs a word too. Then PC Engine CD games: which start, which stop, music, speech and saves. Then more Neo Geo games. Not yet reported on: 32X, Virtua Racing, PC Engine cartridges, light guns, SA-1 games and vibration. Not written for the Saturn: the film card, save cartridge, analog pad, gun, mouse and multitap. The rarer Super Nintendo chips (CX4, S-DD1, SPC7110, DSP-2 to DSP-4) come after that, if the user has such games.

Later ideas include optional Drive save sync. Drive sync would require new permissions and conflict handling. The existing read-only grant cannot write saves.

### 0.21.7.31 RSP task switches, native vectors and memory timing

Branch perf/n64-0.21.7.31 from 2e9a8ed. Windows x64, Blood 0.0.25. All new code is Blood. The .30 release stays available.

- Rogue Squadron could block waiting for DP completion. The first IMEM instruction was shared by two tasks. A speculative RSP worker rebuilt the plan before rollback, hiding invalidation from spRunJit. Sync the full image when a plan is invalidated before entering ultraSpanCrew. A two-program regression reuses the same first word. Restart cold after a stall.
- In ultrajit.blood, guard block and loop entry by remaining issue budget, account for the destination gap on taken branches and flush executable code after protection changes. In ultravectorjit.blood the Win64 leaf receives ACC as argument five. Six logical ops use SSE2 across all 16 selectors with source aliasing and ACC low writes. LLV/LDV/LQV and SLV/SDV/SQV use aligned element-zero transfers. Other alignments and unsupported operations return to spGo at the current PC. Keep the short-slice loop and lane comparisons.
- ultracpujit.blood is an experimental VR4300 integer prefix compiler. Only hot, resident KSEG0 cache lines qualify. Check cached words on every entry. Keep branches, memory, exceptions and interlocks with uRun. Use --bench64 cpujit 600 60 for Ion Run. A cartridge argument can be followed by 4 (100%) or 8 (200%) in all modes. nativeCpuOps counts executed guest instructions including warmup. Performance varied between runs. Keep this opt-in until repeated tests show a gain.
- ADD.S now handles either signed-zero input with the short latency. SI read bursts open the appropriate RDRAM row and reserve the existing write interval in serial and JIT slices. This is an approximation. On 62972f5, ADD.S alone gained 775 and lost 997. Including the SI change retained 997. Do not increase all idle load costs, which lost 778, 783 and 790 in an isolated experiment.
- Windows check, lint and all 442 release tests passed. All 16 demos matched .30 at 120 frames. The card check found zero differing dots. Ion Run matched video and audio across exact, jit and cpujit (600 frames after 60 warmup). Accu64 8a194410 passed 260/260. Expanded 62972f5 passed 1,157/1,544 with 387 failures, 279 default skips and zero missing. Only 775 changed from fail to pass.
- Two authorized PAL cold boots matched exact vs jit through 420 frames at both speeds and cpujit at normal speed. Conker had 235 short frames on the old JIT and zero on the new one in that window. The final build also matched through 1,200 frames at normal speed with zero short frames. A separate instrumented 1,200-frame run before SI timing showed ongoing graphics in both games, nonzero samples in Conker and silence in Rogue Squadron. Verify audio and sustained interactive play separately. Headless measurements omit the 4x GPU and Windows presentation.

### 0.21.7.32 smoother play at 4x

Starts at e31a49a. Written by GPT in an uncommitted worktree, then reviewed, checked and committed by Claude on claude/project-thread-38jl9w. All of it is Blood. No shader, guest timing or save format changes.

- **Native RSP plans survive a task switch** (ultrajit.blood). jitSyncImem puts the current plan (IMEM, entries, budgets) into j.saved, at most 64, and takes one back only if all 1,024 words match. Never key by the first word alone. The slab is 4 MB now. When it fills, every saved plan has to go too, as their addresses point into it. Only the pages of a new block change their protection.
- **Less work for the card** (ultracard.blood, painter.blood). The dispatch covers only the squares up to the last occupied row and column, with the old row pitch. Uploads rotate through 16 buffers. paintReuse leaves out the finished picture if neither its plane nor its numbers changed. Any upload, allocation or drawing to that plane, and any upload to the window's texture, has to clear p.display.
- **When the card is given up** (paintClock, paintElapsed). A timer that is not ready counts as nothing, not as 50 ms. The limit is an average above 20 ms for 120 readings in a row, 12 ms once before.
- **Cheaper imports and rewind points** (largeEqual in ultralarge.blood, ultrastate.blood). Runs of eight dots are compared by word. New rows are always imported, even if they are zero. A snapshot allocates its pages once and no longer copies a picture it replaces anyway.
- **Times of the window thread** (profile64.blood). F3 has a second line with exact graphics: Core, Submit and P99 over the last 120 single-step frames. F12 has the rest. `--window64 standard|fast|no-rewind FRAMES CARTRIDGE` runs the real player path at 4x and 200% in a hidden window and writes Regression/window64.json. It stops if the card is given up. Do not run tests beside it.
- GPT's runs on the RTX 4080 laptop with two private PAL cold boots, 1,200 frames, from its first saved .32 build to the last unprofiled one: mean 14.6 to 11.1 ms and 13.9 to 8.6 ms, frames over 20 ms 63 to 3 and 196 to 185. Picture and sound checksums were identical. The second case still stutters. Its late frames spend about 24 ms in Core, so look at the processors there, not at the card. Most RSP instructions still run in spGo (fallbackOps), not in native blocks.
- The instrumented profile build gave the card up at frame 638 of the first case, with a mean of 28 ms on the card. The full test suite was running at the same time. The final profiled build has **not** been timed on a real card. Check that first.
- Checks: GPT's Windows log has all 448 tests passing on this source. On Linux 436 passed and 12 need Windows libraries. Check and lint are clean. The release executable is GPT's profiled Windows build of this source. Under Wine it matched .31 in all 16 demos over 120 frames and in Ion Run over 600 (exact and jit), the card check found no dot that differs, and Ion Run was played at 4x with save, load and rewind, on a software card only. Accu64 8a194410 passed 260/260 and 62972f5 1,157/1,544, 387 failures and 279 default skips, every row the same as .31.

### 0.21.7.33 Conker's Bad Fur Day at 4x and 200%

James's F12 from Conker showed 35 FPS with 22.9 ms a frame in both processors, and 2.4 billion instructions of the signal processor that went through the interpreter against 47 million in native blocks. The game keeps that chip busy nearly all the time with its own vector code. Nothing here belongs to one game.

- **ultranative.blood** turns a whole program of the signal processor (1,024 words) into AVX2 machine code. Every instruction has its own way in, so a slice may begin and end anywhere. The time left is counted down in rdi by the steps of spPlan. Jumps go straight to their target. Waiting loops are skipped as in spGo. The code comes back to Blood with a reason: 0 the slice is over, 1 this instruction goes to spGo, 2 a port was read and its value is kept for the slice. Mostly ports written and moves of control registers come back. Without AVX2 the older blocks of ultrajit.blood still run. Only ultraFrameCrewJit uses it, which means exact graphics in the player. Serial ultraFrame stays the description that Accu64 measures.
- A program is only translated when it is seen for the second time, or after 200 slices. 64 programs are kept and compared by all their words.
- `"Blood Arcade.exe" --native-check [programs] [seed]` runs random programs in random slices both ways and writes Native.local.txt. Run it after any change to ultranative.blood, spGo or spPlan. It found two old faults: spRunPure wrote zero for VCR, and spTurns counted wrong for a loop whose branch stands right behind another jump.
- **fpQuick** (ultracost.blood) adds, multiplies and compares ordinary singles at once and returns what fpCost says. Everything else goes to ultraFp. A test compares 200,000 random cases.
- **UFetch.overlap** moved away from held. The compiler read both as one pair right after one of them was written, which held up every instruction of the main processor. That alone was a quarter of uRun. Look at the instruction with `perf annotate` before rewriting code: `blood build --symbols` on Linux with a small main that runs ultraFrame is enough.
- F12 now tells how often the machine code ran, and how many steps it handed back.
- The Windows profile can be recorded under Wine: put clang_rt.profile-x86_64.lib from the LLVM release of the same version into lib/clang/18/lib/windows, build with `--pgo generate=Z:/folder` and run `--bench64`. Profiles from Linux do not fit, as the code of the large functions differs there.
- Conker from a cold start, 1,200 frames at 200% on the build machine (`--bench64 jit 1200 60 CARTRIDGE 8`), .32 and .33, two runs each: mean 12.2 and 10.3 ms, 95th percentile 38.1 and 29.3, 99th 44.5 and 32.7. About 10 ms of a heavy frame there is drawing at the usual size, which Fast GPU leaves out. Picture and sound checksums are the same. The scene of James's report has not been measured on their PC.
- What is left in heavy frames is mostly uRun, about a million instructions a frame. The next step would be machine code for the main processor.
- Checks: 437 tests passed on Linux and 13 need Windows libraries. Check and lint are clean. Under Wine the release executable matched .32 in all 16 demos over 120 frames, in Ion Run over 600 (exact, jit and crew) and in Conker over 1,200. 360,000 slices of random programs agreed. The card check found no dot that differs (software card). Accu64 8a194410 passed 260/260 and 62972f5 1,157/1,544, every row the same as .32. Ion Run was played at 4x with save, load and rewind. James allowed Conker for this work and the copy was deleted. Sound was not heard.

### 0.21.7.34 flicker with Fast GPU, sessions that never started

- James reported a pronounced flicker in World Driver Championship at 4x with Fast GPU. The game allows its first picture 480 lines, so the copy of it reaches into the next picture, 240 lines further on. Copies (ULarge) only learn of each other through the memory, and Fast GPU leaves the memory alone. The screen then took the lower half of the wrong copy for every second picture, which was black.
- largeAlone in ultralarge.blood: the usual drawing is only left out if no other copy drawn within L_IDLE frames shares the place. A copy that has been idle for longer is given up. ULarge.last holds the lines of the latest drawing, as tall only grows. largeOpen takes the copy that begins closest before the picture (largeNearer), also without Fast GPU.
- largeClear: clearing rectangles now reach the memory with Fast GPU as well. Games clear the borders once, and a save holds nothing but the memory. Saves made with Fast GPU before this version can show old borders that flicker. Restart such a game. A picture that is drawn once and then only shown is still missing from the memory and from a save made at that time.
- Banjo-Tooie stalled because its .resume came from 0.21.7.10, before the game was supported, and was resumed again and again. Its words at 2fb1f4 and 2fe1c0 were still empty. ultraStuck: a resume that ran for 300 frames without anything drawn and shows a single colour is left out, and the game starts anew. Quick saves are always loaded.
- To tell a fault from an old save, compare frame and graphics in the .resume with a cold start first.
- Checks: World Driver Championship at 2x with and without Fast GPU, both drawn by the processor, showed the same picture in all 2,700 frames from a cold start and in 1,500 more up to a race, apart from at most 18 dots for a few frames right after a reload. Before the fix every second picture of the intro was black. Banjo-Tooie was the same in 900 frames and reached its title in the Windows build from the stalled .resume. 438 tests passed on Linux (13 need Windows libraries), and the snapshot tests again after the last change. Check and lint are clean. The 16 demos have the same pictures and sound as .33, the card check found no dot that differs (software card), and Accu64 8a194410 passed 260/260. The large version was not run again, as nothing it uses has changed. Nothing ran on a real card. James allowed both games for this work and the copies were deleted.

### 0.21.8 sound of the Nintendo 64

- James asked for this after confirming 0.21.7.34: Conker's Bad Fur Day "felt perfect" and the sound of Rogue Squadron "is also there and sounds great". The start was a count of short gaps in Super Mario 64 and Yoshi's Story.
- **ultrasound.blood** is the sound output. Before, a buffer was read at once as a game handed it over, brought to 65,536 samples a second by straight lines, and sent ahead of time with a guessed reserve. Every join could tick, and a game that fills its buffer while it plays (World Driver Championship goes round in one of 16 KB) was heard with old contents. Now aiHear reads each pair when its turn comes. aiRenew takes over what older snapshots hold.
- The player gets 48,000 pairs a second, exactly 800 a picture and 960 in Europe, through 48 weights (uEars) that cut above 0.92 of half the game's rate. Times are in sixteenths of a tick. Nothing waits in between, so the reserve and the changed buffer lengths (aiLead, U_LEAD) are gone. If a game starts its picture anew and makes more sound than a picture takes, playing is 1/256 faster until that is used up (late).
- Rules of the chip, from the manual, n64brew.dev, libdragon's notes and Accu64's documents: a buffer that ends on a border of 8 KB makes the next one begin 8 KB further on (carry), and games know that. An empty buffer reports at once. The switch at 4500008 holds everything, and bit 25 of the status shows it. loadUltra leaves that switch on, because Ion Run never touches it. That is our choice. Every register of the chip but the status reads as its length. Programs look there to see if the chip is idle.
- No document says what the chip puts out without a buffer. Ours lets the last value fade.
- shortFrames in F12 now counts pictures in which the game itself had nothing ready. Super Mario 64 does that while it changes scenes, mostly when it is silent anyway.
- **ultraaudio.blood is gone.** It was a shortcut for a few sound commands, and none of the twelve games below ever took it. Sound is always made by the game's own program.
- stream.blood (every system) follows a curve through four samples where it stretches a block for the sound card. Straight lines dulled high notes.
- bench64.blood and regression.blood now set s.store.large as the player does, or Yoshi's Story stops on purpose. That was the blank fourth input with 424 short frames in N64-ROADMAP.md.
- Twelve games that James allowed for this version ran from a cold start with scripted buttons (1,200 frames in the usual mode, 800 or 700 with exact graphics): no faults. Sudden jumps in 20 seconds of sound, .34 and now: Banjo-Kazooie 142 and 0, Ocarina of Time 121 and 0, Paper Mario 139 and 0, Star Fox 64 80 and 8, Majora's Mask 59 and 0, Perfect Dark 47 and 2, Super Mario 64 44 and 0, Yoshi's Story 41 and 0, GoldenEye 007 39 and 1, Banjo-Tooie 26 and 0, Jet Force Gemini 16 and 0. World Driver Championship in 80 seconds: 111 and 2. Some of those left are in the game's own samples. None of the games ended a buffer on 8 KB in that time, so that rule has only a generated test. Nobody has heard the result, it was only measured. The copies were deleted. Ask again for any other use of a game.
- World Driver Championship waits at a warning without a Controller Pak, silently. Switch the pak on (F7).
- Time a frame in the Windows build under Wine (jit, 200%, 400 frames, two runs each), .34 and now: Banjo-Tooie about 8.2 and 7.7 to 9.4 ms, Jet Force Gemini 5.4 and 5.6. Perfect Dark reads 11.4 and 7.6, but its sound now comes at other moments, so the scenes need not be the same. The profile is n64-0.21.8, recorded under Wine from the twelve games in three modes and the demos.
- Checks: 443 of 456 tests passed on Linux, and the 13 others need Windows libraries. Check and lint are clean. Under Wine 15 of the 16 demos have the same pictures and sound as .34, and Ion Run has the same pictures with new sound. Exact, crew and jit agree in Ion Run over 600 frames, and exact and jit in six of the games over 500. 36,000 slices of random programs agreed. Accu64 8a194410 passed 260/260 with the same rows apart from one that records the status (128). 62972f5 passed 1,157 and failed 387 as before: 1158 and 1242 pass now, 39 and 778 are off by a hair (caches and processor, not sound). Ion Run was played with a save and rewind, and 20 seconds of its output through the sound card path had no gap.
- Do not run `blood lint` in the folder in which `blood test` is running. It cancels the tests. Use a copy.

### 0.21.8.1 FIFA 64 at 4x and 200%

James's F12 from FIFA 64 (Europe) showed 25 FPS with Fast GPU on, before and after the sound release. Nothing here belongs to one game. package.blood holds the version as 0.21.8+1.

- **Pictures in pieces.** The game never uses depth and leaves the address of the depth among its textures. xParts cut the list at every texture load near it, about 50 times a picture, which gave the card 80,000 squares instead of 4,800. It gave up and the processor drew at 4x. A stretch is now only cut there if something in it may have written depth.
- **Fast GPU did nothing** for games that draw in every frame. While the jobs of the last picture were under way, s.card was an empty LCard whose switch was off. It now keeps the switch.
- **The card was given up for good.** After one game too heavy for it, every later game was drawn by the processor until the player was closed. paintGame (painter.blood) gives the next game the card again. F12 names the time that was too long.
- **ultraspin.blood** leaves out waiting loops of the main processor. More than half of its time in this game was a loop that reads a frame counter through a function. spinFind walks once through the loop on the side. It may only calculate and read lines that are in the cache, and has to come back with the same registers. spinSkip then works out where a slice ends, down to the cycle. Only ultraFrameCrewJit uses it. Looks in vain are spaced out (tired, rest), or Ion Run loses a fifth.
- **Started fresh at more than 100%, FIFA 64 stayed black.** One of its threads waits at a queue that another has not made yet, and at the console's pace that never happens. uPaced (setup.blood) keeps the usual pace for the first 100 pictures of every game. The two benchmarks follow the same rule.
- **xSum** could be 0, and a pixel with sum 0 and extra bits 0 was read as never written. Its coverage changed each time a stretch ended, which gave a wrong dot at an edge now and then. Found because whole pictures and pictures in pieces did not agree.
- FIFA 64 from a cold start into a match, 2,400 frames with scripted buttons at 200%, Windows builds under Wine on four cores, .21.8 (with only xSum changed, so that the sums can agree) and now: about 36 to 20 ms a frame in the match at 1x, 42 to 22 at 2x and 42 to 22 with Fast GPU. The processor drew the larger picture in both. All checksums of pictures, larger pictures and sound are the same in all three modes. Continued from James's save at 4x with a stand-in that only packs for the card: 50.6 and 19.7 ms.
- What is left in a match is mostly work of both processors. The signal processor hands back many port reads and branches there.
- Checks: 448 tests passed on Linux and 13 need Windows libraries (the last small changes were covered by running their own tests again, not the whole suite). Check and lint are clean. The 16 demos are the same as .21.8 over 120 frames and Ion Run over 900. 10,800 slices of random programs agreed. The card check found no dot that differs (software card). Accu64 8a194410 passed 260/260 and 62972f5 1,157 with 387 failures, as before. FIFA 64 was started fresh at 4x, 200% and Fast GPU in the window, with save, load and rewind. Nothing ran on a real card and sound was not heard. The profile is n64-0.21.8.1, the one of .21.8 with runs of FIFA 64 and Ion Run added. James allowed FIFA 64 for this work and the copies were deleted.

### 0.21.9 native x64 VR4300 CPU JIT (KSEG0 + TLB KUSEG) & inline RSP ports

Starts at `b6c09d5` (`0.21.8.1`) on branch `perf/n64-vr4300-jit`. All new code is 100% Blood (`ultracpujit.blood`, `ultranative.blood`, `ultracache.blood`, `ultracpu.blood`, `ultra.blood`, `ultrajit.blood`, `diagnostics.blood`). No shader, save-format, or serial `ultraFrame` changes. Plain release build (no PGO).

- **Native x64 VR4300 CPU JIT (`ultracpujit.blood`)**: Replaces the 8-instruction integer prefix prototype with a full multi-line `KSEG0` and TLB-mapped cached `KUSEG` basic-block compiler (up to 48 ops per block) with a 64 MB RWX code slab (`PAGE_EXECUTE_READWRITE`, avoiding per-block `VirtualProtect` TLB shootdowns) and a collision-free flat 8 MB physical RDRAM pointer table (`[r15 + rdx*2]`). Covers 32/64-bit integer ALU, signed overflow traps (`ADD`/`SUB`/`ADDI`), shifts, `SLT`/`SLTU`/`SLTI`/`SLTIU`, `HI`/`LO`, `MULT`/`MULTU`, fast D-cache-hit loads/stores (`LB`/`LBU`/`LH`/`LHU`/`LW`/`LWU`/`LD`, `SB`/`SH`/`SW`/`SD`), branches/branch-likely/jumps with delay slots, tight backward self-loops, idle self-branch detection, and SSE2 COP1 FPU (`LWC1`/`SWC1`/`LDC1`/`SDC1`, `MFC1`/`MTC1`, `MOV.S`/`ABS.S`/`NEG.S`, `ADD.S`/`SUB.S`/`MUL.S`, `C.*.S`, `BC1*`, `CVT.S.W`, `TRUNC.W.S`, `CVT.W.S`, `CVT.D.S`, `MOV.D`, `CVT.S.D`) in both `FR=0` and `FR=1` modes.
- **TLB-mapped cached `KUSEG` support**: Shared x64 software-TLB lookup stubs (`tlbReadAddr`/`tlbWriteAddr`) consult `UFetch.readTag`/`readBase` and `writeTag`/`writeBase` directly inside x64, with virtual-indexed I-cache/D-cache checks against physical tags and virtual-PC entry guards in case a physical page is remapped—unlocking full native VR4300 execution for Rare's TLB-mapped games (Conker, GoldenEye, Perfect Dark, Banjo-Tooie).
- **Exact timing & smart `osInvalICache` validation**: Compile-time `c.held` pipeline interlock folding, worst-case block budget guards (`rbx + maxCycles <= rbp`) so native blocks never overshoot `uRun`, and O(1) 8-word RDRAM line-hash checks (`j.lineHash`, 262,144 entries) + FNV-1a block revalidation (`cpuRevalidate`) so unchanged `osInvalICache` ranges invalidate 0 blocks while genuine overlays/SMC revalidate cleanly. Enabled by default in `ultraFrameCrewJit` (`bench64.blood` still compares `--bench64 jit` vs `cpujit` vs `exact`). F12 reports `Main processor: machine code | Ops | Blocks | Clears | Revals | Evicted | SlabFull`.
- **Full native AVX2 RSP `MFC0` port reads (`ultranative.blood`)**: `spRunNative` pre-populates all side-effect-free SP/DP ports (`0..6`, `8..15` -> `N_VALID = 0xff7f`) before entering AVX2 and computes `DPC_CLOCK` (`rd=12`) inline inside AVX2 (`(all - rdi)/3 + base`), eliminating per-slice `MFC0` AVX2 round-trips.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **466/466** Windows release tests passed (including 6 VR4300 JIT bit-exact parity tests covering KSEG0, TLB KUSEG, FPU, conversions, and I-cache invalidation), `--native-check` passed 36,000/36,000 slices across 200 random programs (0 differences), `--regress demos 120 120` passed 16/16 systems (0 need review), and Ion Run 600-frame `--bench64` matched bit-for-bit across `exact`, `jit`, and `cpujit` (`video: 513848636, audio: 457868416`). User-tested on RTX 4080 Laptop at 4x + 200% (no PGO): Rogue Squadron ~49.6 FPS (14.3 ms mean core, 0 SlabFull, 0 audio drops) and Conker's Bad Fur Day ~49.5 FPS (13.8 ms mean core, 350.8M native VR4300 ops, 36,789 Rare overlay evictions handled cleanly). Accu64 and `--card-check` were not re-run (serial `ultraFrame` and GPU shaders are unchanged).

### 0.21.10 N64 4x GPU submit, RSP odd-load/delay-slot & VR4300 JIT expansion

Starts at `b249f43` (`0.21.9`) on branch `perf/n64-0.21.10-speed`. All changes are 100% Blood (`painter.blood`, `ultranative.blood`, `ultracpujit.blood`). No shader, save-format, or serial `ultraFrame` changes. Plain release build (no PGO).

- **4x GPU submit & barrier optimization (`painter.blood`)**: Pre-allocates and reuses growing upload SSBOs (`Painter.caps`, 16 slots) via `glBufferSubData` (`Paint.sub`) instead of reallocating with `glBufferData` on every dispatch; tightens `glMemoryBarrier` to `0x2000` (`GL_SHADER_STORAGE_BARRIER_BIT`) between compute stages while preserving `0x2280` for display copy; skips per-frame `Gl.error()` OpenGL driver sync stalls after `turns >= 4`.
- **RSP native odd-aligned loads & delay-slot handling (`ultranative.blood`)**: Inlines odd-aligned DMEM `LH`/`LHU`/`SH` via byte pairs at `(a ^ 3)` and `(((a + 1) & 4095) ^ 3)` without bouncing to `spGo`; in `spRunNative`, handles branch-delay-slot slice starts (`!line`) directly for `NOP`, `MFC0` (reading pre-populated ports or inline `DPC_CLOCK`), and `MTC0` (`SP_MEM_ADDR`/`SP_DRAM_ADDR`).
- **VR4300 x64 CPU JIT expansion (`ultracpujit.blood`)**: Adds native x64 emission for `DIV` (guarded against non-sign-extended 32-bit divisor, 0, and `INT32_MIN/-1`), `DIVU` (guarded against 0), `ABS.D`, `NEG.D`, `C.*.D`, and `CVT.D.W` with exact cycle costs and `uPayExec` overlap, plus a bit-exact unit test against `uRun`.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **467/467** Windows release tests passed, `--native-check` passed 36,000/36,000 slices (0 differences), `--card-check` (RTX 4080 Laptop GPU) passed all scenes with **0 differing dots**, `--regress demos 120 120` passed 16/16 systems (0 need review), and Ion Run 600-frame `--bench64 exact` vs `cpujit` matched bit-for-bit (`video: 513848636, audio: 457868416`). User-tested on RTX 4080 Laptop at 4x + 200% (no PGO): Conker's Bad Fur Day hit locked **50.0 FPS (100%)** with GPU submit cut ~19× (`3.1 ms -> 161 µs`), mean frame `17.1 ms`, mean core `13.5 ms`, and 4x GPU `7.27 ms`; Rogue Squadron hit **49.8 FPS (100%)** with GPU submit cut 44% (`2.0 ms -> 1.13 ms`), 4x GPU down 19% (`6.5 ms -> 5.27 ms`), and 1.1M fewer RSP handbacks, both with clean 48 kHz audio. Accu64 was not re-run (serial `ultraFrame` is unchanged).

### 0.21.11 N64 AVX2 RSP hardware-floor optimizations & 256 MB VR4300 JIT slab

Starts at `e2a8a2c` (`0.21.10`) on branch `perf/n64-0.21.11-deep`. All changes are 100% Blood (`ultranative.blood`, `ultrafast.blood`, `ultrapar.blood`, `ultracpujit.blood`, `diagnostics.blood`). Plain release build (no PGO).

- **Native AVX2 RSP delay-slot entry (`ultranative.blood`)**: Adds a 4 KB delay-slot entry table (`8192..12288`) and prologue check (`next != (pc + 4) & 4092`) in `nativeBuild` so slices starting on a branch delay slot execute the delay slot natively inside AVX2 and chain directly into the branch target in the same `Jit.call`.
- **Inline AVX2 `SP_SEMAPHORE`, odd `MFC2`, and odd `LSV`/`SSV` (`ultranative.blood`, `ultrafast.blood`, `ultrapar.blood`)**: Adds `spKind` 46 (`MFC0 #7`) and 47 (`MTC0 #7`) in both `spGo` and `nativeOne` (using slot 23 `N_PORTS+56`), extends `MFC2` (`kind == 31`) to odd byte elements across `ultranative.blood`/`ultrafast.blood`/`ultrapar.blood`, and reuses `G_LOAD`/`G_STORE` 16-byte windows for odd-aligned `LSV` and odd-element/odd-aligned `SSV`.
- **Direct `spStep` on `pk == 0` slow ops & F12 breakdown (`ultranative.blood`, `diagnostics.blood`)**: Bypasses `spGo`'s 32-register + 8-lane SIMD pack/unpack loop for `pk == 0` hardware triggers (`MTC0` DMA/RDP kicks, `BREAK`), and reports the top-4 handed-back RSP opcodes in F12.
- **256 MB demand-paged VR4300 JIT slab (`ultracpujit.blood`)**: Raises `CPU_SLAB` from 64 MB to 256 MB (`PAGE_EXECUTE_READWRITE`), eliminating Conker's 6 mid-game `SlabFull` cache wipes (`Blocks: 235,427 -> 96,128`, `Clears: 0`, `SlabFull: 0`) with 0 extra physical RAM for games that don't touch those pages.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **467/467** Windows release tests passed, `--native-check` passed 36,000/36,000 slices (0 differences), `--regress demos 120 120` passed 16/16 systems (0 need review), and Ion Run 600-frame `--bench64 exact` vs `cpujit` matched bit-for-bit (`video: 513848636, audio: 457868416`). User-tested on RTX 4080 Laptop at 4x + 200% (no PGO): Rogue Squadron hit **50.3 FPS (101%)** with `196 µs` GPU submit, `1.40 ms` VSync swap headroom, `5.53 ms` 4x GPU, `0` audio drops, and **99.92%** of remaining RSP handbacks pure hardware DMA/RDP/status (`MTC0#3`/`#9`/`#2`/`#4`); Conker's Bad Fur Day hit **50.3 FPS (101%)** with `165 µs` GPU submit, `3.29 ms` VSync swap headroom, `SlabFull: 0`, and **99.81%** pure hardware DMA/RDP (`MTC0#3`/`#9`/`#2`/`#8`). Accu64 and `--card-check` were not re-run (GPU shaders unchanged).

### 0.21.12 N64 hardware-kick fast paths, VR4300 double/DIV/SQRT JIT & zero-alloc GPU packing

Starts at `6d69b80` (`0.21.11`) on branch `perf/n64-0.21.12-kicks`. All changes are 100% Blood (`ultratime.blood`, `ultranative.blood`, `ultrasp.blood`, `ultracrew.blood`, `ultracpujit.blood`, `ultracard.blood`). No shader, save-format, or serial `ultraFrame` changes. Plain release build (no PGO).

- **Hardware-kick fast paths (`ultratime.blood`, `ultranative.blood`, `ultrasp.blood`, `ultracrew.blood`)**: Replaces per-list `Vec.slice` heap allocations in `dpPast`/`dpElapsed` with `.clear()` and in-place shifts + `pop()`; dispatches `MTC0` `#2` (`SP_RD_LEN`), `#3` (`SP_WR_LEN`), `#8` (`DP_START`), and `#9` (`DP_END`) directly to `spAsk`/`dpStart`/`dpEnd` in `spRunNative` (bypassing `spStep`/`uwrite`/`ureg`); adds a contiguous slice-copy fast path in `spTransfer` for non-wrapping, in-bounds SP DMAs; hoists the `s.io[35] & 1` XBUS check outside `dpList`.
- **VR4300 x64 SSE2 FPU expansion (`ultracpujit.blood`)**: Adds native x64 SSE2 emission for `DIV.S`, `SQRT.S`, `ADD.D`, `SUB.D`, `MUL.D`, `DIV.D`, `SQRT.D`, `TRUNC.W.D`, and `CVT.W.D` with exact `fpCost` cycle counts, `uPayExec` overlap, `FR=0`/`FR=1` support, and hardware `MXCSR` sticky `PE` (bit 5) exact inexact detection, plus a new bit-exact parity unit test against `uRun`.
- **Zero-allocation 4x GPU command packing (`ultracard.blood`)**: Eliminates `Vec.filled(96, 0)` + `g.tiles.clone()` in `cState`, `Vec.filled(64, 0)` in `cBlock`, and `count.clone()` in `cardPack` tile binning, reusing scratch vectors (`shapes`, `tiles`, `owners`, `count`) across jobs in each batch.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **468/468** Windows release tests passed (8/8 VR4300 JIT parity tests), `--native-check` passed 36,000/36,000 slices (0 differences), `--card-check` (RTX 4080 Laptop GPU) passed all 40 scenes with **0 differing dots**, `--regress demos 120 120` passed 16/16 systems (0 need review), and Ion Run 600-frame `--bench64 exact` vs `cpujit` matched bit-for-bit (`video: 513848636, audio: 457868416`). User-tested on Conker's Bad Fur Day (4x + 200%, no PGO, 433.7M–447.7M native VR4300 ops, `SlabFull: 0`, `Clears: 0`, `0` FP errors). Known pre-existing issue noted for future follow-up: FIFA 64 drops occasional individual menu glyphs at 2x/3x/4x (also present in `0.21.9`; `1x` is clean). Accu64 was not re-run (serial `ultraFrame` is unchanged).


### 0.21.13 Sega Saturn compatibility, visual/audio fidelity & native x64 SH-2 JIT

Starts at `f0904d2` (`0.21.12`) on branch `feat/saturn-compat-1`. All changes are 100% Blood (`sh2jit.blood`, `sat.blood`, `sh2.blood`, `scudsp.blood`, `satcd.blood`, `satbios.blood`, `satsave.blood`, `satstate.blood`, `vdp1.blood`, `vdp2.blood`, `scsp.blood`, `ultrajit.blood`, `session.blood`, `setup.blood`, `discmenu.blood`, `diagnostics.blood`, `main.blood`, `sattest.blood`). N64 untouched. Plain release build (no PGO).

- **Phase 1 — Saturn compatibility & F12 diagnostics**: Fixes SCU DSP `T0` DMA-busy flag/stall, `LPS` single-step timing, and Program RAM DMA (`which >= 4`) `PC=0` reset (`scudsp.blood`); fixes SCU DMA non-VDP destination stride (`D0AD`) and adds Work RAM-L mirroring `0x200000..0x3fffff` (`sat.blood`); adds per-game **F7 → Cartridge** selector (`Auto` with 1 MB product-ID auto-detection, `4 MB RAM 0x5c`, `1 MB RAM 0x5a` with dual mirrored 512 KB banks, `512 KB Backup RAM 0x21` with full `BUP_*` device 1 persistence to `.cart.sav`, `None`) (`sat.blood`, `satsave.blood`, `satbios.blood`, `satstate.blood`, `discmenu.blood`, `setup.blood`); adds per-game **F7 → Controller** **3D Control Pad** (`0x16` analog stick + triggers) and SMPC `SYSRES`/`SETTIME`/`CDON`/`CDOFF` (`sat.blood`, `session.blood`); fixes CD-Block `0x71` `ReadDirectory` paging (>254 files) and `0x64` `PutSectorData` (`satcd.blood`); adds line-scoped SH-2 associative cache purge (`0x40000000`) and 2-way `CCR` bit 3 scratchpad split (`sh2.blood`); adds Saturn F12 hardware & JIT diagnostics (`diagnostics.blood`).
- **Phase 2 — VDP1, VDP2 & SCSP fidelity**: Guards VDP1 Gouraud shading, half-luminance, and half-transparency to RGB pixels (`bit 15 == 1`) only, adds High-Speed Shrink (`HSS`, `mode & 0x1000`), fixes 512×512 rotated 8-bit `erase1`, and adds optional **F4 Graphics → Mesh blend** (`Hardware` checkerboard vs `Smooth` 50/50 RGB blend) (`vdp1.blood`, `main.blood`, `setup.blood`); fixes VDP2 double-density interlaced (480i) sprite windows and adds 3-layer Extended Colour Calculation (`EXCCEN`, `Work2.third`) (`vdp2.blood`); fixes SCSP DSP `EFREG` overwrite (`=` vs `+=`) and 2-step `MEMS` read pipeline latency (`scsp.blood`).
- **Phase 3 — Zero-alloc hot loops & native Windows x64 SH-2 JIT (`sh2jit.blood`)**: Eliminates per-command VDP1 `Vec` allocations (`Quad`), per-pixel `mix2` and per-line VDP2 `Vec` allocations (`Work2`), and adds Work RAM-L bus fast paths and idle SCSP DSP early-out. Adds a 100% Blood native Windows x64 SH-2 basic-block JIT (`sh2jit.blood`, wired into `satFrameJit` via `advanceCrew`) with a 64 MB RWX slab, collision-free 4 MB flat dispatch table, direct x64-to-x64 block chaining, 256-bit 4 KB code-page bitmap + O(1) `dirtyPages` invalidation for self-modifying code/overlays, shared x64 slow-path stubs for Work RAM-L / uncached `0x26000000` / 4 KB `0xc0000000` cache-RAM, native `ROT*`/`NEGC`/`CMP/STR`/`STC`/`DIV0U`/`DIV0S`/`DIV1`, and automatic Slave `shLoop` preservation.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, all Saturn Phase 1/2/SH-2 JIT bit-exact parity tests passed (`sattest.blood`), and 16/16 demos at 120 frames passed. User-tested on real hardware (plain release build, no PGO): Sonic 3D Blast dropped from **53% → ~28–31% CPU** (59.9 FPS, 438.1M native SH-2 ops, 0 clears, -25% fallbacks in Pass 2); Sega Rally ran locked **50.1 FPS (100%)** at 352×256 with 534 VDP1 cmds/frame at **34% CPU** (~6.8 ms/frame, ~2× faster than the ~13 ms baseline in 0.19.4). Known pre-existing issue logged for later: pressing Start to skip Sonic 3D Blast's intro FMV stalls at `0x060633dc` (also present in `0.21.12`; letting the intro finish plays cleanly).

## 0.21.14 Saturn HD, GPU VDP1 and SH-2 boost (feat/saturn-hd-boost)

The CPU reference uses disjoint mutable strips in sathd.blood. A diagonal stroke can reach the adjacent strip and 3× strides require proper wrapping. Both paths use shapeHd. With Graphics card on, satcard.blood submits decoded commands, VDP1 RAM and the current target for 2× to 4×. satshader.blood uses atomic opaque winners and ordered blend lists. The staging copy overlaps SH-2 emulation and VDP2. Always finish before target reuse, swap and frame return. CPU fallback needs the original VRAM and clip state. Interlaced VDP1, byte mode and rotated buffers stay on CPU. Save format unchanged.

F12 reports host times for the last complete 60-frame sample, cumulative GPU and CPU list counts and last GPU device time. Overlap means GPU time must not be added to the frame total. The --sat-card-check command writes Regression/SatCard.local.txt. Check both skipped and differing counts. HD 5 passed 473 tests, 18 GPU comparisons and 16 demos against HD 4. In a private 4× / 200% Sega Rally PAL replay all 315 lists including warm-up matched the CPU pixel for pixel. Separate speed runs after 30 warm-up frames missed 7 and 5 deadlines in 600 frames vs 265 on CPU. Device clocks varied considerably. The HD 5 windowed sample reached 49.7 FPS at 100% PAL speed, with zero late core frames in one 60-frame sample. Longer gameplay may vary.

## 0.22.0 Universal controller support (feat/universal-controllers-0.22.0)

Adds universal controller support in 100% Blood (`controller.blood`, `padhub.blood`, `padfeedback.blood`, `padprofiles.blood`, `controllercheck.blood`, `controllertest.blood`, plus `hid` linked in `package.blood`). Covers Xbox / XInput, PlayStation DualShock 4 (USB/BT), DualSense (USB/BT), Nintendo Switch Pro (USB/BT), and generic USB / Bluetooth HID gamepads via Windows Raw Input (`RegisterRawInputDevices` / `GetRawInputData` / `HidP_*`), normalized into the existing XInput button/stick representation with `PAD_TOUCH` (touchpad click) added in `controls.blood`.

- **4-seat hub & N64 4-player support**: `PadHub` tracks up to 4 seats (`App.seats`) with stable per-device IDs across hot-plug and reconnect without storing device paths or handles. `ultra.blood`, `session.blood`, and `diagnostics.blood` extend N64 PIF polling and F8 input traces to ports 3 and 4 (`extra3`, `extra4`).
- **Per-device profiles, glyphs & feedback**: `padprofiles.blood` persists per-device button overrides (`Gamepad.<id>|...`) and options (`PadOptions.<id>|mode|wall`) in `orbit.ini`. `remap.blood` and `main.blood` adapt button labels to the connected model (PlayStation symbols, Switch B/A/Y/X, Xbox), add P1–P4 seat switching (`P`), optional DualShock 4 / DualSense **Gyro aim** / **Touch stick**, DualSense **Trigger Firm / Free** resistance, and **Test buzz** rumble via overlapped `WriteFile` (`padfeedback.blood`).
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **480/480** Windows release tests passed (including 7 new controller parsing, feedback/CRC, profile persistence, N64 4-port, and gyro/touch tests in `controllertest.blood`), release binary `Downloads/Blood Arcade.exe` built cleanly, and `--regress demos 120 120` passed 16/16 systems (`Same`, `0 need review`). Live physical DualShock 4 / DualSense / Switch Pro hardware was not attached during this release build; `--controller-check` is available for live hardware inspection.

## 0.22.1 N64 VR4300 JIT overlay invalidation & zero-stall 4x GPU present (fix/n64-jit-overlay-inval)

Fixes two Nintendo 64 issues diagnosed from live F12 reports and snapshots (Banjo-Kazooie and GoldenEye 007):

- **VR4300 JIT I-cache refill invalidation (`ultracache.blood`, `ultracpu.blood`, `ultra.blood`, `ultracpujit.blood`)**: Records every 32-byte physical line refilled in `uFillCode` into `UFetch.invalLines` (widened from 64 to 256 entries to avoid spurious full revalidations on Rare TLB games) and flushes `cpuSyncCode` before `uGive` in `uRunCrewJit`. Fixes Banjo-Kazooie faulting (`OS_EVENT_FAULT` / `0x80247064` hang) when decompressing a new overlay over compiled JIT blocks whose I-cache lines had already been evicted before `osInvalICache` (`Index-Invalidate-I`), and also covers `osInvalICache` called before `osPiStartDma`. Added a bit-exact regression test in `ultracpujit.blood`.
- **Zero-stall 4x GPU presentation (`cardtext.blood`, `painter.blood`, `ultracard.blood`, `main.blood`, `diagnostics.blood`)**:
  - `choosePainter` clears `u.card.off` once `u.raw.loaded` becomes `true`, fixing GoldenEye staying permanently stuck on CPU 4x software rendering (`Larger picture: processor`) after a pre-TMEM boot draw.
  - `CARD_SHOW` writes directly into the OpenGL `GL_RGBA8` display texture via OpenGL 4.3 `imageStore` (`glBindImageTexture`), removing the synchronous `glTexSubImage2D` PBO copy (`paintKeep`) that stalled the window thread for ~8–9 ms/frame on NVIDIA, while keeping `O[]` / `paintFetch` bit-exact.
  - Expanded `Painter.uploads` SSBO ring from 16 to 128 slots, changed `g.painter.screen` to `GL_DYNAMIC_COPY`, added per-stage `paintAll` timing detail to F12 (`Larger picture:` line), and restricted `main.blood` `paintFetch` readbacks to menu/save/pause shortcuts instead of every gameplay button press.
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **481/481** Windows release tests passed, `--card-check` (RTX 4080 Laptop GPU) passed all 40 scenes with **0 differing dots**, and `--regress demos 120 120` passed 16/16 systems (`Same`, `0 need review`). User-confirmed on real hardware: Banjo-Kazooie gets past the main screen cleanly and GoldenEye 007 runs smoothly at full speed.

## 0.22.2 Saturn HD quad crack fix & HD VDP2 speedups (fix/saturn-hd-cracks-vdp2)

Fixes distant road quad cracks at 2×–4× and optimizes HD VDP2 compositing in `sathd.blood` (with `satcardtest.blood` updated for the expanded 4× polygon footprint):

- **HD VDP1 quad seam closure (`sathd.blood`)**: In `shapeHd`, opaque distorted sprites and polygons (`kind 2..4`, `(mode & 0x8103) == 0`) now expand their max-X and max-Y vertices by `+(scale - 1)` to match their 1× pixel footprint (matching `kind 0/1`), closing `(scale - 1)`-pixel cracks between 1×-adjacent quads (e.g. Sega Rally's distant road and flat dust strips) identically on both CPU and GPU paths.
- **HD VDP2 speedups (`sathd.blood`)**: Adds a `mode == 0` (`RPMD = 0`) fast path in `turned2Hd` that skips unused `gb`/`tb` rotation layer setup and caches the last `(x, y)` texel across HD sub-pixels when `!ta.on && ta.over == 0`, plus a `finish2Hd` fast path when color calculation and color offset are both off (`(r[0x74] & 0x7f) == 0 && (r[0x88] & 0x7f) == 0`).
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **481/481** Windows release tests passed, `--sat-card-check` passed all 18 scenes (**0 skipped, 0 differing pixels**), and `--regress demos 120 120` passed 16/16 systems (`Same`, `0 need review`). User-tested on Sega Rally (PAL 4× 1408×1024 + 200% SH-2 clock, 538 VDP1 cmds/frame): locked **50.0 FPS (100%, 0 over budget)** with CPU dropping **266% → 140%**, Saturn core **13.01 ms → 10.02 ms**, and HD VDP2 **4.58 ms → 2.87 ms**.

## 0.22.3 Mega Drive / 32X / Mega-CD upscaling, clock boost & 32X detection (feat/mega-hd-boost)

Adds 2×–4× edge-aware pixel-art upscaling, 150%–300% CPU clock boost, and improved 32X cartridge detection in 100% Blood (`megahd.blood`, `mega.blood`, `cd.blood`, `mars.blood`, `megastate.blood`, `session.blood`, `setup.blood`, `discmenu.blood`, `main.blood`, `diagnostics.blood`):

- **F4 → Resolution (`Original / 2x / 3x / 4x`)**: Multithreaded Scale2x / Scale3x / Scale4x pixel-art upscaler (`megahd.blood`) writing to `MegaParts.wide` while keeping 1× native pixels in `g.fixed.pixels` so snapshots, previews, and rewind never grow.
- **F7 → Console speed (`100% / 150% / 200% / 300%`)**: Boosts Mega Drive 68000 (`mega.blood`, preserving VDP DMA stalls and clamping controller port `last`), Mega-CD Sub-68000 (`cd.blood`, clamping `watchAt`), and 32X dual SH-2s (`mars.blood`, clamping `freeAt`/`guardAt`/`due`/`ready` to prevent timer underflow) while keeping VDP, Z80/FM/PSG, PWM, and CD audio locked to real time. Both settings persist per game in `extra.local.json` and appear in F12.
- **32X detection (`mars.blood`, `session.blood`)**: `isMars` now handles SMD-interleaved ROMs and `"SEGA 32X"` / `"32X"` headers at `0x100..0x10f`, and `systemOf` checks `.32x` extensions (fixing Star Wars Arcade being misdetected as plain Mega Drive).
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **485/485** Windows release tests passed (including 4 new tests in `megahd.blood`), and `--regress demos 120 120` passed 16/16 systems (`Same`, `0 need review`). User-confirmed on Star Wars Arcade (32X) with upscaling and boosted Console speed.

## 0.22.4 PlayStation / SNES / GBA / Neo Geo HD upscaling, clock boost & GBA nested-IRQ fix (feat/psx-snes-gba-neo-hd-boost)

Extends 2×–4× edge-aware pixel-art upscaling and 100%–300% CPU clock boost across four more systems, plus fixes a GBA `VBlankIntrWait` nested-IRQ deadlock (100% Blood):

- **PlayStation CPU clock boost (`psx.blood`, `psstate.blood`, `discmenu.blood`)**: Adds per-game `F7 → Console speed` (`Original / 150% / 200% / 300%`) alongside the existing `F4 → Sharper 3D` (2×/4×/8×) GPU renderer, scaling R3000A instruction ticks while clamping timer/GPU timestamps and keeping DMA/SPU timing intact.
- **SNES, GBA, and Neo Geo 2×–4× HD upscaling + CPU clock boost (`snes.blood`, `snestate.blood`, `gba.blood`, `gbastate.blood`, `neo.blood`, `neostate.blood`, `megahd.blood`, `session.blood`, `setup.blood`, `main.blood`, `diagnostics.blood`)**: Reuses the multithreaded Scale2x/3x/4x upscaler (`snFrameHd`, `gbaFrameHd`, `neoFrameHd`) with `F4 → Resolution` while keeping 1× native `shotPicture` snapshots/previews, and adds `F7 → Console speed` (enabling F7 Setup for GBA) across 65816 (with SA-1/Super FX guards), ARM7TDMI (budget-scaled per slice with exact timer/audio pitch), and Neo Geo 68000 (with watchdog guard and exact Z80/YM2610 audio).
- **GBA nested-IRQ `VBlankIntrWait` fix (`gba.blood`, `gbabios.blood`, `gbatest.blood`)**: Records `Gba.waitPc` on `SWI 4`/`SWI 5` (`IntrWait`/`VBlankIntrWait`) so `gaReturn` only re-enters `gaWait` when returning to the `IntrWait` PC, preventing nested HBlank/VCount IRQ returns from halting an outer VBlank handler mid-execution (fixes Ace Combat Advance freezing on start-screen transition).
- **Checks**: `blood check --all-errors` clean, `blood lint` 0 findings, **501/501** Windows release tests passed (including `--guard=underflow` clock-boost/HD sweeps in `regressiontest.blood` and nested-IRQ regression test in `gbatest.blood`), and `--regress demos 120 120` passed 16/16 systems (`Same`, `0 need review`). User-confirmed on Ace Combat Advance (GBA).
## 0.23.0 Universal performance and accuracy (feat/performance-0.23.0)

Based on main 116fb00 (0.22.4). All new code is Blood. No changes to core emulation, BIOS, shaders, save formats or controller bindings. The existing Windows and OpenGL bindings supply counters and timer queries.

- `main.blood`, `performance.blood`, `displayclock.blood`, `stream.blood`, `diagnostics.blood` and `glass.blood` cover the live player. F3 adds a rolling summary, F8 → 8 switches to the graph and F12 exports the recent frames and the history ending at the worst incident in memory. The current window is bounded by 10 seconds and 720 samples. Keep time between completed frames separate from host work, and keep clock, resolution and backend changes out of the previous window. Pausing, speeding up, rewinding, losing focus or writing an F12 report breaks the spacing series.
- Durations use the Windows performance counter in microseconds. The target comes from the session rate and period. P95/P99 use nearest rank. The 1% low is one second divided by the mean of the slowest ceiling(N/100) samples. Live uses frame spacing. Offline uses measured work. Spacing over 125% of target and host work over budget are distinct. A dry queue is a possible audio underrun, not a measurement of audible silence. CPU % is a periodic process sample with one logical processor equal to 100%.
- A separate ring of eight GL queries times display work. Read completed queries without blocking and attach them by timestamp, including to a frozen incident. Unavailable or pending samples stay NA. GPU time overlaps the host. Do not add it to the host total. The N64 and Saturn reports keep their own renderer timings. The N64 path splits out submission and rewind. Other cores include checkpoint work in the advance call. `--timing-check` runs a hidden 90-frame Game Boy presentation check and writes Regression/timing-check.txt. No real audio output or pacing in that check.
- `regression.blood` retains the existing worker isolation and replay checks. `comparison.blood` adds versioned, backward-readable results, independent video/audio/final PC, replay and warning comparisons, and mean, P95, P99, worst, 1% low and budget counts. Legacy rows lack isolated work timing. Compare timings only when both runs completed, frame counts, identity, resolution, clock, warmup, backend and budget agree. For a release comparison keep the old Regression folder and use the same command. Run the serial demo suite without other heavy work before attributing a slowdown to a change.
- `matrix.blood` runs F8 → 9 or `--matrix demos 120`. Append a zero-based system index to select one demo, or use `--matrix "<local file>" 120` with permission. One child process per game, fresh session per setting, fixed guest clock, no saved session, private job and per-mode progress files. Seven native-only systems plus nine with four scales and four clocks give 151 rows. PlayStation uses 1/2/4/8x, others 1/2/3/4x. Warm up Saturn and N64 for 120 frames and others for 15. The exact N64 GPU path includes readback. PlayStation enhanced runs include a GL finish and check the native image. Never call a matching hash proof of hardware accuracy. When adding a system, update trialModes, mode application, playerMode and performancetest.blood together.
- `Regression/latest-matrix.txt` shows progress. The run directory holds report.txt and results.json. Test, play and matrix rows stay separate in Regression/Compatibility, keyed by the local game ID. Gameplay records summarize the latest window and peak on F12, rating changes and exit. Reopen F8 to refresh the last standard test. Ratings stay independent. Keep all of Regression private. F12 omits game keys and content.

### What we learned in 0.23.0

A first GL swap took over a second in a cold run. Keep that cost visible in the CSV but never let it hide a later gameplay incident. A pair of short runs also flagged Game Boy and Game Boy Color under competing load. Use idle-machine repetitions for speed decisions. The new suite exposed a separate problem in Lantern Run. Reproduce with `--matrix demos 120 10`. The stock clock displayed a picture at every scale. All twelve boosted settings stayed uniform through 120 measured frames with zero audio peak. Existing save/size guards alone could not detect that. Investigate the SNES startup and sound handshake before changing timing. Do not weaken the blank-screen check.

### Verification

Windows verification used only generated inputs and built-in demos. Blood check passed, lint reported zero findings and all 508 release tests passed with no refusals. The final two standard 120-frame runs flagged zero cases. All 16 matched the 0.22.4 video, audio, final PC and screenshot bytes. N64 GPU comparison covered 40 scenes and Saturn 18 with zero differing pixels. The hidden display check returned 82 GPU samples across 90 frames. Two full 151-row sweeps at 120 measured frames matched all 139 running configurations above target and reproduced the same 12 blank SNES cases. The second flagged two mean work increases at 1x/100% (Game Boy 319 to 409 us, Mega-CD 729 to 927 us). Both remained below 1 ms. A 20% flag warrants another measurement before drawing a conclusion. No commercial games or hardware accuracy suites were run.

The release ZIP contains 232 Blood sources, README.md and Blood Arcade.exe. The local Downloads and versioned test executables match the verified binary. The Windows SDK XInput DllMain linker warning persists.

## 0.23.1 SNES clock boost and sound startup (fix/snes-clock-0.23.1)

The starting workspace contained local 0.23.0 changes based on 116fb00. Keep these with the 0.23.1 files. A pre-change copy is outside the Git tree. No emulation changes outside Super Nintendo.

### What we learned

Lantern Run hung polling $2140 at CPU $8226/$8229. At 150%, 200% and 300% the sound program was already at $0202/$0204 with X = 99, inbox = 99, outbox = 98. The upload was intact. The loader had exposed its final reply before the 18 SPC cycles already charged for the transfer had elapsed. The accelerated CPU replaced token 98 with the first command, 99, before the sound program sampled the starting token. Both CPUs then waited for the other.

In snes.blood, runSound passes s.pace > 4 to runSpc. In spc.blood the boosted final launch uses boot phase 4. Once byte transfer ends, q.at holds the accepted token and q.to holds the entry address. launchSpc publishes the token and enters the program on the next SPC execution boundary. The pending launch survives a snapshot and a clock change. No extra SPC cycles, new save fields, clock caps, ROM checks or demo changes. Data block acknowledgements and the 0.15.3 split-write delay stay unchanged. Deferring the original clock's acknowledgement too changed its PCM and PC, so the stock path still launches immediately.

Use Details → Restart for an already stalled session. A snapshot taken after a missed command cannot replay that handoff.

### Regression checks

snestest.blood covers the stock and boosted mailbox boundaries, snapshot round-trip with changed input and clock, and fresh boots with changing video and nonzero PCM at all four clocks. Serial advance renders the native image. Use advanceCrew through the matrix for HD so the test observes a freshly rendered enlarged buffer.

Windows Blood 0.0.25 passed check, lint with zero findings and 510/510 release tests. Run `--matrix demos 120 10` twice. Against 0.23.0, twelve formerly blank rows read Recovered, and the four original-clock rows matched video, sound and PC. The repeat matched all 16 rows with zero flags. All 16 standard demos matched 0.23.0, with zero flags on the isolated rerun. Only generated inputs and built-in demos were tested.

All 151 settings ran above target in the full 120-frame sweep. The 139 previously running cases matched their prior output. The 22 review flags were 12 SNES recoveries and 10 slower non-SNES rows, all at least 250% of target. The longer `--matrix demos 600 10` completed all 16 SNES settings with zero flags. The hidden GL check returned 82 display queries in a 90-frame repeat. The release ZIP contains 232 Blood files, README.md and the executable.
