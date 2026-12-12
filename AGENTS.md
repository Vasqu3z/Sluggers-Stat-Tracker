# Sluggers Stat Tracker

Fork of C²'s (`isThatC2/Sluggers-Stat-Tracker`) Python Dolphin memory reader that tracks live Mario Super Sluggers stats for Comets League Baseball Season 3.

## Fork & checkout rules

- Upstream code is unlicensed — keep every fork change small, surgical, and offerable upstream, with one logical fix per commit.
- `Comets-League-Baseball/tools/gameday/gameday.py` launches whatever branch is currently checked out in this directory. Never leave this repo on an experimental branch before a game night.
- Never start a second tracker instance while Game Day is running; both would attach to Dolphin.

## Contracts (do not break)

- **Log wording:** Game Day and the downstream converter parse these exact log strings (checked by `bun run verify:contracts` in `Comets-League-Baseball/website`):
  - `"Match is starting now!"`
  - `"Game log saved to '…'"`
  - `"X vs. Y @ Z"`
  - `"Score Updated:"`
  - `"Next: Top/Bottom of inning N"`
  - `"'s hit was caught!"`
  - `"put X out!"`
  - `"bobbled the ball!"`
  - `"It seems a game has already started"`
- **Output files:** each game writes `output/<Away> vs <Home> - <time>.xlsx` and a matching `.log`; Game Day writes a sibling `.marks.json`. Game Info cells `L9` and `L10` record late starts and early quits.
- **Fixed memory addresses:** the tracker reads fixed Dolphin RAM addresses directly. Any Sluggies patch option that relocates memory (such as its CPU vs. CPU option) breaks tracking.

## Context pointers

- `stat_tracker.py` — main Dolphin RAM polling loop, play detection, and event logging.
- `outputter.py` — Excel workbook (`Stat_Template_DO_NOT_REMOVE.xlsx`) and `.log` writer.
- `MemoryHandling/` — Dolphin memory address definitions and readers.
- `pyproject.toml`, `uv.lock`, `build.py` — Python `>=3.12` + `uv` environment (`dolphin-memory-engine`, `openpyxl`, `pyinstaller`).

## Verification & known issues

- Syntax check: `python -m py_compile stat_tracker.py outputter.py dolphin_mem.py`
- Log-contract check: `bun run verify:contracts` from `D:\Projects\Comets-League-Baseball\website`.
- Behavior verification requires real Dolphin games checked against each game's end screen (ask Anthony before launching Dolphin).
- Known issues: a bases-loaded hit-by-pitch may count its run twice, and the tracker logs a harmless `"state 144"` error after leaving the end screen.
