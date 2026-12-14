# AURA Handheld Launcher v1.1.0

English | [简体中文](./GITHUB-RELEASE-1.1.0.md#简体中文)

A full-screen, gamepad-first launcher for Windows handhelds and controller players. Wallpapers, background music, custom covers, and tag categories — all operable with a controller.

Electron 33 · Windows x64 (Windows 10 1809+ / Windows 11)

## Highlights

### Bilingual UI
- **UI language switch**: Settings → Appearance → "Interface language" offers 简体中文 / English; first launch auto-detects the system language
- **Instant, everywhere**: sidebar, hint bar, player, settings, detail, forms, modals, controller keyboard and every toast switch immediately — no restart
- **Controller-friendly**: focus the language dropdown and use D-pad up/down to cycle
- **Locale-aware dates**: "周一" for Chinese, "Mon" for English

### Controller experience
- **On-screen controller keyboard**: press A in the library search box to summon it; D-pad to move, A to type, LB/RB for Shift, X to backspace, Y to clear, Start to confirm; mixed Chinese/English input supported
- **Global gamepad focus ring**: navigating with the D-pad or stick highlights the current element; focus is restored after page switches, modals, and list re-renders
- **Adjust settings directly with the controller**: left/right on a slider changes its value (labels update live), up/down on a dropdown cycles options
- **Smart focus entry**: pressing a direction key enters the main content area first, never the window buttons

### Power & startup
- **Power menu** (sidebar "Power"): Exit AURA / Sleep / Restart / Shut down — the last three ask for confirmation
- **Settings → Startup & Power**: launch at login (reflects real system state), start fullscreen on launch

### Visual & interaction polish
- Dark glass scrollbars replacing Chromium defaults
- Horizontal card rows fade at the right edge when scrollable, and reverse the hint at the end
- Fixed four all-black animated wallpaper thumbnails in the wallpaper library
- Placeholder hints and press feedback on the controller keyboard preview row
- Wider search box with the full placeholder visible, plus a keyboard icon button

### Clean first run
- First launch starts with an empty library — no sample games, apps, or tags. The home screen offers an "Add game or software" guide button

## Download

| File | Size | Notes |
|---|---|---|
| `AURA-Setup-1.1.0.exe` | 83.7 MB | NSIS installer, choose your install directory, creates desktop/Start menu shortcuts |
| `AURA-Portable-1.1.0.exe` | 76.4 MB | Portable single file, double-click to run, fits a handheld's TF card |

## Checksums (SHA-256)

```
5213af1dba55ee28baa60d957d2d5f35b14955bfd151a64138ff3e642fc9841a  AURA-Setup-1.1.0.exe
88960f288d257ca64f755693a6058b48dbe86974654a8e3a665fbaa083b39edc  AURA-Portable-1.1.0.exe
```

Verify (PowerShell): `Get-FileHash .\AURA-Setup-1.1.0.exe -Algorithm SHA256`

## Quick start

1. Run the installer, or just double-click the Portable build
2. Drag in `.exe` / `.lnk` files to add games and apps; drag in images/videos to set wallpapers
3. Or click "Add content" in the sidebar to enter covers, launch arguments, and tags manually
4. Connect a controller and everything is playable

## Controller cheat sheet

| Button | Action |
|---|---|
| D-pad / Left stick | Focus navigation (slider = adjust, dropdown = cycle) |
| A / Enter | Confirm; summons the controller keyboard on text fields |
| B / Esc | Back (closes keyboard → modal → returns home, in that order) |
| X | Add content |
| Y | Favorite the focused card |
| LB / RB | Switch pages |
| Start | Toggle the background music player |
| F11 | Toggle fullscreen |

## Notes

- This build is not code-signed; SmartScreen may show "Unknown publisher" — choose "Run anyway"
- Controller support is designed around the standard XInput layout; Sleep/Restart/Shut down are system calls, each with a confirmation prompt
- Data is stored in `%APPDATA%\AURA 掌机启动器\aura-data.json` and survives upgrades
