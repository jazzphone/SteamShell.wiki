# Settings Editor

What the desktop editor actually looks like, category by category. For *what the settings
mean*, see [Settings](Settings); for the authoritative list of every key, see the sample
INI it links to. This page is the visual tour.

Open it with `Ctrl+Alt+Shift+S`, from the tray, or from **Open Full Settings Editor** on
the [Quick Menu](Quick-Menu).

It is drivable without a mouse — the hint line under the title says how: **D-pad**
navigates, **A** activates, **LT/RT** switch category, the **right stick** drives the
pointer, **RB** is a pointer action, **Y** saves.

**Save & Apply** writes through a staged replacement, so the batch either lands whole or
leaves the file untouched. **Reload INI** discards unsaved edits and re-reads from disk.
The line at the bottom left tells you which state you are in.

## General

Core shell behaviour and which modules appear in the Quick Menu, plus the accent colour and the two controller hold times.

![Settings editor General page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-general.png)

## Startup & Splash

The optional elevated helper, the Steam executable, and the boot splash — black, timed, or a video played through MPV. See [Splash videos](Splash-Videos).

![Settings editor Startup and Splash page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-startup-splash.png)

## Startup Programs

Up to twenty standard-user programs launched with the shell, with a delay before the first, a gap between each, and a window mode.

![Settings editor Startup Programs page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-startup-programs.png)

## Controller & Cursor

Mouse mode, deadzone, speed and scrolling, cursor hiding, and the input backend. See [Mappings](Controller-Mappings) and [Input recovery](Controller-Recovery).

![Settings editor Controller and Cursor page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-controller-cursor.png)

## Steam

What the View/Back button does on a press that did not reach a mapping, plus the Steam menu, Quick Access and in-game overlay shortcuts.

![Settings editor Steam page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-steam.png)

## Focus & Windows

The window engine — what counts as a game, how hard the shell works to keep it in front, and the exclusion lists. See [Focus & scoring](Scoring).

![Settings editor Focus and Windows page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-focus-windows.png)

## RTSS & Performance

RTSS paths and shortcuts, DLL integration, and frame-cap behaviour. See [RTSS frame cap](RTSS).

![Settings editor RTSS and Performance page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-rtss-performance.png)

## Launcher Cleanup

Which launcher processes close after a game exits, which are protected, and how gracefully. See [Launcher Cleanup](Launcher-Cleanup).

![Settings editor Launcher Cleanup page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-launcher-cleanup.png)

## Advanced & Logging

Game-log detail, log rotation, and the two diagnostic switches — XInput slot logging and the RawInput probe. See [Debugging](Debugging).

![Settings editor Advanced and Logging page](https://raw.githubusercontent.com/jazzphone/SteamShell/main/SteamShell/images/settings-advanced-logging.png)
