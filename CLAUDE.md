# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A collection of browser games, each as a single self-contained HTML file (HTML + CSS + JS, no build step, no dependencies). Open any file directly in a browser to play.

## Git workflow

All work must be committed and pushed to `origin/master` (https://github.com/serjthomas/ClaudeCodeTest) regularly — after every meaningful change, not just at the end of a session. This keeps the repository as the source of truth and ensures no work is ever lost.

- Commit after each logical unit of work (new feature, bug fix, refactor) — don't batch unrelated changes into one commit
- Use clean, descriptive commit messages that explain what changed and why (e.g. `"Add pause button to Snake"` not `"update"`)
- Push to `origin/master` immediately after committing
- A Stop hook auto-commits and pushes any remaining uncommitted changes as a safety net, but explicit commits with good messages are always preferred

`gh` CLI is at `/c/Program Files/GitHub CLI/gh.exe` — not on PATH in bash, use the full path when needed.

## Architecture pattern

Each game file is structured as: CSS-in-`<style>` → static HTML skeleton → JS game logic in `<script>`. There is no module system, no bundler, and no external libraries.

**Tic Tac Toe (`tictactoe.html`):**
- `board`: flat 9-element array (`null | 'X' | 'O'`)
- `checkWinner()` / `checkBoardResult()`: same logic duplicated — one updates DOM, one is used by the minimax recursion on a plain array copy
- CPU uses full minimax (unbeatable); O always maximizes, X always minimizes

**Snake (`snake.html`):**
- Game loop driven by `setTimeout(loop, getSpeed())` — speed increases with score
- `snake`: array of `{x, y}` grid cells; head is index 0
- `nextDir` buffers the next direction to prevent 180° reversal mid-step
- High score persisted via `localStorage` key `snakeBest`
