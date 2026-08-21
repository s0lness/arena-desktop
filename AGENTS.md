# AGENTS.md

## Project

This repository contains an unofficial Electron wrapper for are.na and a
static landing page in `website/`.

## Setup and checks

- Use Node 22 (`.nvmrc`). Electron Forge packaging currently hangs on Node 24.
- Install dependencies with `pnpm install --frozen-lockfile`.
- Run the desktop app with `pnpm start`.
- Type-check JavaScript with `pnpm type-check`.
- Package the current platform with `pnpm package`.
- Preview the landing page with `python -m http.server 8123 --directory website`.

There is no automated test suite. For desktop changes, run the type-check and
package commands and manually exercise the affected platform behavior.

## Structure

- `src/index.js` owns the Electron lifecycle.
- `src/utils.cjs` creates are.na and external browser windows.
- `src/injectedArenaScript.js` is the preload for top-level are.na windows.
- `src/ipc.js` defines navigation IPC handlers.
- `src/menu.cjs` defines application and context menus.
- `forge.config.js` contains packaging, signing, maker, and publishing config.
- `website/` is a dependency-free static site.

## Constraints

- Preserve the native macOS title bar behavior and the Windows Window Controls
  Overlay when changing window chrome.
- Keep non-are.na pages out of the are.na preload path.
- Do not commit tokens or local environment files. Publishing reads
  `GITHUB_TOKEN` from an ignored local `.env`.
- Do not change release destinations, signing, or notarization settings without
  explicit maintainer approval.
