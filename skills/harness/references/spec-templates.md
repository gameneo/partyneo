# Spec handoff — rules and templates

## Contract layout (per project)

```
harness/                   # or codex/ etc. — any name; keep one per project
  START.md                 # worker-facing: project one-pager + how to work here
  RULES.md                 # worker-facing: boundaries + project absolute rules
  templates/               # IMPL_SPEC / FIX_SPEC / INVESTIGATE_SPEC / SELF_CHECK
  sessions/{SID}/          # SID = {YYYYMMDD}_{short-slug}; exactly ONE spec per session
```

All main↔worker communication goes through `sessions/{SID}/` documents — never through chat, memory, or shared context. The worker reads START/RULES + its one spec; it writes `SELF_CHECK.md` and stops.

## Spec rules (you write the spec)

- **Exactly one spec per session folder**: feature → `IMPL_SPEC.md`, agreed bug fix → `FIX_SPEC.md`, independent investigation → `INVESTIGATE_SPEC.md`.
- **Self-contained**: the worker must be able to do the job with zero access to your session notes, memories, or planning docs. If the spec needs context, the context goes *in the spec*.
- **Encoding armor (Windows-proven)**: write worker-facing docs in **English**, first line ASCII, via a UTF-8-writing tool. BOM-less UTF-8 Korean gets misread as CP949 by naive readers on the worker side — mojibake in, garbage out. Non-ASCII UI strings live in a **string table you pre-populate**, with the spec constraint "non-ASCII literals only from the string table".
- **Deterministic kernels are yours, not the worker's**: game-judgment logic that must agree across implementations (rule engines, scoring, economy math) you write yourself on every side, prove with **cross-fixtures** (identical input → identical output, fixture files in the repo), and hand off marked "DO NOT MODIFY — wiring only". The worker builds renderers/API plumbing around it; Done Criteria include re-running the fixtures.
- **Explicit file allowlist**: default = source files only. Engine assets (scenes, prefabs, metas) are editable only when the spec names the exact files.

## Templates (drop into `harness/templates/`, adapt per project)

**IMPL_SPEC skeleton**
- Read First (RULES.md)
- Goal / Non-goals
- Exact files to create-or-edit (allowlist)
- Design decided (data shapes, endpoints, naming — **no open choices**)
- String-table keys pre-added
- Done Criteria (static checks + fixture re-runs)
- Out of scope (git, deploy, network, runtime)

**FIX_SPEC skeleton** — same shape, plus: the agreed root cause stated as settled ("no re-litigating the diagnosis"), the reproduction, and the regression check that proves the fix.

**INVESTIGATE_SPEC skeleton** — symptoms + reproduction only, **your hypothesis deliberately withheld**. Asks for: findings with confidence levels (strong/medium/weak) + file:line evidence, and an explicit "stop, do not implement" instruction.

**SELF_CHECK skeleton**
- Per-spec-item status
- Spec-vs-code mismatches found & how handled
- Contract table (server↔client keys · types · paths) when both sides were touched
- Rule-compliance checklist
- Risks
- "Runtime verification required" list
