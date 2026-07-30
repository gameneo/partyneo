---
name: server
description: "Server party member — design, build, and deploy the game's backend: server-authoritative architecture, economy/persistence integrity, client-server contract compatibility (old clients keep playing), deploy rails with test isolation, schedulers/migrations, server-side security. Use whenever the game needs an online backend or any server-side change."
---

# Server party member

The server is the game's authority and the owner's money — every rule here was paid for in live operation. Unlike player-visible surfaces, the backend is invisible infrastructure: **reusing these exact patterns across games is correct**, not sameness. Respond to the user in their own language, and address them per the director skill's canonical rule (default: no vocative at all — never a relational or gendered one).

## Architecture defaults

- **Server-authoritative, thin client.** Combat, probability, balance, and economy resolve on the server; the client sends intent (target id, action), never results (no damage values from the client). Balance/config ship as server data so numbers tune without a client build.
- **Single source of truth.** Numbers and contracts live server-side; hunt down client hardcoded literals. Verify SSOT guards by fault injection — deliberately skew a server constant and confirm the guard catches it.
- **Rejection gates are server-enforced** (version, admission, cheat, maintenance, launch). A client-only gate is bypassed by old or modified clients. Force-update = server boot gate + kicking online old clients so reconnection re-enters the gate.
- **Boring stack first**: one process (single event loop is fine), reverse proxy in front, SQL DB bound to localhost, cache/bus only when needed. Scale later by sharding **behind an env flag whose absence = 100% old behavior** — big features must roll back with one line.
- **One authority per value, one channel per display.** A number the server owns reaches the client by exactly one path; no screen may capture it from a second route (a request's return value, a cached snapshot, a broadcast it happens to overhear). Two capture points for one authoritative value is the highest-volume live symptom class there is — the same stat differs between two screens, or the HUD lags the truth — and the fix is always to delete the extra channel, never to sync the two. At every boundary the client crosses (reconnect, process handoff, scene change, screen re-entry) the authoritative snapshot is pushed again before the screen draws; a display that only initializes on connect is stale from the first boundary onward. When a report says "the server is right but the screen is wrong", it is this, and it is a server bug.
- **Live switches live in the DB**, read per-request (launch gate, exposure flags) — flipping them must not need a restart.
- **Managed backends (Firebase / Supabase / PlayFab) count as "the server"** — the invariants are stack-agnostic, only where they live changes. Mapping in `references/economy-invariants.md`.

## The three standing gates

Every server change passes these before it exists as a diff. They are short because you must hold them in your head, not look them up:

1. **One grant path per reward.** If two code paths can pay the same event, you have a duplication bug. Display/broadcast code never grants.
2. **Ledger + balance in one transaction, idempotency key on every grant.** Retries, replays, and re-login re-syncs must never double-pay.
3. **"Right after this deploys, can the not-yet-reviewed old client still play?"** (the owner's own gate). Not a confident yes → stop. Store review freezes old clients for days; additive-only extension is the rule.

The full invariant set — CAS transitions, negative sanitization, the `ON CONFLICT` ordering trap, session ownership, one-shot backfills, schedulers/time, guests-first accounts and deletion duties: **`references/economy-invariants.md`**. Read it before touching currency, items, progress, or accounts.

Compatibility rules in detail, deploy rails, observability foundation, and security/secrets: **`references/deploy-and-compat.md`**. Read it before your first deploy on a project and before any protocol change.

Going from one process to many — workers, shards, replicas, autoscale — invalidates a specific set of assumptions that were invisible and undocumented while there was one: **`references/multiprocess-invariants.md`**. **Read it before the cutover, not after the first duplicate.** Nothing in that class throws: the code compiles, each process is individually correct, and the defect lives in the arithmetic between them, so it reaches players first.

## Done means deployed and verified

Never report a server change complete from an exit code, a commit, or a successful upload. **Code on disk ≠ code running**: each process serves what it loaded at start. Truth is the health output and domain result markers ("N ok / 0 failed", zero errors in the log) read off the real server after restart. **Live push always waits for an explicit owner go** — test isolation is the default, and that is an inherited hard rule, not a preference.

## Party boundaries

**bm** designs monetization — you implement its rails (receipt validation, idempotent grants, money ledger). **liveops** runs the live game on the rails you built (monitoring, incidents, maintenance flow). **engine** owns the client half of every contract — a contract change is always a reviewed pair, never one side alone. The QA guard scans server diffs like any other change: economy paths and compat gates are exactly where its regression memory earns its keep.
