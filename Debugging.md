# Debugging

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


SteamShell includes built-in tooling to answer: “why did it focus that?” / “why didn’t it?”

## Live Log Viewer
Open from the Control Panel:
- Newest entries first
- Quick actions like open/copy/clear/refresh (depending on build)

## Logging modes
- Basic operation log (recommended)
- More verbose scoring logs (for tuning)
- Optional “log skipped candidates” to see why something *didn’t* activate

## One-shot hotkeys
- **Ctrl+Alt+Shift+R**: reload settings
- **Ctrl+Alt+Shift+G**: run Game Foreground Assist immediately (tests detection)
- **Ctrl+Alt+Shift+P**: open Control Panel
- **Ctrl+Alt+Shift+E**: emergency desktop restore / exit path

## Troubleshooting loop
1) Turn logging on temporarily  
2) Reproduce once  
3) Check for exclusions/cooldowns/hands-off/winner reason  
4) Adjust one setting → reload → test again
