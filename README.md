# Fiendish Queens

A free, offline, installable Queens puzzle game that only serves hard boards. Unlimited puzzles, sizes 8x8, 9x9 and 10x10, no ads, no packs to buy.

Every puzzle is generated on your device and is guaranteed to have exactly one solution.

Repository: https://github.com/kosakk/Fiendish-Queens

## Rules

Place one queen (crown) in every row, every column and every coloured region. No two queens may touch, diagonals included.

## Controls

| Action | Result |
| --- | --- |
| Tap an empty cell | Dot (a "no queen here" note) |
| Tap a dotted cell | Queen |
| Tap a queen | Back to empty |
| Long press a cell | Queen straight away (long press a queen to clear it) |
| Hold and drag across cells | Paints dots on empty cells (queens are never overwritten) |

One Undo reverses a whole drag stroke.

## Difficulty

- **Fiendish**: needs lookahead (try a queen, see what it breaks).
- **Nightmare**: needs chained lookahead.

Boards are rated by a human-style deduction solver, not by guessing. Easy and Medium boards are never produced. The rating scale is this project's own, so it may not match any other app's "Fiendish" label.

## Features

- Unlimited generated puzzles, 8x8 / 9x9 / 10x10
- Works fully offline once installed
- Light, dark or automatic theme
- Undo, Clear, Hint (reveals a correct queen and is counted on the win screen)
- Optional auto-dots, conflict highlighting, colour-blind region letters, vibration
- Timer, best and average time per mode
- Saves your game and resumes it after closing the app
- Pre-generates boards in the background so "New" is usually instant

## Install on Android

1. Host the files over HTTPS (see below), for example at https://kosakk.github.io/Fiendish-Queens/ once GitHub Pages is enabled.
2. Open the URL in Chrome on your phone.
3. Menu, then **Install app** (or **Add to Home screen**).

## Hosting

Any static HTTPS host works. For GitHub Pages: Settings, Pages, deploy from branch `main` and folder `/ (root)`. The app then lives at https://kosakk.github.io/Fiendish-Queens/.

Opening `index.html` directly from storage also plays, but it cannot be installed as an app without HTTPS.

To test locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (UI plus the generator, inlined) |
| `manifest.webmanifest` | Install metadata |
| `sw.js` | Service worker for offline use (bump `CACHE` when you change the app) |
| `icon-*.png` | App icons |

## How generation works

1. Pick a random valid queen layout (one per row and column, none touching).
2. Grow one connected coloured region around each queen.
3. Search for any second solution; if one exists, move one of its cells into a neighbouring region so it breaks. Repeat until the solution is unique.
4. Hill-climb: nudge region borders, keeping the solution unique, and keep changes that raise the difficulty score until the target level is reached.

The difficulty rater applies these steps in order and records the hardest one needed:

1. Single candidate in a region, row or column
2. A region confined to one line, or a line confined to one region
3. k regions confined to k lines (and the reverse)
4. Lookahead: a queen here would wipe out a region or line
5. Chained lookahead: a queen here leads to a contradiction after levels 1 to 3

Boards that would need deeper guessing than that are discarded.

## Limitations

- Tested in headless Chromium at phone size, not on a range of real Android devices.
- Web app (PWA), not a native APK. It can be wrapped later, for example with Bubblewrap.
- Puzzle code sharing between devices is not implemented.
