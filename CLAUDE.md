# Blood Arcade — development handoff

## Start here

Blood Arcade is a native Windows x64 retro game library and player. The current release is **0.5.5**. Read README.md for the user-facing controls, setup and compatibility notes. Start with `git status -sb`, `git log -1 --oneline` and `package.blood`.

The 0.5.1 baseline was pushed to main as fe252eb. The 0.5.2 changes follow it on main as cff7f77, then the 0.5.3 controls, 0.5.4 controller menu and 0.5.5 library work. Check the actual working tree before editing, preserve local changes and stage only reviewed source and documentation. Build outputs, games, credentials and local testing data stay outside Git.

## User priorities

- Write all application and emulator logic from scratch in **100% Blood**. No imported emulator cores, wrapper front ends, external renderers or runtime scripts. The project already calls Windows APIs from Blood. PowerShell is used for development and packaging.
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

The 0.5.2 release passed 39 workspace tests, check and lint on Windows. The 0.5.5 work has 65 tests. 64 passed on Linux along with check and lint. The OAuth PKCE test needs Windows libraries to link, so run the suite once on Windows. The Windows SDK XInput import library emitted a DllMain linker warning on successful builds. Check the exit status. Blood discovers source recursively, so keep temporary .blood files outside the repo or use a separate test copy. An ignored subdirectory can still affect compilation.

The optional Mooneye runner in timing.blood returns without running ROMs when its suite directory is absent. Follow README.md for the expected directory. Verify a fresh work/timing/results.txt before reporting external results. Earlier testing passed 60 DMG and 53 CGB cases, applicable Blargg instruction, memory and interrupt timing checks, and a pixel comparison against the CGB Acid2 reference. This is selected coverage, not proof of full cycle accuracy.

## Source map

| Files | Responsibility |
| --- | --- |
| package.blood, main.blood | Build manifest, Win32/GDI shell, input, library, player, slot screen, settings, fullscreen and frame pacing |
| session.blood | Current handheld adapter, frame batching, checkpoint capture, restoration and validation calls |
| display.blood | Display preferences, aspect and integer layout, measured presentation FPS and emulation speed |
| controls.blood | Input model: button lists, bindings, reserved shortcuts, profile storage, stick and trigger folding, menu repeat, turbo |
| remap.blood | Controls screen, on-screen letters, polling of mapped keys, migration of the old swap line |
| menu.blood | Controller focus for the paused player: item rectangles and movement |
| catalog.blood | Names, hidden games, collections, sort order, storage, card cropping |
| library.blood | Library filtering and sorting, naming and collection dialogs, cached last frames |
| graphics.blood | Shared presentation surface, LCD grid, palette mapping, colour correction, temporal blending and tests |
| timeline.blood, slots.blood, save.blood | Generic rewind ring, numbered slot model, ROM identity, quick saves and snapshot validation |
| gameboy.blood, clock.blood | CPU, memory bus, interrupts, divider, timer and sprite DMA |
| video.blood, color.blood | LCD scanlines, sprites, windows, CGB banks, palettes, speed switch and VRAM DMA |
| cartridge.blood, zip.blood | ROM banking, battery RAM, RTC and archive unpacking |
| audio.blood, stream.blood | Four-channel audio and Windows output, high-resolution clock |
| drive.blood, covers.blood | OAuth, read-only browsing and folder links, library artwork |
| demo.blood, verification.blood, timing.blood | Homegrown fixtures and tests. Other files also contain tests. |

The shared features work with Game Boy and Game Boy Color today. Session still owns a concrete Machine. main.blood no longer reads it directly. A different CPU needs a second core inside Session and answers from the adapter functions in session.blood. The library sections, Drive shortcuts and demo games still name the two handhelds.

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

## Local data and releases

The executable changes its working directory to its own folder. The repo executable and the player's installed copy therefore have different local data. The last user-facing copy is under `%USERPROFILE%\Documents\Codex\2026-12-28\do-y\outputs\Blood Arcade`. The sibling portable archive is Blood-Arcade-Windows.zip. Check paths and running instances before replacing files. Use isolated copies for automated gameplay. Never close an active game or overwrite user progress for testing.

Private material exists locally. Never print, commit or distribute client JSON, tokens, Drive IDs, ROMs, saves, history, settings or work directories. OAuth uses a desktop client, PKCE, a loopback callback and Windows Credential Manager. The app expects google-client.json under `%LOCALAPPDATA%\Blood Arcade`. Leave the existing sign-in intact.

Update version strings in package.blood, main.blood and README.md together. Package only reviewed production .blood files, README.md and the release executable. Inspect the ZIP contents. Keep Games, Saves, orbit.ini and local JSON intact when updating the installed copy.

## Suggested next milestone

The next milestone is **0.6**, a from-scratch NES core, pending user direction.

Later ideas include optional Drive save sync. Drive sync would require new permissions and conflict handling. The existing read-only grant cannot write saves.
