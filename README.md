# Andreas' Arcade — personal games hub

A personal hub for game ideas and game prototypes. Every game is a single
self-contained HTML file (inline CSS + JS) — no build step, no dependencies,
nothing to install. Add a file, link it from the hub, done.

## Play

- **Live:** https://proeli-81.github.io/tower-blocks/ (GitHub Pages, served from the repo root)
- **Local:** open `index.html` directly in a browser, or serve the folder:

  ```sh
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

## Games

| Game | File | Status | What it is |
|---|---|---|---|
| Tower Blocks | `tower-blocks.html` | playable | Tap to drop the moving block and stack the tower. Perfect stacks build combos and regrow the tower; golden blocks double points, slow-mo blocks ease the next drop. Easy / Normal / Hard difficulty, best score saved in `localStorage`. |
| Hex-Hex | `hex-hex.html` | playable | Tap a hex to slide it along its arrow until it leaves the board or hits another hex or a stone. Randomly generated boards that a built-in solver proves solvable before use — tiles can dead-end each other, so move order matters. Includes undo, a moves-vs-par counter, a stuck-detector, an Easy/Normal/Hard difficulty selector (persisted in `localStorage`), and animated slides, edge-dissolve particle bursts and staggered pop-ins. Moves apply instantly and animate in parallel — no waiting between clicks; WebAudio sound effects (dissolve on exit, blop on impact) with a persisted mute toggle. A live solve timer drives a pace-based ramp: finishing faster than ~0.5–1 s per tile makes the next level jump +4/+2 instead of +1. |

## Add a new game

1. Create `your-game.html` in the repo root — one file with inline `<style>` and `<script>`, copying the skeleton of an existing game.
2. Add a card to `index.html`: copy an existing `<a class="game">` block and change the `href`, emoji, title and description.
3. Remove or reuse the "Coming soon" placeholder card.

Conventions:

- One game per file, `kebab-case.html`, linked from `index.html`.
- Keep games dependency-free; canvas or DOM both fine.
- Persist per-game settings/scores in `localStorage` under a game-specific key (e.g. `towerBlocksBest`).

## Ideas

The backlog of game ideas and works-in-progress lives in [IDEAS.md](IDEAS.md).

## Project layout

```
index.html          hub / game menu (entry point for GitHub Pages)
tower-blocks.html   stacking game
hex-hex.html        hex sliding puzzle
IDEAS.md            ideas backlog
```
