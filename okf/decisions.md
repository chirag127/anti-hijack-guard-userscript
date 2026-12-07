---
type: Reference
description: Design decisions evident in the anti-hijack-guard source.
tags: [userscript, decisions]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- Run at `document-start`. The capture listeners on `window` then register before page handlers.
- Use `stopImmediatePropagation()` in the capture phase, not `preventDefault()`. Page handlers never see the event, and the browser default still runs.
- Also no-op the `on*` property setters. This defeats late `document.oncontextmenu = () => false` assignments.
- Ignore errors from `defineProperty`. Some hosts freeze the properties; the listener still works.
- Store the off switch per hostname (`disabled:<host>`). One broken site does not disable the script elsewhere.
- Reload after toggling, so the listeners are added or skipped cleanly.
- Do not touch CSS. Selection blocked by `user-select: none` is left to a style extension.
