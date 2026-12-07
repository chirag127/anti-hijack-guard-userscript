---
type: Architecture
description: Structure and runtime flow of the single-file anti-hijack-guard userscript.
tags: [userscript, architecture, events]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

The project is one file: `anti-hijack-guard.user.js`. It has no build step and no dependencies.

## Metadata block

- `@match *://*/*`: runs on every page and frame.
- `@run-at document-start`: runs before page scripts register handlers.
- Grants: `GM_registerMenuCommand`, `GM_getValue`, `GM_setValue`.
- `@updateURL` and `@downloadURL` point to the raw file on `main` in `chirag127/anti-hijack-guard-userscript`.

## Runtime flow

1. Read `disabled:<hostname>` with `GM_getValue` (default `false`).
2. Register a menu command that flips that value and reloads the page.
3. If disabled, stop.
4. Add capture-phase listeners on `window` for `contextmenu`, `selectstart`, `copy`, `cut`, `dragstart`, `mousedown`, `mouseup`, `keydown`. Each calls `stopImmediatePropagation()`.
5. Redefine `oncontextmenu`, `onselectstart`, `oncopy`, `oncut`, `ondragstart`, `onmousedown`, `onkeydown` on `document` and `window` with a getter returning `null` and a no-op setter. Errors are ignored per property.

## Limits

- CSS `user-select: none` is not touched.
- Frames where the manager cannot inject stay blocked.
- `pointer-events: none` overlays are out of scope.
