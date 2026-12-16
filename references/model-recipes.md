# Model recipes: machines from primitives

Build models procedurally so they are deterministic, light and editable. Units: 1 unit ≈ the main part's radius.

## Core builders

| Need | Three.js builder | Notes |
| --- | --- | --- |
| Shafts, rods, pins | `CylinderGeometry(r, r, len, 48)` | Built along Y. |
| Tubes, housings, pistons with steps | `LatheGeometry(points, 96)` | Close the profile for clean cut faces. |
| Seals, O-rings, bearings races | `TorusGeometry(R, r, 12, 64)` | Rotate x by π/2 to sit around Y. |
| Springs, coils, windings | `TubeGeometry(CatmullRomCurve3(helix), n, r, 10)` | Rebuild when length changes, or scale Y (scaling flattens wire). |
| Gears | `ExtrudeGeometry(shape)` with teeth from a polar loop | Involute not needed for explainers; trapezoid teeth read fine. |
| Plates, PCBs | `BoxGeometry` + canvas texture for traces | Draw traces once from a seeded PRNG. |
| Fins, blades, repeated pins | `InstancedMesh` | Set matrices once at build time. |
| Pipes along paths | `TubeGeometry(curve)` | Animate flow with a dashed texture offset by t. |
| Fasteners | `CylinderGeometry(r, r, h, 6)` | Hex bolts; 6–8 around a flange. |

## Simple gear shape
```js
function gearShape(teeth, rRoot, rTip){
  const s = new THREE.Shape();
  for(let i=0;i<teeth;i++){
    const a0 = i/teeth*Math.PI*2, w = Math.PI*2/teeth;
    const pts = [[rRoot,a0],[rTip,a0+w*0.2],[rTip,a0+w*0.45],[rRoot,a0+w*0.65],[rRoot,a0+w]];
    pts.forEach(([r,a],k)=> (i===0&&k===0) ? s.moveTo(r*Math.cos(a), r*Math.sin(a)) : s.lineTo(r*Math.cos(a), r*Math.sin(a)));
  }
  return s;
}
// Meshing gears: angle2 = -angle1 * teeth1/teeth2 + half-tooth phase offset.
```

## Mechanism maths (compute every frame from t)

- Crank-slider: piston x = r·cos θ + √(l² − r²·sin² θ). θ = ω·t.
- Gear train: ω_out = ω_in · (N_in / N_out) per mesh; sign flips each external mesh.
- Cam follower: lift = profile(θ); sample a smooth profile, never tween.
- Valve timing: open when θ in [θ_open, θ_close], eased over 15–20°.
- Fluid pulses: dash offset = ∫ flow dt; for a piston pump the flow direction follows the sign of piston velocity.

## Layering and parts hierarchy

```
assembly (rotation decides 16:9 vs 9:16 orientation)
├── housing      (clipped shell + cap material)
├── capL / capR  (clipped)
├── piston       (unclipped, moves with stroke)
├── rod          (unclipped)
└── spring       (rebuilt each frame)
```
Explode offsets live in one table keyed by part name. Working motion and explode offsets add, never overwrite.

## Callout anchors

Store anchors as local coordinates per part: `['piston', [0, 0, 0.76], 'Piston + seals']`. At draw time: `part.localToWorld(v)`, then `v.project(camera)` → pixels. Choose anchors on surfaces facing the camera after the cut (z ≤ 0 if the front half is removed).

## Performance in headless capture

- Keep total triangles under ~1.5 M; instance repeated parts.
- PMREM from `RoomEnvironment` is computed once at load.
- Avoid shadow maps unless needed; use a radial contact-shadow plane.
- `preserveDrawingBuffer: true` and `setPixelRatio(1)` for exact pixel size.

## When fidelity must be real

For engineering-accurate films use measured dimensions or licensed CAD (STEP → glTF via FreeCAD/Blender). Record the source and licence in `review/credits.md`. Still keep cut faces flat-coloured and labels projected.
