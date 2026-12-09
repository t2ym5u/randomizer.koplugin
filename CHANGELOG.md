# Changelog

## [1.0.14] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.0.13] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.0.12] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.0.11] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.0.10] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.0.9] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.0.8] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.0.7] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.0.6] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.0.5] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.0.4] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.0.3] - 2026-11-04

### Fixed
- The tool no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.0.2] - 2026-11-04

### Changed
- Uses less memory: the tool loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unused.

## [1.0.1] - 2026-11-03

### Fixed
- Always listed under Tools → Games → Party & quiz, never under "Other",
  whichever game's copy of the shared category table the reader loaded.

## [1.0.0] - 2026-11-03

### Added
- First release: coin flip, random number in a range, pick a name, turn order, balanced teams (2–6) and a raffle without replacement, with large results for the whole table.
- Saved lists of names (create, edit, rename, delete), and import of the Score sheets players.
- Draws seeded from the system's entropy each time the screen opens; history and raffle in progress kept across sessions.
- Rules in English and French; interface in English, French, Spanish and German.
