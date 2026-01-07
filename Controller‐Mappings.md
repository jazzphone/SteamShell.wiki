# Controller Mappings

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


SteamShell provides a couch-friendly “controller mouse mode” that activates **only while holding View/Back**.

## Default behavior (always when View/Back is held)
- Right stick: mouse movement (RT often acts as “fast” movement depending on config)
- Left stick: scroll wheel behavior (rate-limited)
- D-pad: arrow keys

## Configurable buttons (Short + Long)
- A, B, X, Y
- LB, RB, LT, RT
- Start/Menu
- L3, R3

Mappings can be:
- **Builtin actions** (LeftClick, RightClick, Enter, Esc, AltF4, TabTip, OSK, WinG, TaskManager, None)
- **Recorded shortcuts** (Send-style chords captured via the Mapping UI)

## Mapping UI
Open from the Control Panel → “Controller Mapping”.
- Edit Short/Long actions per button
- Record keyboard shortcuts without typing
- Save to `SteamShellSettings.ini` under `[ControllerMap]`

## Known UX limitation (recording)
While recording a shortcut, Windows will also receive the keypress (e.g., Ctrl+Alt+Tab will show the switcher while capturing).
The recorder will still capture the shortcut correctly.
