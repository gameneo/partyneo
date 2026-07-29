# Economy, persistence, scheduling, accounts — the invariants

Every rule below was paid for in live operation. These are not style preferences; each one names a real way player money or progress was destroyed.

## The money rules

- **One grant path per reward.** Broadcast/display code never grants; the moment two paths can pay the same event, you have a duplication bug (live incident: kill-event broadcast and reward-distribution both paid → double currency, duplicated drops).
- **Ledger + balance in one transaction**, ledger append-only, with an idempotency key (account, reference, reason) — and a **composite index matching exactly that dedup query** (a single-column index full-scans a ledger with millions of rows; build big indexes `CONCURRENTLY` or you stop the live DB).
- **State transitions use CAS**: `UPDATE ... WHERE value = old_value` + RETURNING, queue exactly one delta per real transition. Blind overwrites + fire-and-forget deltas re-applied on retries destroyed player currency live.
- **Sanitize negatives at every read entry point** (`max(0, v)`) — one negative currency value poisons every calculation downstream.
- **`ON CONFLICT DO NOTHING` ordering trap**: if a zero-value row claims the idempotency key first, the real grant is blocked forever — guard empty-pool cases before insert.
- **Persistent keys are always real account ids.** Runtime/synthetic ids are fine in memory and broadcasts, never in DB/push/ledger writes (synthetic-id leaks silently drop rows).
- **Respect session ownership** (realtime/session-authoritative games). If an HTTP mutation touches an in-memory authoritative session owned by another process/shard, delegate to the owner — writing the DB underneath gets overwritten by its stale flush. On handoffs, persist the source's true state *before* redirecting the client.
- **One-shot backfills/migrations**: run only after the code fix is live (restarted, not just copied), grant+ledger+idempotency key in one transaction, target set explicitly bounded, marked never-re-runnable.

## Schedulers, time, sessions

- **Daily jobs: short poll (60–90s) against wall-clock targets with an idempotency guard.** A `sleep(24h)` loop drifts later every day on monotonic clocks (live incident: midnight settlement 20+ min late).
- Reconnect/grace timeouts are **named standard constants** — no ad-hoc 90/120s values scattered around.
- **Rekeying a session id must move every parallel keyed index** (realtime games). One missed map = permanent desync; the fingerprint is a periodic orphan-sweep log line. New keyed structure → add it to the rekey function in the same commit.

## Accounts & auth

- **Guests-first**: a device-bound guest account with a real server id from the first session; **linking** (OAuth / store account) upgrades that account in place — never create a second account on link (orphaned guest progress is a classic CS disaster). Design and test the collision case explicitly: guest progress + already-linked account on the same credential → an owner-approved merge/choice rule, not an accident.
- Sessions: short-lived tokens with server-side revocation; one canonical account id in every table (persistent keys are real account ids — same doctrine as above).
- **Account deletion is a launch requirement, not a feature**: stores and privacy law require it. Erase/anonymize personal data while keeping ledger integrity (anonymize the account, never break referential money records) — coordinate with the legal member's register.

## Managed backends (BaaS) — same invariants, mapped

Firebase / Supabase / PlayFab and kin count as "the server"; the principles are stack-agnostic, only where they live changes. Server-authoritative = outcomes resolve in Cloud/Edge Functions (CloudScript etc.), **never** client-SDK writes straight into authoritative state. Rejection gates = security rules **plus** function-side validation — rules alone are access control, not game logic. Ledger + idempotency = the same tables/collections with a unique key on the transaction id (use the platform's transaction/batched-write API). Live switches = Remote Config / DB flags. What needs a platform substitute: staged rollouts and health-gated restarts. Managed fits sessionless/turn-based games well; a realtime authoritative simulation still wants a real server process.
