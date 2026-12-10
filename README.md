# SnipTray

**The Windows Snipping Tool, always one key away.**

SnipTray is a very lightweight Windows system-tray app (a single ~50 KB executable) that keeps the built-in Windows Snipping Tool within instant reach — in the system tray next to the clock, and on a single customizable hotkey.

## Tutorial

New here? Start with the step-by-step guide:

**[SnipTray Tutorial & Presentation (PDF)](SnipTray_Tutorial.pdf)** — why it exists, installation, every feature, and a shortcut cheat sheet.

## Why SnipTray?

1. **No tray option in Windows** — The Snipping Tool can only be pinned to the taskbar, taking up space. There is no built-in way to keep it in the system tray by the clock. SnipTray puts it there permanently.
2. **One key instead of three** — Screenshots normally need `Win + Shift + S`. With SnipTray, a single key (default `F9`, or any key you choose) opens the Snipping Tool instantly, from any app.
3. **No heavy third-party app** — No need for Lightshot or ShareX if you like the built-in tool. SnipTray simply triggers the real Windows Snipping Tool, with auto-startup included.

## Features

- **Permanent tray icon** — Runs in the background with no window of its own, showing the Snipping Tool icon in the system tray. **Left-click** it and Windows screenshot mode (`ms-screenclip:`) opens immediately.
- **Customizable single-key hotkey** — Uses the Windows `RegisterHotKey` API to watch your chosen key (default `F9`). Press it in any app and the Snipping Tool opens. Change or disable it anytime via **Right-click → Set Hotkey...**; the setting is saved in `%LOCALAPPDATA%\SnipTray\config.ini`.
- **Automatic startup** — Registered in the Windows Registry Run key, so it starts with your PC. Toggle it with the **Start with Windows** option.
- **Single-instance protection** — SnipTray never runs twice: no duplicate icons, no double hotkeys.
- **Clean uninstall** — **Uninstall SnipTray** (or Windows Installed Apps) removes its startup entry, registry keys, and files by itself.

## Installation

1. Download **[SnipTray.exe](SnipTray.exe)** from this repository.
2. Run it once — no setup wizard. The Snipping Tool icon appears in the system tray next to the clock.
   - If Windows SmartScreen appears, choose **More info → Run anyway**.
3. Pin the tray icon so it stays visible.
4. Left-click the icon, or press `F9` from anywhere, to take a screenshot.

## Shortcut Cheat Sheet

| Action | What it does |
| --- | --- |
| Left Click (tray icon) | Open Windows screenshot mode |
| `F9` | Screenshot from any app (customizable) |
| Right-Click → Set Hotkey... | Change or disable the hotkey |
| Right-Click → Start with Windows | Toggle auto-start on / off |
| Right-Click → Uninstall SnipTray | Remove SnipTray cleanly |

## Privacy & Performance

- Completely **offline and local** — no internet use, no data collection.
- No screenshot engine of its own; it triggers Windows' real Snipping Tool, so RAM and CPU use stay tiny.
- Compiled from the original `SnipTray.cs` source.

## Requirements

- Windows 10 or Windows 11 (with the built-in Snipping Tool)

## License

Released under the [MIT License](LICENSE).
