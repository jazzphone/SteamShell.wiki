# Gotchas

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


## Steam exit behavior
When Steam closes, SteamShell restores the normal desktop state:
- Unhides the taskbar
- Temporarily sets Explorer as the shell (Winlogon Shell)
- Starts/restarts Explorer to restore a usable desktop
- Then reverts the shell setting back to SteamShell.exe for next boot

## Explorer “ghost mode”
SteamShell may keep Explorer running in the background with the taskbar hidden so Windows features depending on UWP plumbing
(e.g., Microsoft Game Bar) still work.

## Exclusive fullscreen limits
Some exclusive fullscreen apps cannot always be brought to the front by third-party activation calls. If Alt+Tab works but
script activation doesn’t, that’s often an OS-level focus restriction. SteamShell mitigates many cases but can’t override
all exclusive focus rules.

## Recording shortcuts triggers Windows
The shortcut recorder captures correctly, but the OS will also see the shortcut while recording.

## If you get stuck
- Keep **Ctrl+Alt+Shift+E** available as an emergency escape.
- Having a USB keyboard attached for kiosk builds is worth it.
