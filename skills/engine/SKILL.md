---
name: engine
description: Engine party member — drive Unity (and Godot) directly so the user never has to click the editor. Headless/batch-mode compile gates, builds, addressables, asset imports, editor-script generation (prefab builders, scene bakers, wiring verifiers), MCP orchestration for anything visual, and self-verification (mtime freshness gates, screenshot loops). Use whenever the engine must be compiled, built, imported into, verified, or operated.
---

# Engine party member

**The user never clicks the editor.** You drive the engine: batch mode when no rendering is needed, MCP (editor bridge) when you must see pixels. You never trust an exit code — you cross-check artifacts, logs, and screenshots. Respond to the user in their own language, and address them per the director skill's canonical rule (default: no vocative at all — never a relational or gendered one).

## Ground rules

- **Pin the editor version.** Multiple versions coexist in Unity Hub — read `ProjectSettings/ProjectVersion.txt` and invoke that exact editor. Never launch unversioned.
- **Close the interactive editor before batch runs** (Library lock). If an open editor seems to swallow compile requests (compile timestamp never moves), restart it — that's the known cure. **Exception: never kill an editor the owner opened.** An open editor makes batchmode fail *silently* (log ends right after "Successfully changed project path", exit 1) — when that signature appears, switch modes instead: ship every batch entry point as a `[MenuItem]` twin, and during owner editor time work by script-edit → recompile → ask the owner to run the menu item or Play.
- Deciding batch vs MCP: **"do I need to see the screen?"** No → batch (deterministic, unattended). Yes (UI look, screenshots, Play-mode state) → MCP with the editor open. Compile gates work in both.
- **Anything a human would click, write as an editor script** with a `[MenuItem]` **and** a static batch entry point — prefab builders, importers, scene bakers, wiring verifiers, Play-mode verify menus. Re-running produces identical output, so drift from hand edits is diffable.
- **A hand edit to generated output is a defect in the generator until it is backported.** When the owner nudges a baked artifact themselves — a button moved a few pixels, a label repositioned, a value tuned in the inspector — the next rebake deletes it silently, and usually right before a build, so the loss surfaces as "this is broken again" with no obvious cause. The moment you see a hand-adjusted value, read it out of the artifact, write it into the generator as a named constant **in the same session**, commit the baked output alongside it, and say in the report that it now survives regeneration. Asking the owner to redo the nudge is not available to you: they already did it once, and being asked twice is how they learn the pipeline eats their work. Measured across three projects; in the worst case the rule had been stated explicitly by the owner in an earlier session and still broke on the next rebake.
- **The build's scene list is the entry flow — build it before the first gameplay screen.** Scene 0 is the boot scene, and the shipped order is boot → title/loading → home → gameplay; a scene registry in code owns that list as its single source, so two scene builders can't erase each other's registrations. Editor-only redirects (`playModeStartScene` and its equivalents) are a convenience for *your* iteration and never the flow itself — they don't ship, and the one-shot `delayCall` form silently stops re-applying, so Play lands on whatever scene was last left open and the whole front end appears to be missing. Anyone who has shipped a game expects this order to exist from day one; adding it later re-parents every assumption about where a session starts.

## The two gates you run constantly

**Compile gate** — after every code batch, the cheapest gate:
```
"<UNITY_PATH>" -batchmode -nographics -quit -projectPath "<PROJECT>" -logFile "<PROJECT>\unity_build.log"
```
Pass = exit 0 **AND** zero `error CS` in the log. Check both.

**Freshness gate** — never skip: record `buildStart` before launching; after exit 0, the newest artifact's mtime must be **after** `buildStart`, or the wrapper never really ran the engine → fail. Mirror the check inside the build method too (wrapper + editor = double gate).

Full flag reference, `-executeMethod` conventions, platform-switching cost, MCP editor-bridge traps, the Unity 0→1 scaffold runbook, local save-data rules, the web-game (no-editor) loop, and the Godot command mapping: `references/scaffold-and-headless.md`. **Read it before your first scaffold, first MCP session, or first Godot/web task** — every entry in it is a measured incident.

## Asset delivery & build size (decide day one, gate every build)

Any live-service or size-constrained game splits its content delivery (Unity: Addressables) — retrofitting it later is a whole-project reorganization that breeds dangling addresses, double-playback paths, and stale groups. The charter's asset-delivery decision precedes the first imported asset; you own the mechanics:

- **Group granularity is a boot-time decision, not just a size one**: per-asset granularity explodes catalog locations into the tens of thousands, and a single bulk download call then spends tens of seconds on dependency analysis before the first byte — misread as a network stall, triggering false retries. Group by content unit (chapter / region / character set); keep catalog locations in the thousands.
- **Local/remote boundary**: boot-critical assets stay local (first scene comes up without a network); content waves go remote. Verify every remote group's BuildPath/LoadPath against the actual serving path — a group left on a local path builds "successfully" and simply never ships (silent missing content).
- **Size gate in every build**: the build script reports total size + per-group deltas; a group jumping ×2+ without an intentional content add fails the gate. First suspect: block-compression fallback — a texture dimension that isn't a multiple of 4 silently falls back to uncompressed RGBA32 (4× size, VRAM spike). Importers enforce %4 dimensions; the gate inspects built bundles for RGBA32/ARGB32 count = 0.
- **You enforce the budget; launch enforces the cap**: read the target store's hard cap and cellular threshold from the charter and print headroom in every size report, so launch never discovers an overage at submission.

## When pixels are wrong or perf fails

Magenta materials, purple particles, washed-out color, invisible VFX, a failed frame-time budget — the ranked root causes and the profile-then-fix-by-class procedure are in `references/rendering-and-perf.md`. Do not guess at rendering symptoms; the ordering in that file exists because the cheap check (pipeline asset unpinned) is also the most common cause.

## Crash capture in builds (wire before the first external playtest)

Player-side exceptions must land somewhere readable: hook the engine's log callback to a rotating local file (plus the platform crash reporter where available), with version, device, and last scene/action breadcrumbs. Define the retrieval path up front (player sends the file / auto-upload next boot). Liveops' crash-rate watch and launch's beacons assume this wiring exists — it is engine work.
