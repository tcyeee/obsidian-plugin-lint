# obsidian-plugin-lint

A [Claude Code](https://claude.com/claude-code) / Agent **skill** that runs a static-analysis lint pass over an Obsidian plugin before release.

Run the [pre-upload checks](SKILL.md#pre-upload-checks) before each submission or update. Paste an Obsidian community **submission bot** report to look up the checks and suggested fixes.

- **Behavior** — direct filesystem access, vault enumeration, clipboard access and individual vault reads
- **Obsidian API and ESLint rules** — `requestUrl` for network requests, inline styles, `innerHTML`, default hotkeys, `this.app`, `normalizePath()`, sentence case
- **CSS best practices** — CSS variables, `!important`, full 6-digit hex, duplicate properties, `:has()` performance
- **CSSOM** — deprecated `CSSRule.type` checks
- **Popout-window safety** — `activeDocument` vs `window.` timers vs `.instanceOf()`, with the exact bot wording for each
- **TypeScript and JavaScript** — unsafe member access, arguments and assignments, `strictBindCallApply`, `no-misused-promises`, unnecessary assertions, `no-control-regex`
- **manifest.json / dependencies / release workflow** — `minAppVersion` API gating, direct and transitive dependency advisories including [`semver`](https://github.com/advisories/GHSA-rfgr-cjwv-66j6), build-provenance attestation

## Install

```bash
# Claude Code (user-level skills)
git clone https://github.com/tcyeee/obsidian-plugin-lint ~/.claude/skills/obsidian-plugin-lint
```

Or copy the folder into any agent's skills directory — the skill is the single `SKILL.md`.

## Use

Invoke it explicitly:

```
/obsidian-plugin-lint
```

…or just describe the task. The skill auto-triggers on phrases like `lint`, `检查代码`, `check styles`, or when you paste an Obsidian submission-bot warning such as *"Avoid !important"*, *"Use the full 6-digit hex format"*, or *"Unexpected duplicate"*.

## Report format

Findings are grouped under **Behavior**, **Source code** and **Dependencies**. Pass entries omit the fix. Dependency warnings include the resolved version, dependency path and advisory link.

```
[FILE:LINE]  <full offending line>
  Rule:  <Warning | Recommendation | Pass> — <rule name>
  Fix:   <what to change>
```

Intentional exceptions are marked `[KEPT: reason]`.

## License

[MIT](./LICENSE)
