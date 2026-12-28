# Blood Arcade 0.3.0 for Windows x64

Extract to a writable folder and launch Blood Arcade.exe. All Blood Arcade application and emulator logic is Blood. Only the Blood runtime and Windows services are needed. No game files, firmware or progress from the development machine are included in the portable ZIP.

## Play

Drop a .gb, .gbc or .zip onto the library or click Add games, copy the file to Games and click Refresh. Look for imported cartridges after the three demo entries. Use Next or the right arrow. Enter starts the selected game. ZIP files must contain exactly one .gb or .gbc entry, stored or DEFLATE compressed, without encryption. ZIP contents are checked against CRC32 and read in memory. File imports skip identical filenames. Use simple ASCII filenames.

Drag a window edge or corner to resize, or double-click the title bar to maximize. F11 expands the game to fit the window at its original aspect ratio. Click the picture or press F11 to return. Jade Valley is a built-in Game Boy Color demo.

Use arrow keys, X and Z for A and B, Enter for Start, Shift for Select, Space to pause Blood Arcade and Esc to suspend in memory. D-pad and A/B on an XInput controller are supported. Use M to cycle volume. Fast forward mutes sound. Losing window focus pauses the emulator. The built-in test cartridges have no soundtrack.

## Saves

F5 writes one quick state per ROM. F9 restores that snapshot, including cartridge RAM. Save your current progress before replacing an older state. Quick saves are specific to this version. Only use trusted local files. Returning to the library keeps one session in memory. End session discards the running session.

For cartridges with a battery, use the game's own save command. Blood Arcade writes changed RAM automatically about every 1.5 seconds and when leaving gameplay or closing the window. MBC3 timer data is stored separately. Back up the entire Saves folder while Blood Arcade is closed. File names are based on cartridge contents so compressed and raw versions share progress. Keep the Games and Saves directories together with the executable.

## Compatibility

Game Boy and Game Boy Color modes are selected by cartridge header, including dual-mode games. Color rendering uses the cartridge's native palettes. Supports ROM-only, MBC1, MBC2, MBC3 and MBC5 including banked RAM and the MBC3 clock. No Super Game Boy borders, link cable, rumble, unusual multicarts or special chips. CPU timing, LCD effects, audio envelopes and mixing are approximate. Four-channel audio is generated at 32768 Hz. No claim of cycle accuracy. Windows XInput import libraries may produce a linker warning for DllMain.

## Build and verify

Blood 0.0.25 with Clang and Windows SDK. From this directory run blood check, blood test --release, blood lint and blood build --release -o "Blood Arcade.exe". The tests use generated data and do not require commercial ROMs.

- main.blood and session.blood handle the shell and machine adapter.
- gameboy.blood, color.blood and video.blood implement the interpreter and display.
- cartridge.blood and save.blood handle banking, RTC, battery files and states.
- audio.blood generates samples and stream.blood submits them to Windows.
- zip.blood decodes archives. demo.blood and verification.blood provide cartridge fixtures and tests.
