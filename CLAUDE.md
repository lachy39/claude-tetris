# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No build, no deps, no package.json, no tests, no linter. README.md is in Spanish; UI strings are Spanish too.

## Run

Open `index.html` directly, or serve statically: `python -m http.server 8000` → http://localhost:8000.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, `game.js` (all logic, one global script, `'use strict'`).

- `index.html` hardcodes canvas size `#board` 300×600 (= `COLS*BLOCK` × `ROWS*BLOCK`). Changing `COLS`/`ROWS`/`BLOCK` in `game.js` requires editing canvas `width`/`height` there. `#next-canvas` is 120×120 (4×4 cells at 30px; `drawNext` hardcodes `NB = 30`).
- `game.js` state is module-level `let` vars (`board`, `current`, `next`, ...) reset by `init()`; restart button calls `init()`.
- Board = `ROWS×COLS` int matrix; 0 empty, 1–7 index into both `COLORS` and `PIECES` (same index = piece type).
- Flow: `loop` (rAF) accumulates `dropAccum` vs `dropInterval` → gravity or `lockPiece()` (`merge` → `clearLines` → `spawn`). `spawn` promotes `next` and calls `endGame()` if the new piece collides.
- Pause/game over cancel the rAF (`cancelAnimationFrame(animId)`); resume restarts `loop` manually. `endGame` stops the loop, so the loop never runs with a colliding spawn.
- Rotation: `rotateCW` + horizontal-only kicks `[0,-1,1,-2,2]` in `tryRotate` (no SRS, no CCW).
- Scoring: `LINE_SCORES[cleared] * level`; soft drop +1/cell, hard drop +2/cell; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000-(level-1)*90)`.
