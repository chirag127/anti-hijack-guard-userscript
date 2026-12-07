---
type: Reference
description: Commands to install and check the anti-hijack-guard userscript, with healthy output.
tags: [userscript, commands, verification]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

There is no package.json, test suite, or build. These checks are the only ones available.

## Syntax check

```sh
node --check anti-hijack-guard.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

## Show version

```sh
grep -n "^// @version" anti-hijack-guard.user.js
```

Healthy output (verified 2026-12-07):

```text
4:// @version      0.1.0
```

## Install

Open the raw URL in a browser with Tampermonkey, Violentmonkey, or ScriptCat:
`https://raw.githubusercontent.com/chirag127/anti-hijack-guard-userscript/main/anti-hijack-guard.user.js`.
The manager shows its install page. Not run here (needs a browser).

## Manual test

On a page that blocks right-click, right-click should show the browser menu. The script menu should show `Anti-hijack: ON on <host> — click to toggle`. [GUESS] no automated test exists.
