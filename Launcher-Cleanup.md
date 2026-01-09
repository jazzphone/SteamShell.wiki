# Launcher Cleanup

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Launcher Cleanup](Launcher-Cleanup) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


Launcher Cleanup is designed for a console-style Steam Big Picture setup where third-party launchers can remain running after you exit a game.

It closes/kills configured launcher processes **only after you return to Steam** and conditions are safe.

---

## What it does

When triggered, SteamShell will attempt to:
1. Gracefully close launcher UI processes
2. If `HardKill=true`, forcefully terminate stubborn processes
3. Kill helper/background processes (e.g., WebCore/service helpers)

---

## When it triggers

Launcher Cleanup triggers when:
- `Enable=true`
- Steam has been foreground continuously for `SteamForegroundSec`
- Cooldown (`CooldownSec`) has elapsed since last run
- If `RequireNoGame=true`, SteamShell must detect that **no game is running**

Recommended settings (good starting point):

```ini
[LauncherCleanup]
Enable=true
HardKill=true
SteamForegroundSec=30
CooldownSec=120
RequireNoGame=true
UseCpuAudio=true
CpuThreshold=8
AudioPeakThreshold=0.01