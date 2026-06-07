# DREADFIELD

**Minesweeper, but the numbers tell you how *strong* the monsters are.**

A roguelike take on Minesweeper in a single HTML file — no engine, no build step, no dependencies. Vanilla JS, CSS, and inline SVG, styled like a 16th-century occult grimoire.

**▶ Play in the browser:** https://aboriskin.itch.io/dreadfield

## How it plays

- Uncover a tile. Bare ground shows the **combined rank** of the beasts in the eight tiles around it.
- Strike a beast and you fight it: the cost is **its rank minus yours** (minimum 1), and you claim its rank in XP and gold.
- Leveling up heals you completely — so cull the weak first, then take on the giants.
- Clear every tile to descend. Each floor is bigger and hungrier.
- Elixirs heal. Daggers mark tiles you suspect. Death is permanent; the score is how deep you got.

**Controls:** click / tap to uncover · right-click / long-press to mark.

## Running locally

Open `index.html` in any modern browser. That's the whole game.

## Tech

- Single-file HTML5: vanilla JavaScript, CSS, inline SVG icons — no frameworks, no raster art.
- Procedural floors from a weighted monster distribution; first click is always safe.
- Best score persists in `localStorage`.

Made with the help of Claude (Anthropic). Cover art generated with AI.
