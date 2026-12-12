# V4 ParticleEmitter property design and premium material matrix

Choose properties by visual purpose. No single preset creates premium VFX. Tune in a controlled order and review the complete emitter family.

## Property decision matrix

| Visual question | Properties | Premium review |
|---|---|---|
| Where does it originate? | Parent, Attachment, Shape | Accurate source and volume |
| Which way does it move? | EmissionDirection, SpreadAngle | Coherent directional language |
| Initial motion? | Speed | Intentional arc and scale |
| Ongoing motion? | Acceleration, Drag, WindAffectsDrag | Material-appropriate movement |
| Does it inherit source motion? | VelocityInheritance, LockedToPart | Attached vs detached behaviour |
| How dense? | Rate, Emit(count) | Controlled hero/atmosphere balance |
| How long? | Lifetime | Peak overlap and visual density |
| How does it evolve? | Size, Transparency, Color, Squash | Authored birth, hold, resolve |
| How does it orient? | Orientation, Rotation, RotSpeed | Readable silhouette at camera |
| How does it blend? | LightEmission, LightInfluence, Brightness | Detail preserved across backgrounds |
| How does it animate? | FlipbookLayout, Mode, Framerate, BlendFrames | Correct frame motion, no seams |

## Build the particle's life

Design a full lifetime curve rather than setting a single start size:
- birth: clean reveal, no hard pop unless intentional;
- growth/formation: shape becomes readable;
- hold/travel: stable material identity;
- resolve: fade, shrink, disperse or dissolve.

Not every material needs all four stages. A sharp spark may be immediate and brief; drifting mist may hold quietly.

## Material-specific choices

- **Fine motes:** small scale, controlled variation, soft motion, low visual priority.
- **Sharp sparks:** crisp texture, directional velocity, brief lifetime, limited spread.
- **Energy fragments:** coherent orientation and path, concise peak, controlled breakup.
- **Mist/dust:** low contrast, subtle drift, sparse density, no opaque screen wash.
- **Crystal-like fragments:** angular texture/silhouette, deliberate rotation, readable facet impression.

Use these as starting visual behaviours; validate on the actual texture and camera.

## Continuous, burst and hybrid

- Continuous: Enabled true with deliberate Rate; stop at state end.
- Burst: Rate zero in the template and Emit(count) at the event.
- Hybrid: distinct burst emitter plus a separately named loop/tail.

Separate emitters only when they have a different role or lifecycle. Do not duplicate emitters merely to get a thicker glow.

## Density and rendering

For a steady emitter:

`N ≈ Rate × mean(Lifetime.Min, Lifetime.Max)`

This estimates active particles only. Include burst peaks, all simultaneously visible effects, large transparent quads and overlap. Many transparent layers can create heavy overdraw even when the particle count seems moderate.

## Tuning order

1. Source and shape.
2. Hero silhouette and orientation.
3. Rate / Emit count and Lifetime.
4. Size / Transparency / Color sequences.
5. Speed / Spread / Acceleration / Drag.
6. Texture and flipbook.
7. Lighting blend and supporting layers.

If the result is noisy, remove or quiet secondary layers before increasing the hero's brightness.
