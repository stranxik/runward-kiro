# runward-gate — Kiro Power

The [runward](https://github.com/stranxik/runward) deterministic, zero-LLM conformance gate,
as a Kiro Power. It surfaces `runward check --strict` in your Kiro workspace.

This is a thin distribution repo: `POWER.md` lives at its root because Kiro's "Import Power
from GitHub" requires it there (no subdirectory option). The gate, the rules, the docs and
every other harness packaging live in the main repo,
[stranxik/runward](https://github.com/stranxik/runward); the files here mirror
`packaging/kiro/` and are kept in sync automatically.

## Install

In Kiro: **Add Custom Power → Import power from GitHub**, then paste this repository URL:

```
https://github.com/stranxik/runward-kiro
```

Then, in a project you trust, scaffold a mission if you don't have one, and copy the hook:

```sh
npx runward init                    # or: npx runward init --example
cp hooks/runward-gate.kiro.hook .kiro/hooks/
```

## Honest gate tier in Kiro: per-tool, not end-of-turn

In the Kiro **IDE**, `Stop` / on-save events **cannot block** — only `PreToolUse` /
pre-task-execution can. So the packaged hook uses `PreToolUse`: a **soft, per-tool** gate,
not a clean end-of-turn one. For an un-bypassable gate, rely on **CI** — the
[runward gate GitHub Action](https://github.com/marketplace/actions/runward-gate) as a
required status check blocks the *merge*. Full, honestly-tiered channel map:
[docs/distribution.md](https://github.com/stranxik/runward/blob/main/docs/distribution.md).

## Not a runtime, not privileged

runward installs nothing on its own; you import the Power and copy the hook. This is one
packaging among several (Claude Code, Gemini, Codex, Copilot, Cursor, the GitHub Action) —
none privileged. Kiro also reads `AGENTS.md` natively, and `runward init --tools kiro`
mirrors the phase skills as `.kiro/steering/` files.

MIT © Thibault Souris. Source of truth: [stranxik/runward](https://github.com/stranxik/runward).
