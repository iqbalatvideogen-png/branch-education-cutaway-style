---
name: branch-education-cutaway-style
description: >-
  Builds how-it-works 3D engineering explainers: studio-lit Three.js models of machines, engines,
  pumps, chips, batteries and infrastructure with animated section planes (clipping planes), exploded
  views, working-cycle animation, flow arrows and labelled callouts projected from 3D anchors, in 16:9
  and 9:16. Includes a runnable Three.js scene template, model-building recipes from primitives, and
  rules for honest schematic simplification. Use when the user asks for "how it works", "cutaway",
  "exploded view", "inside a machine", "Jared Owen style", "Branch Education style", "Lesics-style
  engine animation", "3D teardown", "show the inside of a CPU/engine/pump/gearbox" or an engineering
  animation for YouTube.
---

# Engineering Cutaway 3D

Explain machines by opening them: orbit the assembled object, slice it with a section plane, pull the parts apart along their assembly axis with labels, then put it back together and run the working cycle. Everything is procedural Three.js, so every frame is a pure function of time and renders identically in 16:9 and 9:16.

## When to use

- Mechanical, electrical, thermal or fluid devices: engines, pumps, motors, gearboxes, locks, valves, turbines, batteries, chips and boards, bridges, tunnels, pipelines.
- Any "what is inside and how does it move" question.
- Comparison of two mechanisms (side by side, same lighting and scale).

## When not to use

- Software architecture or cloud diagrams: `bytebytego-system-design-style`.
- Organs, cells, drugs: `medical-3d-animation-style`.
- Product marketing hero shots (glossy, no internals): `apple-keynote-product-style`.
- Event reconstructions (crashes, collapses) as investigation: `fern-style`.
- Size comparisons: `scale-comparison-3d-style`.

## Inputs

Read `brief.md`, `research/ledger.md`, `script/script.md`, `storyboard/shots.json` if present. Otherwise ask once:

1. The device and the one mechanism to explain (e.g. "how the four-stroke cycle turns fuel into rotation").
2. Reference material: diagrams, patents, datasheets, manuals, teardown photos (links). Mark which are licensed for on-screen use.
3. Fidelity: schematic (default), semi-realistic, or engineering-accurate (needs CAD or measured dimensions).
4. Aspects and length.

## Workflow

1. **Mechanism brief.** Write `research/mechanism.md`: parts list with function, the motion chain (what drives what), the working cycle in steps, and the 3–5 numbers that matter (with sources in `research/ledger.md`). Mark every simplification you plan. **Gate:** user approves the parts list and simplifications.
2. **Blockout model.** Build the assembly from primitives (see `references/model-recipes.md`) at correct proportions. One `THREE.Group` per part, all built along a single local assembly axis. Render 3 grey stills (front, three-quarter, section). **Gate:** user approves proportions and part breakdown.
3. **Look development + representative sample (10–20 s).** Apply materials and the studio light rig, add the section plane and one exploded move with callouts. Start from `templates/scene.html`. Render both aspects into `review/samples/`. **Gate:** user approves look, labels and motion.
4. **Shot list.** Fill `storyboard/shots.json` using the shot grammar below. Each shot names the camera move, which parts move, and the callout list with on/off times.
5. **First full scene, then production.** Build scene 1, approve, then all scenes. Export `events` (slides, clicks, flow) for `sound-design-mix`. Run the quality checklist and hand off to `video-assembly-render`.

## Style bible

### Studio and light

| Element | Value |
| --- | --- |
| Background | Radial gradient `#1B2B3D` centre → `#0B121B` edges (dark studio) or `#F2F2F2` → `#C9CDD1` (white studio variation) |
| Key light | Warm `#FFF1DC`, intensity 2.2–2.6, upper-left-front (−5, 7, 6) |
| Rim light | Cool `#9FD8FF`, intensity 1.8–2.2, behind-right (6, 3, −6) |
| Fill | Hemisphere `#DFE9F5` / `#1A2230`, 0.5–0.7 |
| Reflections | `RoomEnvironment` through `PMREMGenerator` (procedural, no HDR download) |
| Tone mapping | ACES Filmic, exposure 1.0–1.1, sRGB output |
| Ground | Soft radial contact shadow texture under the object; no hard shadow maps unless the floor is in frame |

### Materials (MeshStandardMaterial)

| Material | Colour | Roughness / metalness |
| --- | --- | --- |
| Anodised aluminium | `#C7D4DE` | 0.28 / 0.9 |
| Machined steel | `#8C979F` | 0.4 / 0.8 |
| Brass / bronze | `#E0A84F` | 0.3 / 0.95 |
| Chrome rod | `#E6ECF0` | 0.2 / 0.75 (pure mirror reads black in a dark studio) |
| Copper | `#D9824B` | 0.3 / 0.95 |
| Rubber / seals | `#1E2227` | 0.7 / 0 |
| Plastic housing | `#2F3A45` or brand colour | 0.55 / 0 |
| PCB | `#1F5E4A` | 0.6 / 0 |
| **Section (cut) face** | `#E8743B` flat, unlit | — |

The cut face is one flat saturated colour on every sectioned part so the viewer instantly reads "this is the cut".

### Signal colours (consistent across the video)

| Meaning | Hex |
| --- | --- |
| Cold / inlet / low pressure | `#42A5FF` |
| Hot / outlet / high pressure | `#FF8A3D` |
| Motion direction | `#40C363` |
| Electric current | `#00E5FF` |
| Leader lines | `#7FE3FF` |

### Section planes

- Use a `THREE.Plane` in `material.clippingPlanes` with `renderer.localClippingEnabled = true`.
- Cap trick: draw each clipped part twice with the same geometry: front faces in the real material, back faces in a flat `MeshBasicMaterial` (cut colour). Seen through the cut, back faces read as a solid section. Geometry must be closed (lathe profiles closed, no open tubes).
- Clip only the shell; leave moving internals unclipped so they read in full.
- Sweep the plane over 2.5–3 s with ease-in-out, starting 0.3 s after the narration word "inside".

### Exploded views

- Explode along the assembly axis only. Offsets ordered by assembly sequence, spacing 0.4–0.8 part diameters.
- Stagger parts 0.1–0.2 s; total explode 2–2.5 s; hold at least 2 s with callouts; reassemble faster (1.2–1.5 s).
- Widen the camera (distance +30–55 %) and shift the target to the new centre during the explode.
- Keep the working geometry (stroke, rotation angle) separate from explode offsets so both can run together.

### Callouts

- Anchor = a point in the part's local coordinates, transformed by `localToWorld` and projected with the active camera each frame. Never hand-place labels in screen space.
- Leader: 3 px `#7FE3FF`, 7 px dot at the anchor, elbow 24 px before the text. Draw the leader growing over 0.35 s, then the text.
- Text: 38–42 px semibold sans, white with soft shadow, max 3 words per label, max 6 labels at once.
- 16:9: labels alternate above/below the object. 9:16: labels alternate left/right columns.
- Clamp every label inside the safe area; flip alignment if it would overflow.

### Camera

- Default lens: 24–30° vertical FOV in 16:9, 38–45° in 9:16 (portrait needs wider to fit the axis vertically; or rotate the assembly so the axis is vertical, as the template does).
- Moves: slow orbit 10–20° per shot, push-in 5–10 % during the section sweep, crane up/down for tall assemblies. No handheld shake.
- Every move has a reason: reveal, follow a part, compare. Hold still while labels are read.

### Timing

- Opening orbit 3–4 s; section sweep 2.5–3 s; explode 2–2.5 s + 2 s hold; working cycle at least 2 full cycles, 1.5–2.5 s each (slow real-world motion down; label the slow-down if real speed matters).

### Sound

- Room tone bed, light mechanical Foley: slide whoosh on explode, click/clunk on seat, soft ticks on callouts, fluid pulses synced to stroke. Music: minimal pulse, ducked −9 dB under speech.

### Honesty

- Put "Illustrative model" or "Simplified" on screen when parts are omitted or proportions exaggerated. Name omitted parts if they matter ("Check valves not shown").
- Never show product branding or proprietary internals you cannot verify.

## Variations

1. **Dark Studio** (default): navy-charcoal sweep, warm key, orange cut faces.
2. **White Lab**: `#F2F2F2` sweep, dark parts, cyan labels on short dark strips. For motors and electronics.
3. **Blueprint**: `#0B2A4A` background, white edge lines (`EdgesGeometry`) over 30 % opacity fills, cut face `#FFD166`. For historical or design-process topics.
4. **Golden Hour Industrial**: warm `#2A1D14` → `#0E0A07`, amber key, teal rim, cut face `#3FD0C9`. For heavy machinery and infrastructure.
5. **X-Ray**: black background, all shells at 20 % opacity with fresnel edges, internals fully lit. For dense assemblies where a single cut is not enough.

## Quality checklist

- [ ] Parts list, motion chain and every number are in `research/` with sources; simplifications listed and shown on screen.
- [ ] Moving parts obey the mechanism (gear ratios, stroke lengths, valve timing) computed from shared variables, not separate tweens.
- [ ] Cut faces are closed and a single flat colour; no see-through holes.
- [ ] Every callout anchor sits on its part in every frame (check 3 frames per shot) and its text is inside the safe area.
- [ ] Max 6 labels at once; each readable for at least 1.5 s.
- [ ] Both aspects composed (not cropped); object fills 55–75 % of the frame's long dimension.
- [ ] Deterministic: same t gives the same frame; no `Math.random()`, no clock time.
- [ ] No console errors; renders through `deterministic-canvas-engine`.

## Common mistakes

- Opening with a label wall. Start with the object and a question; label as the narration names parts.
- Exploding in all directions. Use the assembly axis so the viewer can mentally reassemble.
- Mirror-chrome everywhere: dark reflections kill the read. Raise roughness.
- Labels pinned to screen positions that drift off the part during orbit.
- Showing motion faster than the eye can follow; slow it and say so.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Cut face shows holes | Close the lathe profile (repeat the first point) or add end discs; make sure the cap mesh uses `BackSide`. |
| Clipping does nothing | Set `renderer.localClippingEnabled = true` and pass the plane in `clippingPlanes` of each material. |
| Everything renders black in headless capture | Use `--use-gl=swiftshader` (or angle) in Chromium; keep `preserveDrawingBuffer: true`. |
| Labels jitter | Call `camera.updateMatrixWorld()` and `part.updateMatrixWorld(true)` before projecting. |
| Portrait framing too small | Rotate the assembly so its long axis is vertical; widen FOV to ~40°. |
| Z-fighting between parts | Separate surfaces by ≥ 0.005 units or use slightly different radii. |

## Works with

- Receives from: `video-explainer`, `deep-topic-research`, `source-verification`, `story-architecture`, `storyboard-shot-planning`.
- Uses: `deterministic-canvas-engine` (render), `camera-direction-cinematics` (move grammar).
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `bytebytego-system-design-style`, `medical-3d-animation-style`, `apple-keynote-product-style`, `fern-style`.

Files: `templates/scene.html` (piston-pump cutaway), `templates/mechanism-brief.md`, `references/model-recipes.md`, `examples/disc-brake-request.md`.
