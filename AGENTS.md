# Blood Arcade: instructions for GPT and Codex

This file is a short handoff. **CLAUDE.md is the full one**: it has the source map and notes on every release. Despite its name it applies to any assistant. Read its first four sections, then the section of the system you are about to change. README.md describes the app for its user.

## Where things stand (0.15.5, 29 December 2026)

- Blood Arcade is a retro game library and player for Windows x64. It covers eleven systems: Game Boy, Game Boy Color, NES, Master System, Game Gear, Mega Drive, 32X, Mega-CD, PC Engine, PlayStation and Super Nintendo.
- Everything up to 0.15.5 belongs on `main`. Nothing is half finished.
- Confirmed by the user in real games: Final Fight CD (Mega-CD), Metal Gear Solid and Tekken 3 (PlayStation), Super Mario Kart (Super Nintendo). NES and Master System games were reported as working too.
- Not confirmed: Star Fox and Super Mario World crashed at launch in 0.15.1. 0.15.2 fixed a real fault that fits both, but the user has not said how they run now. Ask.
- Not yet reported on: 32X, Virtua Racing, PC Engine, light guns, SA-1 games such as Super Mario RPG, controller vibration.

## What the user wants

- **Everything in 100% Blood, written from scratch.** No imported emulator cores, no source copied from other emulators, no external renderers or runtime scripts. Public hardware documents are fine.
- Our own start-up programs (BIOS) contain nothing from Sega, Sony or Nintendo: no code, text or pictures. Loading an original BIOS stays an option.
- Region free from the start. Zipped discs stay zipped.
- No shader programs without asking first, as they are not Blood.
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

- There are 178 tests. On Linux 177 pass, and the OAuth PKCE test cannot link there. Run that one on Windows.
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

1. Ask for an **F5 quick save** at the fault. It is `Saves\<key>.orbit`. `.resume` is written on leaving the game. Both are JSON with all processor and memory state. On the PlayStation and Super Nintendo the first line is a checksum, so skip it.
2. Look at where the processors stand and what they wait for. That was enough for Metal Gear Solid, Tekken 3 and the black screen in Super Mario Kart.
3. If it lasts only a moment, ask for a screen recording and take stills with ffmpeg.
4. If that is not enough, ask to borrow the game and run it without the window. In a copy of the source, add a temporary test that loads it, sets the buttons and steps through it. For the Super Nintendo: `loadSnes(mut s,rom)`, then `s.pad=...` and `snFrame(mut s)` for each frame, with the picture in `s.fixed.pixels`. Write pictures and logs to files, as test output is cut short. File access needs `provide {std.sys.Host} {f()?}` around a function with `needs {std.sys.Fs} fails {std.sys.IoError}`.
5. Log what the game asks a chip and what it gets back. The last Super Mario Kart fault was one wrong status byte.
6. Add a test with made-up data that fails before the fix and passes after it. Never put anything from a game into it.

A save made in an older version can keep the damage of an old fault. Tell the user to use Restart, not Resume or F9, after such a fix.

## Making a release

1. Change the version in package.blood, main.blood (two places) and the title of README.md. Update CLAUDE.md (current release, history, number of tests, a section on what was learned) and this file.
2. Run check, lint and all tests, then build, start the program and play a demo.
3. Pack a ZIP with every .blood file, README.md and `Blood Arcade.exe`, and look at its contents.
4. The user's test copies are in `%USERPROFILE%\Saved Games\Blood Arcade 0.5.3`, one program per version, such as `Blood Arcade 0.15.5.exe`. Put a new one beside them and leave `Saves`, `orbit.ini` and the JSON files as they are.

## Ideas for what comes next

None of these has been asked for yet, so let the user choose.

- Try more real games on each system and fix what turns up. This helps most.
- The rarer Super Nintendo chips: CX4 (Mega Man X2 and X3), S-DD1 (Star Ocean), SPC7110 and DSP-2 to DSP-4. The library names the chip and refuses such games for now.
- Saves kept in step through Google Drive. This needs a wider permission than today's read-only one, and a rule for conflicts.
