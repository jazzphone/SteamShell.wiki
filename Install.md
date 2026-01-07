# Install

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


## Requirements
- Windows 10/11
- **AutoHotkey v2** (script is written for AHK v2.x)
- Steam installed
- Optional (for video splash): **mpv** available on disk (see [Splash Videos](Splash-Videos))

## Files
Typical layout:
- `SteamShell-Maximize-ChatGPT-v15-SplashVideo.ahk` (or compiled `SteamShell.exe`)
- `SteamShellSettings.ini` (auto-created on first run)
- `docs/` (documentation)
- `docs/images/` (screenshots)

## Quick start
1. Place SteamShell in its own folder.
2. Run the script once. It will generate `SteamShellSettings.ini` if missing.
3. Open the Control Panel (**Ctrl+Alt+Shift+P**) and confirm:
   - Steam path is correct
   - Focus helpers are enabled as desired
   - Controller mode works (hold View/Back)
4. (Optional) Configure video splash (see [Splash Videos](Splash-Videos)).

## Boot-to-Steam (optional)
There are two common approaches:

### Option A: Startup shortcut (simplest)
- Put a shortcut to SteamShell in:
  - `shell:startup` (per-user startup folder)

### Option B: Shell replacement (kiosk-style)
SteamShell supports a “shell replacement” approach for console-style boots. If you do this:
- Keep an emergency escape path: **Ctrl+Alt+Shift+E**
- Test thoroughly before relying on it.

When Steam exits, SteamShell restores desktop state (taskbar + Explorer) and then resets Winlogon shell back to SteamShell for next boot.
