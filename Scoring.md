# Scoring

**Wiki pages:** [Home](Home) • [Install](Install) • [Settings](Settings) • [Debugging](Debugging) • [Controller Mappings](Controller-Mappings) • [Splash Videos](Splash-Videos) • [Tips](Tips) • [Gotchas](Gotchas) • [Scoring](Scoring)


SteamShell uses a “candidate scoring” approach each tick (and on some one-shot triggers) to decide which window to foreground.
The goal is to avoid random focus-stealing while still recovering from common Steam/game/launcher focus problems.

## 1) Candidate windows
SteamShell builds a list of visible top-level windows, then filters out:
- Cloaked/hidden windows (DWM cloaked/UWP-style)
- Tooltips/transient popups and known “don’t touch” classes
- SteamShell’s own GUI windows (Control Panel, Mapping UI, etc.)
- Anything excluded by INI (exe/class excludes)

## 2) Hard gates (override scoring)
Before scoring, a few “strong rules” may apply:
- Game Foreground Assist can win when a game-like fullscreen window is detected and it’s time to help.
- AlwaysFocus EXEs can win over Steam when present.
- Hands-Off mode pauses most focus intervention.

## 3) Score signals
Candidates get points from signals like:
- Fullscreen-ness / size (large windows score higher)
- Visibility state (minimized/hidden score low or are dropped)
- Process identity (Steam/game/AlwaysFocus weights)
- Recency/cooldowns (prevents focus thrash)
- Optional audio activity signal (if enabled)

## 4) Selection + safety checks
SteamShell activates the best candidate only when safe:
- avoids repeated activations every tick (cooldowns)
- tries not to fight the user (hands-off or recent manual changes)
- logs why something won (and why others were skipped) when logging is enabled

## Tuning tips
- Too aggressive: increase cooldowns, reduce sensitivity, use Hands-Off.
- Not aggressive enough: lower cooldowns slightly or add the launcher to AlwaysFocus.
- Enable logging briefly to see the decision trail.
