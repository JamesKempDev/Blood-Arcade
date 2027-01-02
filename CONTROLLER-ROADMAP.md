# Controller experience and Japanese game translation

**Design proposal based on 0.23.1.** The milestones below are planning suggestions. See [Controls](README.md#controls) for what ships today. This document adds no bindings, services, downloaded models or changes to the emulator.

## The experience to build first

A Japanese RPG advances a line before you can read it. Hold the player shortcut and slide left on the DualSense touchpad. A strip of recent pictures appears. Feel a small tick at each dialogue change. Select the unfamiliar line and choose **Translate**. Read the English subtitle beside the original, then press **Back to now**. The game continues at the frame where you opened the strip. Only **Resume here** changes the course of play.

This gives the controller, rewind and translation features a shared purpose. A short history of dialogue images can work even when full rewind is disabled. In that case only reading is available. Offer the same workflow through a stick, D-pad, mouse or keyboard.

## What exists today

- F6 offers per-device settings, gyro aim and touch stick on supported PlayStation controllers, plus Free/Firm triggers on DualSense. See [controller.blood](controller.blood), [padprofiles.blood](padprofiles.blood), [padfeedback.blood](padfeedback.blood) and [remap.blood](remap.blood). The current parser reads one touch contact. A second contact, tracking IDs and gesture recognition need implementation and device tests.
- [session.blood](session.blood) records checkpoints. [timeline.blood](timeline.blood) removes entries when stepping back. Never use that destructive operation to browse previews. The F8 diagnostic recording is a separate, opt-in facility.
- The [performance tools](README.md#performance-and-accuracy-in-0230) can measure overhead. Their ten-second timing history contains no screenshots or game dialogue.

## Proposed controller milestones

| Milestone | Player experience | Implementation and checks |
| --- | --- | --- |
| 0.24.0 | Discover each controller's features, test them in F6, set strength or disable each effect. | Extend the Blood HID path. Probe USB and Bluetooth separately. Show unavailable capabilities clearly. Restore neutral output on pause, loss of focus, disconnect, profile switch and exit. |
| 0.24.1 | Hold R3 to open a wheel. Aim the right stick and release to select. Return to centre or press Cancel to dismiss. | Offer save, load preview, screenshot, rewind, fast-forward, graphics, controls and library. Offer Translate when available. Keep existing R3 behaviour by default. Use a configurable modifier where the game owns R3. Never pass a consumed shortcut through to the game. |
| 0.24.2 | Browse a rewind filmstrip by touch, or squeeze L2/R2 to control time. | Preview without consuming history. Confirm a branch explicitly, with optional release-to-resume. Show actual checkpoint precision. Add exact frame stepping only where checkpoint plus recorded input replay has been verified. |
| 0.24.3 | Feel impacts, hear selected effects and see ambient lighting. | Start with native rumble, then optional signal analysis. Keep speaker, rumble, fine haptics and trigger effects independently switchable. |
| 0.24.4 | Use gyro fine aim, tilt steering, virtual light guns, trackballs and spinners. | Provide dead zone, sensitivity, recentering and calibration. Test drift and off-screen reload. Match the emulated peripheral protocol where supported. |
| 0.24.5 | Edit and share optional game-specific feedback profiles. | Match exact game revision and region. Use bounded, read-only event definitions. Share only mappings, never game content, snapshots or executable scripts. Fall back to generic feedback for unknown revisions. |

### Touch and time controls

These are candidate presets. A hold or modifier separates timeline mode from gestures, touch stick and game inputs. Show conflicts before enabling a preset. Allow system defaults and per-game overrides.

| Input | Proposed action |
| --- | --- |
| Hold and drag horizontally | Pause and browse older or newer retained frames. Move slowly for fine steps. Use two fingers for coarse travel where supported. |
| Swipe up / down | Quick save / preview a load. Confirm overwrites and loads before changing state. |
| Swipe left / right | Previous / next slot with screenshot. |
| Double tap / two-finger tap | Fullscreen / screenshot. |
| Pinch / circle | Change display zoom / open the wheel. |
| Click left / right half | Arcade coin / P1 Start in the arcade preset. |
| Modifier + L2 / R2 | Rewind / fast-forward. Try thresholds near 10%, 25%, 50%, 75% and full pull for stepping, half speed, normal, 4× and maximum available travel. Use a small release margin at each threshold to prevent chatter. |

Use resistance notches where supported and a visual scale everywhere. Distinguish forward preview within history from live fast-forward at the newest frame. Never advance the live machine while the user is just reading. Do not silently change guest clock settings. Keep the original shortcuts available.

Store a bounded thumbnail ring keyed by session, branch, frame and checkpoint. Preview from thumbnails and reconstruct on a private session only when necessary. Keep the original state until commit succeeds. Cancel on focus loss or disconnect. On commit discard only the abandoned future and clear pending audio and stale overlays. Respect rewind limits on large systems.

### Feedback and alternative controls

| Idea | First implementation | What requires extra evidence |
| --- | --- | --- |
| Racing | Progressive throttle and brake resistance based on trigger position. | Wheel lock pulses, road surface texture and shift kicks require verified game signals. |
| Shooters | A firing threshold with a break point and a short pulse. | Weapon-specific recoil, actual shots, reloads and empty-magazine resistance require game events. |
| Sports and platformers | Shot-charge notch or walk/run threshold, with digital fallback. | An ideal release point or turbo changes gameplay. Make assists explicit and optional. |
| Blood Haptics | Detect transients and low-frequency energy in generated audio. Try subtle landing taps, directional impacts and sustained rumbles. | Music can trigger false hits. Test quiet scenes and noisy menus. Use native rumble first. Health, collisions, pickups and heartbeat need reliable signals. |
| Light bar | Player colour, system theme or smoothed colours near the picture edges. | Add health and damage cues only with profiles. Limit brightness and update rate, avoid rapid flashing and provide a non-colour cue. |
| Controller speaker | Original menu clicks and save confirmations, off by default. | Test separate audio endpoint availability and latency. Route game effects only when an isolated source exists. Keep main audio intact. |
| Gyro and touch | Stick plus gyro aim for GoldenEye, steering for Sega Rally, touch drag or momentum for arcade trackballs and rotary paddles. | Check axis orientation, calibration, mouse and light-gun mappings. A future touchscreen needs absolute coordinates and screen layout support. |

Keep controller effects local. Limit strength, duration and update frequency. Never block emulation on HID writes. Make motor output, effects and the speaker optional per seat. Ordinary XInput controllers should retain the commands even if they lack touch, motion or resistance.

## Automatic translation for Japanese games

**Start with Japanese → English, on demand.** Choose Translate from the wheel or a remappable shortcut. Pause optionally, select a box once and show a readable subtitle below the image. Preserve the original text and cursor, especially in menus. Let the user correct a name or a misread character. Then enable **Auto** for that region and game. Spoken dialogue without text would require a separate speech recognition project.

1. **Capture a clean frame.** Use native game pixels before CRT, scaling, diagnostics and subtitles. Investigate the existing shotPicture path and GPU readback requirements. Crop early, avoid synchronous full-frame reads and keep the region in normalized game coordinates.
2. **Wait for the text to settle.** Sample a selected region a few times per second, compare changes and debounce typewriter text. Ignore animated cursors and blinking prompts. Keep the latest stable crop in a bounded worker queue. Drop obsolete work on load, rewind, disc change or game switch.
3. **Recognize text.** Start with horizontal dialogue boxes, then menus, vertical columns read right-to-left, outlined fonts, furigana and very small kana. Try integer enlargement and contrast variants. Flag uncertain characters and offer manual recropping. Keep menu rows aligned with the original choices.
4. **Translate once.** Cache recognized text separately from translated text. Include game revision, target language, speaker/context when available, glossary and model version. Keep names consistent with a per-game glossary. Avoid reprocessing every rendered frame. Never auto-select a dialogue choice.
5. **Display and revisit.** Wrap translated text in a resizable panel with original/translated toggle and a recent-lines view. Tag results by branch, frame and region. Keep an old result in the history instead of putting it over a new scene. Invalidate a subtitle as soon as its source disappears.
6. **Investigate direct text extraction later.** Where a core exposes tile maps, glyph writes or encoded strings, try a read-only per-game character map to bypass OCR. Many titles draw custom glyphs or store compressed text. Never assume a universal Japanese encoding. Keep the image path for unsupported games.

### Blood, models and cost

Keep the UI, capture, scheduling, cache, profiles and emulator integration in Blood. The first prototype can test overlays and history with original synthetic Japanese screens and prepared translations. That alone does not translate unseen text.

- **Offline goal.** Evaluate a redistributable Japanese OCR model and Japanese-to-English translation model, their licences, download sizes, RAM, speed and accuracy. A strict Blood-only implementation needs compatible inference written in Blood plus separately approved model data. No hosted token bill for local execution. Local compute and model engineering still have a cost.
- **Optional service.** Only after an explicit user choice, a separately configured local process or remote service could supply recognition or translation. A non-Blood runtime would be a project decision. Cloud requests may incur charges. Prefer local OCR and send text only if enabled. Never send a screen image without separate consent. Show a request limit and a hard stop. Do not promise free cloud translation.
- **Privacy.** Off by default. Keep screenshot history in bounded memory. Make disk caching opt-in and clearable per game. Exclude text, crops, credentials and translations from F12, public reports, commits and release archives.

### Proof before release

- Exercise cancel, confirmation, quick taps, accidental gestures, reconnect, two controllers and games that use R3. Verify that closing the wheel or reading a past line leaves live state, saves and input history intact.
- Compare the same replay with enhancements off and on. Require identical guest video, audio and CPU position before overlays for an unchanged input trace. Test frame time, 1% lows, queue drains, memory and GPU readbacks on both software and GPU paths.
- Use original, human-reviewed Japanese fixtures. Measure recognition errors, translation quality for choices and negation, time to first subtitle, duplicate requests and stale results. Test partial lines, scrolling, scene changes, rewind, offline failure and missing models. No network traffic in offline mode.
- First playable milestone: a user can translate a menu, inspect a missed line, cancel back to the present and keep playing without rewriting the ROM or save.

## Prior art and what to explore

These are precedents for individual pieces. No claim of exclusive invention.

- [PPSSPP rewind](https://www.ppsspp.org/docs/reference/rewind/) uses periodic snapshots. [Steam Input radial menus](https://partner.steamgames.com/doc/features/steam_controller/radial_menus) demonstrate directional action selection.
- [Gran Turismo 7 on PS5](https://www.playstation.com/en-us/editorial/how-gran-turismo-7-harnesses-the-power-of-ps5/) demonstrates vehicle feedback through the triggers and controller.
- [RetroArch AI Service](https://docs.libretro.com/guides/retroarch-accessibility-guide/) connects game screenshots to translation and speech services. [Interpreter](https://github.com/bquenin/interpreter) describes offline Japanese game OCR and English subtitles. These are references only, not dependencies.

The experiment worth trying is a single timeline for play and reading, with tactile speed thresholds and dialogue markers. A player can recover a missed sentence without undoing a successful move.