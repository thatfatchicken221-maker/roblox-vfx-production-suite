# ParticleEmitter property design matrix

Use this as a decision guide; choose values through visual testing rather than copying a universal preset.

| Design question | Relevant properties | What to validate |
|---|---|---|
| Where should particles appear? | Parent BasePart/Attachment, Shape, ShapeStyle, ShapeInOut | Spawn volume and source alignment |
| Which way should they move? | EmissionDirection, SpreadAngle, Speed | Main direction and cone width |
| How should motion change? | Acceleration, Drag, VelocityInheritance | Arc, slowdown, inherited movement |
| How long do they remain? | Lifetime | Total simultaneous particle count and readability |
| How dense is the effect? | Rate or Emit(count) | Continuous density versus discrete burst |
| How does each particle evolve? | Size, Transparency, Color | Clear start, peak, and fade |
| How should it face? | Orientation, LockedToPart | Stable silhouette from moving cameras |
| How should it blend? | LightEmission, LightInfluence, Brightness | Contrast on bright/dark backgrounds |

## Continuous versus burst

- Use `Rate` for smoke, dust, aura motes, or other ongoing states. Turn `Enabled` off when the state ends.
- Use `Emit(count)` for a hit-confirm burst, short sparkle, or single event. Set `Rate` to 0 when a template is intended only for bursts.
- Do not leave a burst emitter enabled with a non-zero Rate unless a continuous tail is intentional.

## Density estimate

A rough planning estimate for a steady emitter is:

`simultaneous particles ≈ Rate × average Lifetime`

This is a planning estimate, not an engine guarantee. Several emitters, bursts, and overlapping effects add to the total.

## Test

Use the actual game camera and common scene backgrounds. Review the effect after removing extra emitters; keep only layers that add a distinct visual function.
