---
name: particle-systems
description: Build and tune Roblox ParticleEmitter systems, including attachments, emission shape, Rate and Emit bursts, lifetime sequences, movement, textures, flipbooks, and particle-count planning.
---

# Particle Systems — V2.0

## Role

Create purposeful particle systems with a controlled spawn location, motion, lifetime, shape, texture, and density. A good system is built around a visual job—not a large number of emitters.

## Production workflow

1. Decide whether the effect is **continuous** or **one-shot**. Use Enabled/Rate for continuous emission and Emit(count) for authored bursts.
2. Choose the parent: BasePart for distribution across a part or Attachment for a precise spawn point.
3. Select a supported emission shape and define its volume, direction, and spread.
4. Set Speed, Acceleration, Drag, and VelocityInheritance to create one coherent motion.
5. Author Size, Transparency, and Color sequences over the particle's lifetime.
6. Choose Orientation and LockedToPart intentionally for the source's movement.
7. Add texture only after the untextured motion and silhouette work.
8. Configure flipbooks only when the uploaded sheet and grid layout are verified.
9. Estimate simultaneous particle count and test the whole scene, not just one emitter.
10. Define the stop/clear behaviour and test repeated activation, cancellation, and owner removal.

## Property decision rules

- **Rate:** continuous particles per second while Enabled.
- **Emit(count):** a discrete burst; it does not require a non-zero Rate.
- **Lifetime:** each new particle receives a lifetime in the configured range. Existing particles keep their chosen lifetime.
- **Size/Transparency/Color:** sequences evaluated over each particle's lifetime.
- **Speed/SpreadAngle/EmissionDirection:** initial direction and speed distribution.
- **Acceleration/Drag:** changes to motion during the lifetime.
- **VelocityInheritance:** how much source velocity transfers to new particles.
- **LockedToPart:** whether existing particles move rigidly with the emitting source.
- **Orientation:** camera-facing or velocity-aligned presentation.
- **LightEmission:** texture blend with colours behind it; does not light the environment.
- **LightInfluence:** how much world lighting affects the particle.
- **Clear():** removes all particles from the emitter immediately.

## Density and performance

For a steady emitter, use this planning estimate:

`average concurrent particles ≈ Rate × average Lifetime`

This is an estimate, not an engine guarantee. Sum emitters, bursts, overlapping effects, and players. Test peak concurrency. Do not set arbitrary universal limits; establish budgets from the actual target device and scene.

Avoid changing many ParticleEmitter properties every frame. Property changes can be expensive, and particles/textures add rendering cost. Prefer authored NumberSequences, controlled bursts, and fewer distinct layers.

## Implementation standards

- Name emitters and attachments by role, not generated random names.
- Keep reusable source templates in a clear asset folder.
- Use one texture family per effect family where appropriate.
- Verify image ownership/permission and inspect transparency edges.
- Do not assume flipbook compatibility from the PNG dimensions alone; the frame layout must match the configured grid.
- Ensure every continuous emitter has an explicit off state.
- A disabled emitter stops new particles; Clear() is required for immediate removal of existing particles.

Read the four references in this folder for placement, property selection, lifetime/motion, and texture/flipbook production.