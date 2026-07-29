# Scaffold, headless operation, MCP, Godot — the trap runbooks

Read the section you're actually in; each entry is a measured incident from a real campaign, not theory.

## Unity 0→1 project scaffold

Every one of these cost real trial-and-error in a live greenfield sprint; walk the list instead of rediscovering it:

1. **`-createProject` fails under a repo root containing dot-folders** (`.git`, `.fullparty`) — the failure is unexplained, and `-logFile` separately rejects any path inside a dot-folder (".fullparty is not a valid directory name"). Create the project in a clean path *outside* the repo (e.g. `~/proj_client_tmp`), verify `ProjectSettings/ProjectVersion.txt` exists, then move it into place (`client/`).
2. **After moving the project into the repo (Windows), reset ACL inheritance**: a same-volume `Move-Item` carries the source ACL with inheritance broken, and every downstream sandboxed tool (delegated coding agents, restricted shells) gets mysterious write-denials. `icacls <dir> /reset /t /q` immediately after the move — make it part of the move, not a later fix. (The harness skill's worker runbook hits this same trap from the other side.)
3. **`Unity.exe` is a GUI-subsystem app**: `& unity.exe ...` returns instantly with an empty exit code. Launch with `Start-Process -Wait -PassThru`, and judge success by a marker your editor script prints to the log (`PROJ_SETUP_OK`) — never by `$LASTEXITCODE` alone.
4. **Install packages in two batch passes**: pass 1 = a package-adding editor script with **zero references to the package** (`UnityEditor.PackageManager.Client.Add("com.unity.render-pipelines.universal")` + completion polling — let Unity resolve the version matching the editor; don't hand-edit `manifest.json` versions); pass 2 = the configuration script that *uses* the package's types. One combined script can't compile before the package exists — the batch deadlocks on its own compile error.
5. **First-import self-healing errors**: transient PackageCache shadergraph GUID `CS0246` errors on the very first import recover on recompile. If the log has no "Scripts have compiler errors" and your `executeMethod` actually ran, proceed; don't chase them.
6. **Tell the owner the Hub path proactively**: when they first open the project, the folder to add in Unity Hub is the one containing `Assets/` + `ProjectSettings/` (e.g. `client/`), not the repo root. Say it before they ask.
7. **First-boot budget**: the first editor boot imports for minutes — run it in the background with a completion marker and do other scaffold work meanwhile; don't diagnose a "hang" before the first import has finished.

## Headless repertoire (Unity) — full flags

**Compile gate** (after every code batch — the cheapest gate):
```
"<UNITY_PATH>" -batchmode -nographics -quit -projectPath "<PROJECT>" -logFile "<PROJECT>\unity_build.log"
```
Pass = exit 0 **AND** zero `error CS` occurrences in the log — check BOTH, with your platform's shell:
bash `grep -c "error CS" unity_build.log` · PowerShell `(Select-String -Path unity_build.log -Pattern "error CS").Count`

**Build / addressables / import** via `-executeMethod Class.StaticMethod`, plus:
- `-buildTarget Win64|Android` **always** (batch `SwitchActiveBuildTarget` is unreliable; addressables build against the active target).
- Launch with `Start-Process -Wait` (PowerShell `&` doesn't wait for GUI apps → false "build done").
- Give Unity its own `-logFile`, separate from any wrapper log (shared handles collide); copy after exit.
- Inside `executeMethod`, fail loudly: `if (Application.isBatchMode) EditorApplication.Exit(1);` — otherwise exit codes lie.
- Chain multiple steps in one session with distinct exit codes per stage (e.g. prefabs=3, bundles=2).

**Freshness gate (never skip):** record `buildStart` before launching; after exit 0, the newest artifact's mtime must be **after** `buildStart` — otherwise the wrapper never really ran Unity → fail. Mirror the same check inside the build method (exe/output/catalog timestamps). Wrapper + editor = double gate.

Multi-platform switching cost: keep `Library` as an NTFS junction and swap platform-specific backups by rename, tracked with a `.platform_marker` file — avoids the reimport storm on Win↔Android flips.

**Host-shell traps (Windows PowerShell 5.1 — the default shell on most owner machines).** These bite every party member, not just engine work:
- `&` on a GUI-subsystem exe returns instantly with an empty exit code (above) — `Start-Process -Wait -PassThru`.
- **Double quotes inside a here-string reach native exes split.** `git commit -m @'...'@` whose message contains `"` arrives as multiple arguments and dies on a pathspec error. Use a quote style the shell won't re-tokenize (corner brackets, or no quotes) in commit messages and other native-exe arguments.
- **`ConvertTo-Json` unrolls single-element nested arrays**: `@(@("B",@(4,4)))` will not serialize as `[["B",[4,4]]]`. Write API test bodies as JSON string literals instead of building them from PowerShell collections.

## MCP notes (editor bridge)

- `execute_code` may be broken (mono path-length bug) — don't fight it. Runtime checks = resident verify-menu utilities + line-by-line `Debug.Log` + `read_console` (multiline logs return only the first line — split them).
- **Overlay UI screenshots: never capture via camera render** (`include_image`/camera param = camera-only, HUD excluded). Use the async `ScreenCapture` path to a file, then Read the PNG.
- After adding new `.cs`/`.png`, refresh with `scope:all` (scripts-only refresh misses new files → phantom "type not found").
- Scene-generating menu items run in **edit mode only** (not during Play). If you toggle objects active for a capture, restore and save the scene after.
- Multiple editor instances: pin the target instance explicitly; other projects' instances are untouchable.
- Repeated Play verification consumes saves/seeds — run a `DebugReset()` first for determinism.

Standard screenshot verification sequence: refresh(all) → console clean → [edit mode] run baker/builder menu → set the tab/state to verify → Play → ScreenCapture → Read PNG → stop → restore state → save scene.

**Let asynchronous state settle before the shutter.** Any screen fed by a network/analysis backend renders a *pending* state until the reply lands, and driving it with scripted input queues those requests serially — the last one arrives seconds after the last input. A shot taken too early captures "calculating…" and reads as a missing feature, sending you to debug rendering that was never broken. Measure the real settle time on the heaviest sequence and wait past it (one measured loop went 6s → 20s after a 19-input burst); better, poll for the ready marker instead of sleeping.

## Editor script catalogue

Anything a human would click, write as an `Assets/Editor/` script with a `[MenuItem]` **and** a static batch entry point:
- **Prefab builders** — generate UI prefabs from code (pairs with the `ui` skill); re-running produces identical output, so drift from hand edits is diffable.
- **Importers** — force texture types/compression in code; **always force sprite mode Single** for sprites (silent Multiple import = invisible-sprite bug).
- **Scene bakers** — assemble scenes (spawns, props, tiling) from data tables; adding a monster = one tuple, not scene surgery.
- **Wiring verifiers** — enumerate catalog×assets (addresses exist, defs exist, folders exist) and cross-check client↔server contracts (ID lists in both codebases in the same order) by parsing the other side's source; `LogError("[WiringVerify] FAIL: ...")` then grep the log. Runs headless via `-executeMethod` — a QA gate with no build.
- **Verify menus** — Play-mode probes that click buttons (`onClick.Invoke()`), jump stages, inject seeds, round-trip the server, and log before/after state line by line. This is the standard way to verify runtime logic.

## Save data (local persistence — offline games)

Threat model first: any game with an online surface keeps its authoritative state server-side (server skill) — that stays the default. A local save is for genuinely offline games, and its enemies rank **corruption > version drift > cheating**:

- **Corruption**: atomic writes (write temp, then rename), two-slot rotation so the previous save survives a mid-write crash or power loss, checksum verified on load with automatic fallback to the older slot. Cloud-sync conflicts resolve by an explicit policy (progress marker / playtime — owner picks once).
- **Version drift**: every save carries a schema version from day one; migrations are explicit version-to-version steps, tested against saved fixtures kept from each shipped release. An unmigratable save is a lost player.
- **Cheating**: for pure offline progress, tampering is the player cheating themselves — checksum + light obfuscation is enough; never spend real engineering there. The hard line is money and social surfaces: **IAP entitlements and anything with real-money value never live only in a local save** (restore from platform receipt/entitlement APIs, or the server if one exists), and leaderboards / achievements / rewarded-ad payouts get server or platform validation the moment they exist.

## Web games (no editor to drive — same doctrine, different loop)

A browser game has no local editor: **"done" is deployment**, and the verification loop is deploy → headless-browser screenshot → fix (this replaces the compile gate + Play-mode screenshot pair). The freshness gate and wiring verifiers port unchanged — they are files-and-logs checks. Proven patterns from a live web campaign (details in the director's production doctrine, campaign D): classify every change as *kernel* (shared game-judgment logic — if it exists on both client and server, lock the two implementations with cross fixtures) vs *render-only* (safe to iterate freely); with N deploy tracks, verify no track overwrites another's artifacts (an SPA fallback returning 200 masks exactly this); to verify logged-in pages, mint a test session server-side and hand it to the headless browser — the secret never leaves the server.

## Godot mapping (no project history yet — apply the same doctrine)

`--headless --quit` = compile-ish gate (GDScript `--check-only`; C# via `dotnet build`) · `--headless --script res://tool.gd` = executeMethod · `--headless --import` = import pass · `--headless --export-release "<preset>" <out>` = build · `@tool` EditorScript = prefab/scene builders. The **mtime freshness gate and wiring verifiers port unchanged** — they're engine-agnostic files-and-logs checks. Screenshots still need a rendering session.
