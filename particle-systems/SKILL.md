---
name: particle-systems
description: Engineer Roblox ParticleEmitter systems with correct parenting, emission shapes, property sequences, bursts, motion, texture/flipbook validation, density estimates, and lifecycle management.
---

# Particle Systems — V3.0

## Mission
Build purposeful, predictable ParticleEmitter systems. Start with the source and motion, then shape the particle's life, then texture and polish. Do not use particle count as a substitute for design.

## Production order
1. Choose continuous emission, one-shot burst, or a controlled hybrid.
2. Choose BasePart or Attachment parenting. Use an Attachment for precise source position and orientation.
3. Select the emission shape and in/out/partial settings that match the required volume.
4. Set initial Speed and SpreadAngle, then evaluate Acceleration, Drag and VelocityInheritance.
5. Define Size, Transparency and Color over normalized lifetime.
6. Choose Orientation and LockedToPart based on whether particles should face the camera, align to motion, or stick to the source.
7. Tune Rate and Lifetime together and estimate simultaneous particles.
8. Validate LightEmission, LightInfluence and Brightness against the actual environment.
9. Add an approved texture or flipbook only after motion and silhouette work.
10. Define stop, immediate clear, natural decay, cancellation and owner-removal behaviour.
11. Test all effect layers together at real concurrency and target device quality.

## Technical decisions
- A ParticleEmitter must be parented to a BasePart or an Attachment within one to render.
- Enabled with non-zero Rate creates continuous emission. Emit(count) creates a discrete burst.
- Rate affects future emission; changing it does not change particles already active.
- Speed is selected when particles emit. Acceleration affects active and future particles; Drag affects ongoing motion.
- Lifetime is chosen per emitted particle from the configured range. Changing Lifetime does not rewrite active particles' chosen lifetime.
- Size, Color and Transparency are evaluated along each particle's own lifetime.
- LockedToPart makes active particles move with their source. VelocityInheritance transfers source velocity to new particles; they are not interchangeable.
- Disabled stops new emission. Clear() immediately removes all existing particles.
- LightEmission blends particle texture with background colours; it does not illuminate nearby world geometry.
- LightInfluence controls how much environmental lighting affects the particle. Brightness scales emitted light when LightInfluence is zero.

## Density planning
For a steady emitter, estimate average active particles as:

`average active ≈ Rate × average Lifetime`

This is a planning estimate, not an engine guarantee. Add burst peaks, all emitters, every overlapping effect and every visible player. Measure the busiest expected moment.

## Build standards
Use named attachments and emitters, reusable templates, consistent texture families and documented property values. Keep scripts from rewriting many emitter properties every frame. Verify uploaded image permission and the actual flipbook asset in Studio.

Read the four references for placement, property tuning, lifetime/motion and texture production.