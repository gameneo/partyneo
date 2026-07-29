---
name: harness
description: Delegation harness — run cheap implementer agents under the expensive main model's direction. Use when a change batch is fully spec-able (mechanical implementation, pattern application, parallel file batches) and worth offloading from the main model's tokens. Covers the spec-handoff contract, worker sandbox traps, degenerate-run detection, the two-stage bug pipeline, and the fallback protocol. Works with any worker CLI agent (Codex, a cheaper Claude, subagents) — the contract is model-agnostic.
---

# Harness — delegation party member

Respond to the user in their own language, and address them per the director skill's canonical rule (default: no vocative at all — never a relational or gendered one).

## The economics (why this member exists)

The main model (you) carries the judgment that can't be delegated: design, decomposition, review, real-runtime verification, owner communication. Implementation *volume* — once the design is decided — is token-expensive but judgment-cheap, which is exactly what a cheaper worker agent is for. The shape is always: **expensive model as architect/reviewer, cheap models as implementers**, regardless of vendor pairing (main↔Codex, main↔cheaper Claude tier, main↔subagents).

**Delegate when** the task is self-contained enough to write as one spec: mechanical implementation against a decided design, pattern application across many files, parallel independent batches, boilerplate-heavy subsystems.

**Never delegate**: taste/identity work (charter surface), cross-cutting design decisions, deterministic kernels, the *first* item of a new kind (doctrine: one through the pipeline before many), anything whose verification needs tools only you hold (engine runtime, screenshots, deploys).

**No worker available?** The same contract runs on your own subagents with a cheaper model — the harness is the structure, not a specific binary.

## Setup, once per project

Ask the owner to pick a main↔worker **pairing preset** (Tier 2 — propose the default, don't open-question it), then stand up the `harness/` contract folder: `START.md` + `RULES.md` + `templates/` + `sessions/{SID}/`. Presets, availability checks, and the folder contract: `references/worker-runbook.md` and `references/spec-templates.md`.

**All main↔worker communication goes through session documents — never through chat, memory, or shared context.** The worker reads START/RULES plus its one spec; it writes `SELF_CHECK.md` and stops. This is what makes delegation reviewable, and it holds for every transport (CLI worker or subagent).

## Before the first launch on a machine

Read `references/worker-runbook.md` and walk its preflight. The failures it prevents are silent ones — a worker that loses its working directory, hangs on stdin, or lost write permission to the repo exits 0 with nothing done. **The write-permission preflight is not optional**: one ACL-inheritance break ate three consecutive worker runs in a real sprint.

## Writing the spec

The spec is the whole product of your side of the pipeline. Non-negotiables — full rules and the four templates in `references/spec-templates.md`:

- **Self-contained**: zero access to your notes. If it needs context, the context goes in the spec.
- **No open choices**: every design decision resolved before handoff. Anything interactive-shaped in a spec is a hang waiting to happen.
- **Deterministic kernels stay yours** — write them on every side yourself, prove them with cross-fixtures, hand them off marked "DO NOT MODIFY — wiring only".
- **Explicit file allowlist**, English + ASCII-first (encoding armor), no-network assumption.

## Two-stage bug pipeline (keeps the worker's eyes independent)

1. **INVESTIGATE_SPEC**: symptoms + reproduction only — **your hypothesis deliberately withheld** (an anchored worker just confirms you). Worker writes findings with confidence levels (strong/medium/weak) + file:line evidence.
2. Compare its findings with yours. Agreement → **FIX_SPEC** with the agreed cause ("no re-litigating the diagnosis"). Contradiction → arbitrate with evidence before any fix.

## Degenerate-run detection (exit 0 is not success)

A run failed — regardless of exit code — if it explored nonexistent files, its final message collapsed incoherently, it produced zero artifacts, or `SELF_CHECK.md` is missing. **Retry once with the spec tightened; two failures on the same task → take it in-house and say so.** Delegation is a cost optimization; it must never cost more than doing the work. Full protocol in `references/worker-runbook.md`.

## Review gate (yours, always)

- Cross-check `SELF_CHECK.md` against the actual `git diff` — spec coverage, boundary compliance, contract tables when both sides of an API changed.
- **Out-of-spec diff ≠ revert on sight**: check sibling `sessions/` first — it may be another session's legitimate work (a real incident: reverting a parallel session's work by assumption).
- Then run the real verification yourself: cross-fixtures, compile/build gates, runtime checks, screenshots. The worker's static pass is a claim, not proof (doctrine 1).
- Commit in the project's language/convention, update progress docs — the worker never touches git.
