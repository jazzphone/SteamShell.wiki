# Splash Videos

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


SteamShell supports either a black splash screen or an **mpv-powered** startup video splash.

## Why mpv
mpv is used because it’s reliable for fullscreen playback and scaling across different resolutions and display setups.

## Key settings
Common options in `[Splash]`:
- `Mode=Black` or `Mode=Video`
- `VideoPath=...`
- `Mute=true/false`
- `PlayFullDuration=true/false`
- `SafetyMaxMs=...` (**fail-safe maximum time**, not padding)
- `TopmostGuardMs=...` (keeps splash above other windows during boot)
- `ForceSDR=true/false` (prevents HDR/Dolby Vision mode switching)

## SafetyMaxMs explained
`SafetyMaxMs` is a hard timeout so the splash cannot hang forever if playback fails.
Set it longer than your video duration.

## Debug overlay
If enabled (depending on build), the splash can display basic status/errors to help diagnose playback issues.
