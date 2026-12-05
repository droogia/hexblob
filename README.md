# HEXBLOB

A Tetris-like game on a hexagonal grid, in a single HTML file. No build step, no dependencies (only Google Fonts for the typography, with a fallback if offline).

Pieces arrive from outside the board at any angle and fall toward the centre, piling up into a blob.

## Play

Play live at  https://droogia.github.io/hexblob/

Or open `hexblob.html` locally in a browser.

## Controls

| Key | Action |
|---|---|
| `↑` | Rotate piece clockwise, around the hex nearest its centre of mass (the dark dot) |
| `←` / `→` | Move piece counter-clockwise / clockwise around its ring |
| `↓` | Soft drop (one step toward the centre) |
| `Space` | Hard drop |
| `P` | Pause |

## Rules

- **Centre blob:** the centre hex plus the 6 around it, all filled, clears.
- **Ring clear:** 7 or more contiguous hexes on the same ring (ring 2 and outward) clear.
- **Gravity:** after a clear, everything slides toward the centre, which can trigger chain reactions (each link in a chain multiplies the score).
- **Game over:** a piece locks while part of it is still outside the board, i.e. the pile has reached the edge.
- **Scoring:** cleared hexes × 10 × chain × level, plus 1 per soft-drop step and 2 per hard-drop step. Level goes up every 21 hexes cleared.

## Settings

The panel on the right is saved in your browser (`localStorage`).

- **Speed (1–10):** starting step time, from 900 ms down to about 120 ms. It still speeds up with each level. Applies immediately.
- **Rings (4–16):** board size, from 61 to 817 hexes. Applies to the next game.
- **Random hex spawn:** after every piece, one extra hex appears touching the existing blob. Applies immediately.

The UI scales to the window size, so it fills a 4K screen, and the canvas renders at the screen's native resolution.

## Tuning

The constants at the top of the script in `hexblob.html` control the rest: `ZONE`, `GRAVITY`, `MIN_MS`, `LEVEL_FACTOR`, `CLEAR_RUN`, `HEX_EVERY`, `HEX_COLOR`.
