# RIFT STRIKE '95

[![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows/)
[![License](https://img.shields.io/badge/license-Not%20open%20source-red?style=for-the-badge)](./README.md)
[![Made with OpenCode](https://img.shields.io/badge/Made%20with-OpenCode-7B61FF?style=for-the-badge)](https://opencode.ai/)
[![Version](https://img.shields.io/badge/version-1.0.0-brightgreen?style=for-the-badge)](./README.md)
[![Build](https://img.shields.io/badge/build-self--contained%20EXE-00aa00?style=for-the-badge)](./README.md)
[![Audio](https://img.shields.io/badge/audio-PC%20speaker%20style-aa5500?style=for-the-badge)](./README.md)

A fast, chunky **DOS-shareware-style arcade shooter** built with OpenCode. Defend the rift across escalating waves, dodge and dash through hostile swarms, grab upgrades between waves, and take down **THE WARDEN** every fifth wave.

> Shareware edition. Distribute freely — just don't ask for the source.

---

## Table of contents

- [Features](#features)
- [Install & play](#install--play)
- [Controls](#controls)
- [Cheat codes](#cheat-codes)
- [System requirements](#system-requirements)
- [Project files](#project-files)
- [Rebuild the EXE](#rebuild-the-exe)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

---

## Features

### Gameplay
- **Endless waves** of four enemy types: chasers, weaving darts, long-range turrets, and armored tanks
- **Boss every 5th wave** — THE WARDEN uses radial bullet rings, aimed bursts, summons, and charges
- **Choose-an-upgrade system** after each wave: rapid fire, heavy rounds, piercing shots, spread shot, armor, repair bot, and more
- **Dash with invulnerability frames**, plus a short cooldown ring on the status bar
- **Boost meter** that fills from kills; trigger **TURBO MODE** for faster fire, more damage, and a score multiplier
- **Combo multiplier** up to x10, doubled again during TURBO MODE
- **Pickups**: hull repairs and boost cells that magnet toward you
- **Persistent personal best** saved in browser local storage
- **Pause, restart, and quit-to-DOS** options

### Looks & sound
- Low-resolution rendering buffer scaled up 3× — every pixel is a chunky block
- Authentic **EGA 16-color palette**, dithered starfield floor, and parallax wire grid
- DOS-style boot menu, beveled gray dialog windows, blue title bars, and a segmented status bar
- CRT scanline overlay and hard-edged sprite outlines — no neon glow anywhere
- Synthesized square-wave **PC-speaker-style** sound effects

### Cheats
Seven classic-style codes are built in. See [Cheat codes](#cheat-codes).

---

## Install & play

### Option A — Standalone EXE (recommended)

1. Open your **Downloads** folder.
2. Double-click **`RiftStrike95.exe`**.
3. The game extracts itself to `%LOCALAPPDATA%\RiftStrike95` and opens in a dedicated, chromeless app window.

There is **no installer**, no setup wizard, and no internet connection required. You can copy the `.exe` to a USB stick, another folder, or another Windows PC and it will still work.

### Option B — Run directly from source

1. Keep `index.html`, `styles.css`, and `game.js` together in the same folder.
2. Double-click `index.html` — it opens in your default browser.
3. Press **ENTER** or click **PRESS ENTER TO PLAY**.

No build step, packages, or server are needed for this option.

---

## Controls

| Action | Keyboard / mouse | Touch |
| --- | --- | --- |
| Move | `W` `A` `S` `D` or arrow keys | Drag on the screen |
| Aim | Mouse pointer | Auto-aim at nearest enemy |
| Fire | Hold left mouse button | Automatic while dragging |
| Dash | `SPACE` | Tap the **DASH** button |
| Boost / TURBO | `SHIFT` or `Q` when meter is full | `ENTER` when meter is full |
| Pause | `P` or `ESC` | — |
| Start / retry | `ENTER` | Tap the screen |
| Select upgrade | `1`, `2`, `3` or click a card | Tap a card |

Sound activates on your first key press or click (browser autoplay policy).

---

## Cheat codes

Type these **during play**. A confirmation banner appears when one is accepted. They are also listed on the title screen.

| Code | Effect |
| --- | --- |
| `GATLINGER` | **30 rapid-fire boosts** — HUD shows `GATLING` |
| `SHIELD` | 30 seconds of invulnerability |
| `BOOST` | Instantly fills the boost meter |
| `REPAIR` | Restores hull to maximum |
| `CASH` | Adds 10,000 to your score |
| `WARP` | Skips to the next wave |
| `XYZZY` | Jumps straight to the boss wave |

Cheats are per-run and are not saved.

---

## System requirements

| Requirement | Details |
| --- | --- |
| Operating system | **Windows only** (Windows 10 / 11 recommended) |
| Browser for EXE | Microsoft Edge or Google Chrome installed |
| Framework | .NET Framework 4.x (already included with modern Windows) |
| Processor | Anything that can run a modern browser |
| Memory | A few hundred MB, honestly |
| Disk space | ~300 KB for the EXE; a small extracted folder in `%LOCALAPPDATA%` |
| Internet | Not required |

The source version needs only a browser with HTML5 canvas support.

---

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Game page, DOS windows, HUD markup |
| `styles.css` | EGA palette, beveled UI, CRT overlay |
| `game.js` | Game engine, rendering, audio, input, cheats |
| `build_exe.ps1` | Builds the standalone EXE with the C# compiler |
| `RiftStrike95Launcher.cs` | Generated launcher source (created by the build script) |
| `RiftStrike95.exe` | Built executable — also copied to your Downloads folder |
| `README.md` | This file |

---

## Rebuild the EXE

If you edit the game files, regenerate the executable:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\build_exe.ps1"
```

The script reads `index.html`, `styles.css`, and `game.js`, embeds them as base64 into a small C# launcher, and compiles it with the .NET Framework C# compiler (`csc.exe`).

> The build script currently has absolute paths for this machine (`C:\Users\oliv085n\Documents\Default Project` and `C:\Users\oliv085n\Downloads`). Edit `$src` and `$out` near the top if you move the project.

---

## Troubleshooting

**Windows Defender SmartScreen warns about the EXE**
The file was built locally and is unsigned. Choose **More info → Run anyway** if you trust it.

**The game opens as a normal browser tab instead of its own window**
Make sure Edge or Chrome is installed. The launcher uses a separate browser profile to force a dedicated app window.

**No sound**
Browsers block audio until the first interaction. Press a key or click once. Also check that your system volume isn't muted.

**Controls feel slow**
The render buffer is deliberately low-resolution and chunky. That's the 1995 look, not a bug.

**Personal best disappeared**
Best score is stored per browser profile in local storage. The EXE uses its own isolated profile, so its best score is separate from the source version opened in your normal browser.

---

## Credits

Designed and built with **OpenCode**. All art, sound, and code are original to this project. No external assets or libraries are required.

*RIFT STRIKE '95 — survive the grid. Break the loop.*
