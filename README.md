# Nokia Snake

A browser-based Snake game with a **retro Nokia / Game Boy LCD** look: green-tinted screen, chunky pixels, and a simple phone-style frame around the playfield.

## Features

- **Canvas gameplay** — 240×240 pixel grid with 12×12 cells
- **Classic rules** — Eat food to grow and score; collide with a wall or yourself and the run ends
- **Keyboard controls** — Arrow keys only (no 180° turns on the same axis)
- **No toolchain** — Plain HTML, CSS, and JavaScript; no bundler or framework

## Run it

Open `index.html` in your browser (double-click or drag into a window).

For development, a static server avoids subtle `file://` quirks:

```

## Controls

| Key | Action |
| --- | --- |
| ↑ ↓ ← → | Change direction |

## Project layout

| File | Role |
| --- | --- |
| `index.html` | Page shell, canvas, score label |
| `style.css` | Phone frame and LCD styling |
| `script.js` | Game loop, input, collisions, draw |
