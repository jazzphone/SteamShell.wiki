# Settings

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


SteamShell reads `SteamShellSettings.ini` from the script folder.

## How to edit safely
- Change one thing at a time.
- Reload settings with **Ctrl+Alt+Shift+R**.
- Turn logging up temporarily when tuning, then turn it back down.

## What most users tune first
1. **AlwaysFocus** list: add launchers/helpers you want prioritized over Steam.
2. **Game Foreground Assist**: adjust sensitivity/cooldowns if games don’t come forward.
3. **Window management**: add exclusions so special windows don’t get centered/maximized.
4. **Controller**: mouse speed, deadzones, poll timing.

## Full annotated template
Keep the full annotated template out of the README and store it in:
- `docs/SteamShellSettings_FULL.ini` (recommended)

If you want, you can also keep a smaller `SteamShellSettings_SAMPLE.ini` in the repo root for quick reference.
