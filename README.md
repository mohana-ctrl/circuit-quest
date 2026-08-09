# Circuit Rotate

A single-file browser puzzle game. Rotate tiles to route power from a source to every target on the grid.

## How to play

- Click a tile to rotate it 90°.
- **Purple** = source (always powered).
- **Orange** = target, turns **green** once power reaches it.
- Connect every target before you run out of moves.
- 20 levels, each with a larger grid and more targets as you progress.

## Controls

| Control | What it does |
|---|---|
| Level buttons | Jump to any of the 20 levels |
| **Reset level** | Reshuffle tile rotations and start the current level over |
| **Hint** | Highlights a tile that's rotated wrong, on the path toward an unfinished target |
| ⚙ menu | Home (back to level 1), mute/unmute sound |

## Scoring

- Each target is worth `1000 / targetCount` points when powered.
- Points are lost for every move beyond "par" (par = nodes in the solution + 2 per target).
- Best score per level and total score across all levels are saved to `localStorage` in your browser.

## Hint feature

The Hint button traces the puzzle's original solution tree (built at generation time) from the source to the nearest unpowered target, and highlights the first tile along that path whose current rotation doesn't match the solution. It's free — no move or score penalty.

## Running it

No build step or server needed — just open `circuit-rotate.html` in a browser.

## File structure

Everything (HTML, CSS, JS) lives in a single file: `circuit-rotate.html`. Key parts of the script:

- `generateLevel()` — builds a random spanning-tree circuit for a level (source, targets, connecting tiles, decoy tiles).
- `computePowered()` — BFS flood-fill from the source through matching tile connections to determine what's currently powered.
- `findHintCell()` / `treePath()` — walk the original solution tree to power the Hint feature.
- `render()` — draws the grid as inline SVG wires.
- Sound effects are generated with the Web Audio API (no audio files).
