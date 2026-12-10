# anti-hijack-guard

A single-file userscript that restores right-click, text selection, copy and
cut, drag, and keyboard shortcuts on pages that block them. It runs at
`document-start` and stops the page's handlers with capture-phase listeners.

- Source: `anti-hijack-guard.user.js` (the whole script, with metadata block).
- Repo: `chirag127/anti-hijack-guard-userscript`, default branch `main`.
- It is a submodule of the `chirag127/userscripts` collection, which builds
  the install catalog.
- License: MIT.

## Commands

There is no `package.json`, build, test suite or CI in this repo.

Syntax check:

```sh
node --check anti-hijack-guard.user.js && echo OK
```

Healthy output:

```text
OK
```

Show the version:

```sh
grep -n "^// @version" anti-hijack-guard.user.js
```

Healthy output:

```text
4:// @version      0.1.0
```

Install: open the raw URL in a browser with Tampermonkey, Violentmonkey or
ScriptCat:
`https://raw.githubusercontent.com/chirag127/anti-hijack-guard-userscript/main/anti-hijack-guard.user.js`.

Manual test: on a page that blocks right-click, the browser menu should open.
The manager menu should show `Anti-hijack: ON on <host> — click to toggle`.

## Constraints

- Keep it one file with no dependencies and no build step.
- Bump `@version` on every behavior change; managers update through
  `@updateURL` and `@downloadURL`, which point at `main`.
- No on-page UI. The only control is the userscript manager menu command.
- Keep the per-host off switch (`disabled:<host>` via `GM_getValue` and
  `GM_setValue`).
- Do not touch page CSS; `user-select: none` is out of scope.
- Commit and push here first, then update the gitlink in the parent
  `userscripts` repo and rebuild its catalog there.
- Public repo: no private paths, emails or hosts in commits.

## Knowledge

Durable notes live in [okf/index.md](okf/index.md) (OKF v0.3): architecture,
commands and design decisions.
