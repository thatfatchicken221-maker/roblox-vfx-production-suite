---
name: beams-trails-and-energy
description: Build readable Roblox Beam and Trail systems using correct Attachment topology, cubic Beam curvature, ribbon width, texture motion, segment lifetime, and robust start/stop handling.
---

# Beams, Trails, and Energy — V2.0

## Role

Own line-based VFX: connections, arcs, ribbons, energy paths, movement traces, and stylised motion accents. Choose Beam for a live connection between two attachments and Trail for a historical ribbon recorded as attachments move.

## Choose the correct primitive

- **Beam:** draws a textured surface between Attachment0 and Attachment1. It is suited to a live link, arc, stream, tether-like visual, or energy connection.
- **Trail:** records the positions of two attachments as they move, creating a ribbon that remains for each segment's Lifetime. It is suited to motion history.
- **ParticleEmitter:** use for detached motes, sparks, or soft surrounding texture.
- **Mesh/Part:** use when a stable 3D silhouette is required instead of a view-dependent 2D projection.

Do not use a Beam as a projectile simulator. Move the attachments or animate the source object explicitly.

## Required build workflow

1. Define whether the effect is a live connection or a recorded path.
2. Place two correctly oriented Attachments at the real start/end or ribbon edges.
3. Verify both attachments and the Beam/Trail are descendants of Workspace when required for rendering.
4. Start with a plain solid colour and low visual complexity.
5. Set width, curvature, transparency, and camera-facing behaviour.
6. Add texture and texture motion only after the untextured contour reads.
7. Animate attachment motion or relevant properties with controlled timing.
8. Stop new Trail segments and disable Beams when the effect ends.
9. Clear lingering Trail segments only when immediate removal is intended.
10. Test front, side, oblique, close, and distant views.

## Beam-specific rules

- A Beam connects Attachment0 and Attachment1.
- Its curve is a cubic Bézier shape controlled by attachment positions/orientations and CurveSize0/CurveSize1.
- Width0/Width1 define end widths; use a clear taper or constant width intentionally.
- Segments controls curve resolution; use enough to avoid obvious angular bends without overspending.
- FaceCamera can improve visibility but changes the perceived spatial form.
- TextureMode, TextureLength, and TextureSpeed change the texture's mapping and flow; they do not move the endpoints.
- Beam must be in Workspace with both attachment endpoints in Workspace descendants to render.

## Trail-specific rules

- A Trail uses two attachments as its ribbon edges and records their movement over time.
- Attachment spacing strongly influences ribbon width.
- Lifetime controls how long each recorded segment remains.
- Setting Enabled false stops new segments; existing segments fade according to lifetime.
- Trail:Clear() removes existing segments immediately.
- Avoid reparenting or resetting attachments while recording unless the discontinuity is intentional.

## Output requirements

Deliver instance hierarchy, attachment names and local offsets, Beam/Trail choice, width/curve/lifetime/texture plan, motion owner, start/stop behaviour, and camera test notes.

Read all four references in this folder for Beam geometry, Trail lifecycle, attachment motion, and energy-ribbon composition.