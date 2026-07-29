# Worker runbook — invocation traps, boundaries, degenerate runs

Everything below is a measured incident from real delegation sprints. Read this before your first worker launch on a machine.

## Pairing presets (owner picks once, at harness setup — Tier 2)

The pipeline is main↔worker; the owner chooses which models fill the two seats. Present these presets **in this recommended order**, propose #1 as the default, and fall back down the list based on what's actually installed/available on the machine. Record the chosen pairing in `harness/RULES.md` (header line) and `.fullparty/progress.md`.

1. **Claude Fable (main) ↔ Codex 5.6 sol (worker)** — recommended default. Strongest design/review seat + a cross-vendor worker: different vendor = different blind spots, which makes the two-stage bug pipeline's independent investigation genuinely independent. Runs over the CLI invocation runbook below.
2. **Claude Fable (main) ↔ Claude Opus (worker)** — same-vendor pairing when Codex isn't installed (or its quota is exhausted). The worker runs as an in-harness subagent with a model override — no CLI wiring, no sandbox/ACL traps, shared tooling. The spec contract still applies verbatim (specs + SELF_CHECK, not chat): the discipline is what makes delegation reviewable, regardless of transport.
3. **Claude Opus (main) ↔ Claude Opus (worker)** — when the top tier isn't available or the budget calls for it. All-Claude, subagent transport, same contract.
4. **Codex 5.6 sol (main) ↔ Codex 5.6 sol (worker)** — for all-OpenAI setups (the user's main agent *is* Codex). The same contract documents drive it; the invocation runbook applies to the worker side.

Availability check before proposing: is the Codex CLI installed and current? which model tiers does the user's agent host expose? If the picked preset's worker turns out unavailable mid-campaign, offer the next preset down rather than silently degrading. Model names shift with generations — keep the *structure* (strongest-reasoning tier in the main seat, cheap/fast tier in the worker seat) and map current equivalents into these four shapes.

## Invocation runbook (CLI workers)

- **Pin the working directory twice**: `cd` to the repo root before launching **and** pass the CLI's `--cd <repo-root>` (or equivalent) **and** state the absolute repo root in the prompt. Background shells lose cwd mid-run → "workspace unavailable" no-op exits.
- **Close stdin** on non-interactive calls (`$null |` pipe / `< /dev/null`) — exec modes otherwise hang waiting for EOF ("Reading additional input from stdin...").
- **Write-permission preflight (before the FIRST handoff, and after any folder was moved into the repo)**: a same-volume move breaks ACL inheritance on Windows, and the worker's sandbox identity silently loses write access — this exact trap ate three consecutive worker runs in a real sprint. Probe: create+delete a file in each target dir *as the worker would*; on denial, `icacls <dir> /reset /t /q`. (The engine skill's scaffold runbook has the same rule from the other side.)
- **Know your binary**: PATH often holds a stale copy that can't parse current config (instant death on unknown keys like `service_tier`). Resolve the real binary from the tool's own config/app install; re-resolve after app updates.
- **Sandbox mode flags drift**: prefer the current sandbox flag (e.g. `--sandbox workspace-write`) over deprecated aliases (`--full-auto`). If the sandbox refuses its own patch tool ("refusing to run unsandboxed"), workers usually self-detour via direct file writes — fine; if it recurs, single-root config overrides are the next lever.
- **A worker mid-run may ask a question into the void** ("reply 'continue'") — exec mode can't answer. Anything interactive-shaped in the spec (missing dirs, ambiguous choices) must be resolved *before* launch: pre-create directories, pre-decide choices.
- **No-network assumption**: worker sandboxes block network. Pre-install dependencies yourself before handoff; never put `pip install`/`npm install` in a spec.
- Long runs go to the background; you keep working other tracks and pick up the completion notification.

## Worker boundaries (put these in the project RULES.md)

- Worker edits source + docs and runs **static checks only** (compile checks, linters that work offline). Forbidden, no exceptions: engine/editor launch, servers, DB, browsers, network, deploys, git operations, E2E.
- Runtime verification belongs to the main model — SELF_CHECK ends with "runtime verification required" where applicable, and the worker stops there.
- Out-of-repo folders: read-only pattern reference at most; never modify.
- If a worker's investigation contradicts your analysis: it collects evidence and stops for arbitration — it never silently implements a different fix.

## Degenerate-run detection (exit 0 is not success)

Treat a run as **failed regardless of exit code** when any of: (a) it explored nonexistent file names, (b) the final message shows sentence collapse / incoherence, (c) zero artifacts were produced, (d) `SELF_CHECK.md` is missing.

Protocol: **retry once with the spec tightened** (usually: exact paths nailed down — vague paths are the top degenerate-run cause). **Two failures on the same task → stop delegating and implement it yourself.** Announce the fallback ("worker blocked twice on X, taking it in-house"), log the cause in lessons, and don't sunk-cost a third run. Delegation is a cost optimization; it must never cost more than doing the work.
