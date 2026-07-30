# Backward compatibility, deploy rails, observability, security

## Client↔server contract & backward compatibility

The standing question before any protocol or data change (owner's own gate): **"right after this deploys, can the not-yet-reviewed old client still play?"** If the answer isn't a confident yes — stop.

- Store review freezes old clients for days. **Never ship a change that requires client+server deploying together**: opcode/integer-key maps, field renames or type changes, endpoint paths. Extend **additively only** (new keys, new message types) + capability negotiation per connection.
- **Hardcoded count couplings crash boots in both directions.** Where client constants mirror server data lengths, serve truncated data per client version (`?count=N` style) and make clients tolerant of extra entries.
- **Gate new content at every emission point** (gacha, craft, exchange, quests, boxes) by client version — otherwise old clients receive entities they can't render and items silently "disappear".
- Rate-limit throttles must **exempt control messages the client applies optimistically** (enter/leave etc.) — silently dropping them causes permanent desync; throttle real combat actions only.

## Deploy rails (build these before you need them)

- **Deploy script = import check → full test suite (fail = abort, server untouched) → health-gated rolling restart.** Ship changed tests together with changed runtime files, or the gate blocks with stale tests.
- **Code on disk ≠ code running.** Each process serves what it loaded at start; a partial upload that breaks the import graph is a mine that "runs fine until restart". Verify import after every upload; pick restart scope by change scope (cross-process protocol change → restart everything together; unsure → everything).
- **Stamp the build so "is this user on the new client?" is answerable from data, never argued.** Put version + short commit hash in the client's own log header and in every bug report the client uploads, and read that stamp before diagnosing. Without it, a report from a user who *has* patched is indistinguishable from one who hasn't, and the argument is unwinnable in both directions. Measured: hours burned insisting a reporter was on the old build while the reporter insisted they had updated — the uploaded logs carried no stamp, so nobody could settle it, and what broke first was the owner's patience, not the bug. Same discipline as the server half: a deploy is proven by a marker read back out of the running artifact, not by the timestamp of when you shipped it.
- **Done = deployed and verified on the real server.** Domain result markers ("N ok / 0 failed", zero errors in log), never exit codes; never infer deployment state from commit timestamps. No false "deploy complete" reports — check health output before announcing.
- **Test isolation**: cheat/wipe APIs exist only on test instances (IP-allowlisted); **live push always waits for an explicit owner go** (inherited hard rule). Wipe/ops scripts run in the venv — the system interpreter missing a driver "succeeds" with 0 rows.
- Graceful shutdown flushes all in-memory pending state (currency, progress, items) to DB. Back up whatever a deploy replaces — move, don't delete.
- **Load test before launch** (the launch member walks this gate): ramp concurrent sessions plus a day-one login storm against the test instance, race the heaviest endpoints, and record the capacity number and what breaks first.
- **Co-tenanting on a machine that already earns its keep**: a solo developer's second service usually lands on hardware already running a first one, and "the new feature failing must not affect the existing service" is only a contract if the code enforces it. The new feature's top-level coroutine/thread must not be able to throw outward — internal retry plus a logged give-up — because a shared scheduler (`asyncio.gather`, a common executor) propagates one task's exception into its siblings and takes the unrelated production loop down with it. Verify by making the new path fail on purpose and watching the incumbent keep serving.
- **External compute engines warm up once per machine** (game-AI engines like KataGo/Stockfish, local ML models): the first query may auto-tune/JIT for minutes on a new machine or GPU, then cache. Absorb it with a startup warmup query (server lifespan hook), give first-run integration tests generous timeouts (120s+), and put the warmup wait in the deploy runbook — otherwise the first real user eats it, and CI reads the tuning stall as a hang.

## Observability foundation (liveops runs on this)

- **One log file per process** — shared files lose lines on rotation. After scale-out, grep **all** workers before concluding "it didn't happen" (single-worker grep produced false not-present verdicts twice, live).
- System-wide alerts fire from one designated instance only (per-instance metrics from each); alert on sustained breach, not single spikes. Dashboards aggregate across all processes — partial polling reads as "players ≈ 0".

## Security & secrets

- DB binds localhost-only; admin APIs = header key + IP allowlist (double gate); all probability uses CSPRNG, never a seeded Mersenne Twister.
- **User secrets stay local and gitignored** — help the owner manage them (env files, key storage), verify nothing is publicly exposed, but disposition (rotate/delete) is the owner's call, never forced. Non-reissuable credentials (store signing keys) get an offline backup.
- For headless self-verification behind auth, **mint a test session server-side** and inject it — the secret never leaves the server; the real auth path stays human.
