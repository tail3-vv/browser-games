# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A collection of self-contained browser games. Each game is a **single HTML file** with embedded CSS and JS — no build step, no dependencies, no server required. Open any file directly in a browser to play.

**GitHub:** https://github.com/tail3-vv/browser-games  
**Stack:** Vanilla HTML5 + CSS + JavaScript only.

## Running the games

Double-click any `.html` file, or from PowerShell:

```powershell
Start-Process "shooter.html"
Start-Process "tictactoe.html"
```

## Git workflow

**Commit and push after every task that changes files — before reporting done.** This is the save mechanism for the project; never leave completed work uncommitted.

```powershell
git add <changed-files>
git commit -m "short imperative summary of what changed and why"
git push
```

Rules for commits:
- Stage only the files relevant to the task — not everything with `git add .`
- Write the message in the imperative ("Add enemy type", not "Added" or "Adding")
- Include a short body line if the why isn't obvious from the title
- Push immediately after committing — a local-only commit is not a save point

Remote is `origin` → `main` on `https://github.com/tail3-vv/browser-games.git`.

## Architecture: shooter.html (Sector Zero)

The shooter is structured as a single flat script with clearly delimited sections (marked with `=== SECTION ===` comments). Execution order matters — classes and globals are defined before they're referenced.

**Core pattern — game singleton + `requestAnimationFrame` loop:**

```
game object  →  update(dt)  →  render()  →  requestAnimationFrame
                    │
              switch on game.state
              (MENU / PLAYING / LEVEL_COMPLETE / GAME_OVER)
```

**Key globals:**
- `game` — owns all mutable runtime state: `player`, `enemies[]`, `bullets[]`, `particles[]`, `shake`, `score`, `level`, `state`
- `waveMgr` — singleton that reads from the `LEVELS[]` config table and drip-spawns enemies on a timer; transitions `game.state` to `LEVEL_COMPLETE` when all waves clear
- `keys` / `mouse` — raw input state updated by event listeners; polled each frame by `Player.update()`

**Sprite rendering:** All characters are drawn with `px(x, y, w, h, color)` — a thin wrapper around `ctx.fillRect`. No image files exist. `EnemyBase.drawBody()` switches on a `type` string (`'basic'` / `'fast'` / `'heavy'`) to draw the right pixel art shape. Player body stays upright; only the gun arm is rotated via `ctx.save/translate/rotate/restore`.

**Enemy system:** `EnemyBase` provides shared state and `baseUpdate(dt)` (walk animation, hit-flash, contact damage). Subclasses override `update(dt)` for AI behavior:
- `EnemyBasic` — straight-line chase via `moveToward()`
- `EnemyFast` — zigzag: adds a perpendicular sine component to movement
- `EnemyHeavy` — state machine: `'plod'` → `'windup'` (flash telegraph) → `'charge'` (3.8× speed dash)

**Collision:** Circle-circle only (`circleOverlap`). Bullet-enemy checks are O(n×m) brute force — fine at the entity counts used.

**Delta time:** Loop caps `dt` at 50ms to prevent spiral-of-death on tab switch. All physics and timers multiply by `dt`.

**Level data:** `LEVELS[]` is a declarative config array (5 hand-crafted levels). `genLevel(lvl)` produces procedurally scaled levels for level 6+. To add a new level, append an entry to `LEVELS[]` following the `{ waves: [ { spawns: [{type, count}] } ] }` shape.

**Adding a new enemy type:**
1. Add a color pair to `PAL`
2. Subclass `EnemyBase`, set `deathColor`, implement `update(dt)` and `draw()`
3. Add a `drawBody` branch in `EnemyBase.drawBody()` for the new type string
4. Wire into `spawnEnemy()` and the `LEVELS[]` spawn lists

## Architecture: tictactoe.html

Simple DOM-based game. State is three module-level variables (`board`, `current`, `over`). The minimax AI (`bestMove` → `minimax`) is unbeatable — it runs synchronously on the 9-cell board so performance is not a concern. Scores persist only for the browser session.

## Conventions

- **Single-file only** — all CSS and JS stays embedded in the HTML file; no external assets.
- **No frameworks** — plain `ctx.fillRect` / DOM APIs. Don't introduce libraries.
- **Retro dark palette** — dark navy/black backgrounds, monospace fonts, pixel-art visuals. New games should match this aesthetic.
- **`px()` for canvas drawing** — use the existing `px(x, y, w, h, color)` helper instead of calling `ctx.fillRect` directly.
- **`ctx.globalAlpha`** — always reset to `1` immediately after any draw that sets it.
