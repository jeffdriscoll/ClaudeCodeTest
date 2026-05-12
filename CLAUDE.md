# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git and GitHub

The repo is hosted at **https://github.com/jeffdriscoll/ClaudeCodeTest**.

After every meaningful change, commit and push:

```
git add <files>
git commit -m "short description of what changed and why"
git push
```

Commit conventions:
- One logical change per commit — don't bundle unrelated edits
- Message format: imperative present tense, e.g. `add enemy shield mechanic` not `added shields`
- Never use `--no-verify` or force-push `main`

## Running the games

No build step. Open any HTML file directly in a browser:

```
open shooter.html
open tictactoe.html
```

## Project structure

This is a collection of self-contained browser games — each game is a **single HTML file** with inline CSS and JavaScript. No frameworks, no bundlers, no dependencies.

## Architecture conventions

**shooter.html** uses a state-machine game loop:
- `G` is the central game object — it owns state (`S.MENU / PLAY / LCOMPLETE / OVER / WIN`), all entity arrays, and drives `update(dt)` + `render()` via `requestAnimationFrame`
- All sprites are drawn procedurally onto offscreen canvases in `buildSprites()` at startup — no image files
- Entity arrays (`bullets`, `enemies`, `particles`) are culled each frame with `filter()`
- `Input` is a singleton that tracks keyboard (`e.code`) and mouse state; `Input.click()` consumes a click event exactly once
- Wave spawning uses a `spawnQueue` array; enemies trickle in over time via `spawnTimer`
- `LEVELS[]` drives difficulty — each entry defines wave count, spawn delay, enemy count range, and allowed enemy type pool

**tictactoe.html** is a minimal DOM-based game with no canvas.

## shooter.html — game design

### State machine
```
MENU → PLAY → LCOMPLETE → PLAY (next level)
                        ↘ OVER
                        ↘ WIN (all 5 levels done)
```

### Controls
| Input | Action |
|---|---|
| Arrow keys / WASD | Move player |
| Mouse | Aim gun barrel |
| Left click (hold) | Shoot |

### Player stats
- HP: 5 hearts; resets to 5 each new level
- Speed: 185 px/s, fire rate: 1 shot / 200ms, bullet speed: 520 px/s
- Invincibility frames: 0.8s after being hit
- Screen shake (±9px) on hit

### Enemy types
| Type | Shape | Speed | HP | Score |
|---|---|---|---|---|
| Grunter | Orange jagged circle | 78 px/s | 1 | 10 |
| Rusher | Purple diamond | 158 px/s | 1 | 20 |
| Bruiser | Gray-blue hexagon | 48 px/s | 3 | 50 |

Enemies spawn off all 4 canvas edges and home toward the player with a small random drift angle that wobbles over time.

### Level progression
| Level | Waves | Enemies/wave | Spawn delay | Types |
|---|---|---|---|---|
| 1 | 3 | 4–5 | 1.1s | Grunters |
| 2 | 4 | 5–7 | 0.9s | Grunters + Rushers |
| 3 | 5 | 6–8 | 0.75s | All |
| 4 | 5 | 8–10 | 0.65s | All, more Bruisers |
| 5 | 6 | 10–13 | 0.5s | Heavy Rusher/Bruiser mix |

Wave complete when `spawnQueue` is empty and `enemies[]` is empty. Level complete after all waves → 3-second countdown → next level.

### Collision detection
Circle vs circle (`dx²+dy² < (r₁+r₂)²`) — O(n²), acceptable at this entity count. Bullets are consumed on first hit.

### HUD layout
- Top-left: pixel heart sprites (filled / empty)
- Top-center: `LEVEL X — WAVE Y / Z`
- Top-right: `SCORE: 000000`

### Visual details
- Background pre-rendered once to `Spr.bg` (dark grid + radial vignette)
- CRT scanline pass: 1px dark stripe every 3px drawn over the entire canvas last
- Hit flash on enemies: `ctx.filter = 'brightness(4)'` for 0.13s
- Muzzle flash: 5 yellow particles spawned at gun tip on each shot
- Death explosion: 14 colored particles per enemy

## Style

- Vanilla JS (`'use strict'`), no TypeScript
- Dark color palette: `#0d0d1a` background, `#e94560` red accent, `#aaffee` cyan, `#ffdd00` yellow
- Canvas coordinate scaling: mouse events are normalized from CSS pixels to canvas pixels via `getBoundingClientRect()` + explicit scale factors
