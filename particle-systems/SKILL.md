---
name: particle-systems
description: Build polished Roblox ParticleEmitter effects using attachments, emission shapes, sequences, textures, flipbooks, and controlled particle motion. Use for sparks, mist, embers, dust, magic motes, ambient particles, and short bursts.
---

# Particle Systems — V1.0

## Mission
Create particle effects that have a clear visual purpose, controlled density, and predictable lifetime. Work from the effect brief and art direction rather than choosing random property values.

## Production workflow

1. Decide whether the effect is a **one-shot burst** or **continuous emission**. Use `Emit(count)` for bursts and `Enabled` plus `Rate` for continuous output.
2. Choose the parent location. A ParticleEmitter must be parented to a BasePart or an Attachment within a part to render. Use an Attachment for precise spawn placement.
3. Choose emission shape, direction, spread, speed, acceleration, drag, and velocity inheritance to match the motion plan.
4. Author the texture and the lifetime curves for Size, Transparency, and Color. Use Rotation/RotSpeed only when motion benefits from it.
5. Check particle orientation and whether particles should remain in world space or follow the moving parent.
6. Tune lifetime and Rate together. High Rate multiplied by long Lifetime creates many simultaneous particles.
7. Test with representative backgrounds, camera distance, and device quality. Reduce density and property churn before adding more emitters.

## Technical rules

- `Rate` is particles per second while Enabled; `Emit(count)` creates a discrete burst.
- `Lifetime` is a per-particle age range. Existing particles keep their chosen lifetime when the property changes.
- Size, Transparency, and Color use sequences over each particle's lifetime.
- `LockedToPart` makes existing particles move with the source; choose intentionally.
- `LightEmission` affects blending; `LightInfluence` controls environmental-light influence. Neither makes particles light nearby world geometry.
- Flipbook properties must match the actual sprite-sheet layout and asset.
- Do not assume a texture loaded or a flipbook is correct without viewing it in Studio.

## Quality rules

Use as few emitter layers as needed. Separate particles by role (core, debris-like accent, ambient drift) rather than duplicating identical emitters. Avoid long-lived high-rate particles, huge transparent quads, and constant property changes on many emitters.

See the four references for emitter design, lifetime curves, texture/flipbook preparation, and spawn placement.
