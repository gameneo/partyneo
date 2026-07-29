# Rendering traps & performance diagnosis

Open this when pixels are wrong or a perf gate failed — not before.

## URP & rendering traps (Unity — from live 3D postmortems)

**Magenta = "shader missing" signal** (`Hidden/InternalErrorShader`). Ranked root causes, each with its own tell:

1. **Render pipeline asset unpinned** — `GraphicsSettings` Default Render Pipeline is None (Quality-only assignment is not enough) → *every* URP shader magenta. Check first, always.
2. **Build stripping of code-only shaders** — the editor always finds every shader; the build strips any shader no asset references, so `new Material(Shader.Find("Universal Render Pipeline/Lit"))` works in editor and returns null in builds. Defenses: avoid runtime `Shader.Find` (cache the shader from a Unity primitive's material, or clone a verified material asset); else a fallback chain (`URP/Lit → Sprites/Default → Unlit/Texture`) with a null guard, plus Always Included Shaders registration.
3. **Property-name mismatch** — URP uses `_BaseMap`/`_BaseColor`, built-in uses `_MainTex`/`_Color`. Shape renders but texture is missing → set **both** names when creating materials in code.
4. **Renderer/pass mismatch** — 2D Renderer reads only the `Universal2D` pass: 3D shaders on sprites (or particles under a 2D renderer) go purple. Match renderer type to content.
5. **Legacy particle shaders (BiRP)** — map `Particles/Additive|Alpha Blended|Standard Unlit → URP/Particles/Unlit` (`Standard Surface → Particles/Lit`), then restore transparency: `renderQueue 3000`, transparent surface keyword, original blend modes. **Skip shaders that ship their own URP support** (asset-pack ubershaders with scripted importers) — "fixing" them breaks them.

## 2.5D layering (sprites standing in a 3D-ish scene)

**`sortingOrder` outranks camera distance** — a sprite renderer does not fall behind something merely because it is farther away. Put a standing horizon/panorama backdrop on a *negative* order and every ground decal at order 0 will paint over it, erasing the entire distance in a shot that looks like the backdrop failed to load. Assign one order band up front and keep it in the charter's render notes: floor decals lowest, standing backdrop above them, standing actors above that (e.g. ≤6 / 7 / 10). A billboard aligned to the camera's travel axis also vanishes edge-on — cut narrow segments from the texture's middle and overlap two of them across the cell boundary so the run reads as continuous.

## Color, VFX, camera

Tint particles via `startColor` only, preserving original alpha (material swaps break pack shaders; alpha-zeroing tints are a classic invisible-VFX cause). Camera background/clearFlags can be overridden *outside code* (scene asset, per-camera URP data) — when a rogue background color survives a code grep, enforce over **all** cameras. ACES tonemapping washes out saturated styles → prefer Neutral + saturation for stylized games; bloom defaults to high threshold (~0.9) + low intensity (~0.5) so only true highlights glow.

## Performance diagnosis (when the perf gate fails)

Profile before optimizing, on the real minimum-spec device (profiler over IP). Identify the top block first — CPU main thread vs GPU fill-rate vs GC allocations vs load I/O — then fix by **class**, not instance: draw-call problems are batching/atlasing work, GC spikes are allocation discipline in the hot loop, fill-rate is overdraw/resolution scaling. Re-run the launch perf gate after each class fix; "feels faster" is not a result.
