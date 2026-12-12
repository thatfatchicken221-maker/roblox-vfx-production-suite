---
name: particle-systems
description: Build premium Roblox ParticleEmitter systems with authored particle materials, controlled density, high-fidelity silhouette support, nuanced motion, lifetime/flipbook animation and a mandatory AAA/NTE/SOL'S RNG-inspired visual quality gate.
---

# Particle Systems — V4.0

## Mission

Engineer particles that contribute to an art-directed effect rather than looking like default Roblox emitters. The V4 target is premium material presentation, purposeful density, layered motion, clean texture work and a distinct visual rhythm.

Particle count is not quality. Every emitter needs a visual role.

## Mandatory particle quality gate

- The particle shape reads at target distance without bloom.
- Texture and alpha edges are clean on light and dark backgrounds.
- Motion supports the material and main effect direction.
- Size, transparency and colour sequences are authored across the full lifetime.
- Density is deliberate at both single-effect and peak-concurrency scale.
- Supporting particles do not obscure the hero silhouette.
- Full, Reduced and Minimal variants retain the gameplay message.
- Asset permissions, flipbook layout and Studio playback are verified.
- Cleanup is defined for one-shot, looped, cancelled and owner-removed effects.

Reject default particle spam, identical repeated sprites, oversized opaque particles, square alpha halos, random motion and texture sheets with visible seams.

## Production order

1. Choose a particle role: core fragment, spark, motes, embers, mist, shards, energy flecks, dust, streak or another defined material cue.
2. Decide continuous, burst or hybrid emission.
3. Choose BasePart or Attachment parenting and place the source precisely.
4. Select emission shape and local direction.
5. Set Speed/Spread, then Acceleration/Drag and source motion behaviour.
6. Author Lifetime, Size, Transparency, Color and where relevant Squash/Rotation.
7. Choose Orientation and test moving camera views.
8. Tune Rate/Emit count and estimate active count at peak.
9. Validate LightEmission, LightInfluence and Brightness in the target environment.
10. Add approved textures/flipbooks after silhouette and motion work.
11. Stagger layers and use separate emitters only for distinct roles.
12. Define stop, natural decay, Clear(), cancel, respawn and reuse rules.
13. Test the full system at expected concurrency and all quality tiers.

## Particle material craft

Use a designed family of shapes and textures. Preserve edge cleanliness and a consistent material language. Vary size/rotation/velocity within a controlled envelope; not every particle should be identical, but randomisation must not destroy the visual rhythm.

For premium energy effects, separate the particles that define the hero shape from particles that add atmosphere. Atmosphere is subordinate and should leave negative space around the core.

## Technical rules

- A ParticleEmitter must be parented to a BasePart or an Attachment inside one to render.
- Enabled with non-zero Rate creates continuous emission; Emit(count) creates a discrete burst.
- Disabled stops new emission; Clear() immediately removes existing particles.
- Rate, Speed and Lifetime changes do not rewrite all properties of already-emitted particles.
- Size, Transparency and Color sequences are evaluated across each particle's own lifetime.
- Acceleration affects motion; Drag slows particles; LockedToPart and VelocityInheritance have different behaviours.
- LightEmission is a blending control, not a world light.
- A ParticleEmitter flipbook must match the uploaded sheet layout and asset configuration.

## Density estimate

For a steady emitter, estimate average active particles as:

`average active ≈ Rate × average Lifetime`

Treat this as a planning estimate, not a hard engine guarantee. Add burst overlap, every active emitter and all visible players. Profile the busiest expected moment.

## Deliverable

Return hierarchy, attachment positions/orientations, particle roles, key property values, lifetime curves, texture/flipbook specification, density estimate, cleanup contract, quality tiers and QA evidence.

Read all four references before building a production particle family.
