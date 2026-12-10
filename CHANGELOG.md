# Changelog

All notable changes to SnipTray will be documented in this file.

## [1.0.0] - 2026-12-11

### Added
- Initial public release of SnipTray for Windows.
- Permanent Snipping Tool icon in the system tray; left-click opens Windows screenshot mode (`ms-screenclip:`).
- Customizable single-key global hotkey (default `F9`) via the Windows `RegisterHotKey` API, configurable from Right-click → Set Hotkey... and saved in `%LOCALAPPDATA%\SnipTray\config.ini`.
- Optional auto-startup with Windows (Registry Run key), toggleable from the tray menu.
- Single-instance protection.
- Clean self-uninstall that removes the startup entry, registry keys, and files.
- Step-by-step tutorial presentation (`SnipTray_Tutorial.pdf`).
