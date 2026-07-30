# One process → many: what silently breaks at the cutover

Read this **before** flipping a game server from one process to N (workers, shards, replicas, autoscaled instances), not after the first duplicate. Every failure below was found in live traffic by a player, not by a test — that is the defining property of this class: the code compiles, the tests pass, each process behaves correctly *in isolation*, and the defect only exists in the arithmetic between them.

The reason it hurts so much more than an ordinary bug class: for however long the game ran as one process, **"there is exactly one of me" was a true statement**, so nobody ever wrote it down. It is load-bearing in dozens of places and documented in none.

## The cutover gate — run this before the flag flip

Enumerate, in writing, every place the code assumes singularity. This is doctrine 2 (enumerate before you build) pointed at a specific question, and it is a **fan-out audit, repeated** — one pass finds the obvious half. The owner's own framing when he ran it: *"I've audited several times and a boss bug still blew up — there will be others. Split it by area, investigate each, then re-verify the report against the code."* Do it by area (spawning, scheduling, currency, sessions, chat/social, aggregation, admin), and re-run it after each batch of fixes, because fixes in this class create new asymmetries.

Four questions per area:

1. **What exists globally exactly N times?** (one world boss, one daily reset, one leader, one queue) — who enforces the count now?
2. **What lives only in this process's memory?** — who can read it from another process?
3. **Which loops run on every process?** — which of them are supposed to?
4. **What crosses a process boundary?** (player handoff, HTTP hitting a different process than the realtime session, admin commands) — what state has to move with it?

## The invariants

- **A global cap becomes a per-process cap.** A spawn limited to "one alive in the world" becomes one *per worker* the instant the loop runs everywhere — the population multiplies by K and the symptom reads as a content bug ("there are three of them again"). Separate the **admission decision** (global, leader-only, made against a fresh all-node view) from the **execution** (delegated to the owning process). And check the other direction: cap enforcement usually ships the shortfall path and forgets the excess path, or leaves the despawn as dead code with zero call sites, so overruns are permanent.
- **Creation paths and removal paths must be counted against each other.** The recurring shape of population bugs is asymmetry — three ways to create, one way to remove, and that one gated behind a condition that rarely holds. When a count is wrong, enumerate *both* sides in a table before touching anything; a fix that only adds a guard to one creator leaves the others firing.
- **Every periodic loop needs an explicit per-process / global split, and most need both halves.** A scheduled job usually does two different things: per-node in-memory refresh (every node must run it, for its own sessions) and a global DB mutation (exactly once). Wrapping the whole job in `if not leader: return` starves the non-leader nodes' sessions; removing the gate entirely applies the non-idempotent DB half K times. Split the job into two passes and gate only the second.
- **In-memory state is process-local, and cross-process reads fail silently.** Anything cached in a process — session objects, echo/ack maps, counters, computed stats — is invisible to a request landing elsewhere. The failure is not an error; it is a `None`, a zero, an empty list, a no-op write. Aggregations read as "nobody is online", one-shot acknowledgements vanish, an HTTP mutation "succeeds" and changes nothing because the authoritative session lives on another process. Either publish through the bus/shared store, or delegate the request to the owning process — never let the not-local case fall through.
- **Persist true state before the handoff, and re-push it after.** When a player moves between processes, the source's live state (health, inventory deltas, session flags) must be written before the redirect, and the destination must have a real fallback for a cache miss — never a default like "full health", which presents as a *display* bug and gets chased on the client for days. Assume every handoff can lose the cache and make the miss path correct.
- **Rekeying a session must move every parallel keyed index** (the same rule as in `economy-invariants.md`, but the cutover is what multiplies its cost — a missed index is now permanent desync across processes). New keyed structure → add it to the rekey function in the same commit.
- **The env flag's absence must mean 100% of the old behavior**, verified by running the old path after the code lands and before the flip. Cutover order that worked in production: ship the client that tolerates both worlds first (feature dark) → deploy the server code with the flag off and confirm behavior is byte-identical → flip on a test instance and play it → flip live on an explicit owner go, with the flag-off rollback rehearsed.
- **Observability assumptions break too**, and they break your ability to diagnose everything above: grep **all** processes before concluding an event didn't happen, give each process its own log file, and let exactly one designated process emit system-wide alerts (otherwise one CPU spike pages you K times and reads as K incidents). Details in `references/deploy-and-compat.md`.

## After the cutover, suspect it first

For weeks afterward, any report of the form "this used to work" deserves the cutover as the first hypothesis, including bugs that look purely client-side. Real examples from one campaign: a tutorial that started loading the wrong map, a client crash while switching menus, an item counter that jumped, a boss that respawned twice — four different-looking bugs, one root cause each in the process split. Note the date of the cutover in the project's lesson file and use it as a `git log` boundary when a regression's origin is unclear.
