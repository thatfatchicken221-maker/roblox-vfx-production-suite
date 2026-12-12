# ParticleEmitter property design matrix

Use this matrix to choose properties by visual job. Values are effect-specific; there is no universal particle preset.

## Core design matrix

| Visual question | Main properties | What to inspect |
|---|---|---|
| Where is the source? | Parent, Attachment, Shape | Spawn point and volume |
| Which direction? | EmissionDirection, SpreadAngle | Main travel cone |
| Initial movement? | Speed | Birth velocity |
| Ongoing movement? | Acceleration, Drag, WindAffectsDrag | Arc, drift, deceleration |
| Source motion? | VelocityInheritance, LockedToPart | Attached vs detached particles |
| How many? | Rate, Emit(count) | Continuous density vs burst |
| How long? | Lifetime | Concurrent count and read |
| How do they evolve? | Size, Transparency, Color, Squash | Start, peak, decay |
| How do they orient? | Orientation, Rotation, RotSpeed | Camera/motion alignment |
| How do they blend? | LightEmission, LightInfluence, Brightness | Bright/dark background |
| How do they animate? | FlipbookLayout, Mode, Framerate, BlendFrames | Frame correctness |

## Continuous, burst and hybrid
- **Continuous:** Enabled true with a deliberate Rate. Disable when the state ends.
- **Burst:** set Rate to zero in the template and call Emit(count) at the event.
- **Hybrid:** one burst emitter plus a separately named low-rate tail. Stop the tail independently.

## Property interactions
- Rate changes future spawn frequency, not active particle properties.
- Speed is chosen at emission; it does not retroactively change active particles.
- Acceleration affects active particles as well as future ones.
- Drag changes the motion of existing particles over time.
- Lifetime defines each newly emitted particle's life.
- LockedToPart changes how active particles follow the source.
- TimeScale changes the speed of particle simulation; use intentionally and test.
- LightEmission and Brightness are not substitutes for a real world light.
- Large transparent particles can obscure the scene through overdraw even when instance count seems moderate.

## Concurrency estimate
For a steady emitter:

`N ≈ Rate × mean(Lifetime.Min, Lifetime.Max)`

Use the midpoint only as a rough estimate. Actual counts vary with emission, random lifetimes, burst overlaps, visibility and engine behaviour. Estimate per-emitter, then sum all overlapping effects.

## Tuning order
1. Rate / Emit count.
2. Lifetime.
3. Size / Transparency.
4. Speed / Spread / Acceleration / Drag.
5. Texture and flipbook.
6. Lighting and final polish.

If performance drops, remove redundant layers and reduce transparency overlap before deleting the primary silhouette.