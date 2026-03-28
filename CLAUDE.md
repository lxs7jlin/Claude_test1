# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file Tic Tac Toe web app (`index.html`) with no build system, dependencies, or server. Open the file directly in a browser to run it.

## Architecture

Everything lives in `index.html` — CSS, HTML, and JavaScript are all inline. There is no bundler, framework, or backend.

**Auth flow:** Users register/login via a login screen. Credentials and the active session are stored in `localStorage` (`ttt_users` = `{username: password}` map, `ttt_session` = current username). On page load, a valid session auto-logs the user in.

**Game logic:** The board is a flat 9-element array. `makeMove()` is the central function — it updates state, checks for a win via `checkWin()` (comparing against the 8 `WINS` combos), detects draws, updates scores, and advances the turn.

**AI (vs Computer mode):** Uses full minimax (`minimax()` / `checkWinBoard()`) — the CPU plays optimally and cannot be beaten, only drawn.

**Screen switching:** Two `<div>` screens (`#login-screen`, `#game-screen`) toggle `display` directly via `style.display`.

## GitHub

Repository: https://github.com/lxs7jlin/Claude_test1
Branch: `main` — commit and push all changes after completing each task.
