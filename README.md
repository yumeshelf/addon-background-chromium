# Background Runner (Chromium / NW.js)

Keeps RPG Maker MV, RPG Maker MZ, and HTML/NW.js games running at normal speed when the game window is unfocused or minimized.

## Supported Engines

- RPG Maker MV
- RPG Maker MZ
- HTML / WebGL / NW.js

## How It Works

Chromium and NW.js throttle timers and pause rendering when a game window loses focus. When this add-on is enabled, YumeShelf launches the game with three standard Chromium flags:

- `--disable-background-timer-throttling`
- `--disable-renderer-backgrounding`
- `--disable-backgrounding-occluded-windows`

No files are copied into the game folder and no native binaries are injected. Works on Windows, Linux, and macOS.
