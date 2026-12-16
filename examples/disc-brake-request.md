# Worked example: "How do car disc brakes work? Make a Branch-Education-style 3D cutaway"

## Request

> 5-minute video on how a car's hydraulic disc brake stops the wheel. 16:9 plus a 45-second Short. Dark studio.

## Questions asked

1. Fidelity? → Schematic, but the hydraulic principle must be right.
2. References? → User links a service manual diagram (not licensed for display; used only as a reference) and two public-domain diagrams.

## Mechanism brief (gate 1, excerpt)

| Part | Function | Moves? | Explode offset | Callout |
| --- | --- | --- | --- | --- |
| Brake pedal + master cylinder | Converts foot force to fluid pressure | yes | — (separate shot) | Master cylinder |
| Brake line | Carries fluid | no (flow arrows) | — | Brake line |
| Caliper body | Holds pistons and pads | no | +0.0 | Caliper |
| Caliper piston | Pushed by fluid, presses pad | yes | +0.6 | Piston |
| Brake pads (2) | Friction material | yes | ±1.0 | Pads |
| Rotor (disc) | Spins with the wheel | rotates | −1.6 | Rotor |

Motion chain: pedal force → master piston → fluid pressure (same throughout, Pascal's principle) → caliper piston → pads clamp rotor → friction converts kinetic energy to heat.

Simplifications on screen: "Simplified: single-piston floating caliper. ABS not shown."
Numbers: only those verified in `research/ledger.md` (e.g. typical piston area ratio is described qualitatively unless a cited source gives values).

## Representative sample (gate 3), 16 s

| t (s) | Shot | Camera | Callouts | SFX |
| --- | --- | --- | --- | --- |
| 0–3.5 | Wheel hub, rotor spinning | orbit −35° → −20° | — | room tone, low whir |
| 3.5–6.5 | Section plane through caliper | push-in 8 % | "Caliper" | scanner sweep |
| 6.5–10.5 | Explode along piston axis | widen 35 % | Piston, Pads, Rotor (stagger 0.35 s) | slide whoosh, ticks |
| 10.5–12 | Reassemble | — | — | clunk |
| 12–16 | Fluid arrows (orange = pressurised) push piston, pads clamp, rotor slows; heat glow `#FF5627` on rotor edge | slow orbit | "Friction → heat" | fluid pulse, squeal (low gain) |

## Build notes

- Start from `templates/scene.html`: replace the pump parts with caliper parts built from `LatheGeometry` (piston), `ExtrudeGeometry` (caliper body), `CylinderGeometry` with a vented canvas texture (rotor).
- Rotor angle θ(t) = ∫ω dt where ω decays after clamp; pad gap = max(0, g0 − k·pressure(t)). Both drawn from the same pressure variable.
- 9:16: rotate the assembly so the piston axis is vertical; labels in left/right columns.
