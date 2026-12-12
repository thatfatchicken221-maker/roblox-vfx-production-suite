---
name: beams-trails-and-energy
description: Design Roblox Beams and Trails for readable arcs, ribbons, energy links, movement traces, and connected visual effects. Use when an effect depends on a path between attachments or motion recorded through space.
---

# Beams, Trails, and Energy — V1.0

## Mission
Build intentional line-based effects with controlled width, curvature, texture flow, and camera readability. Use Beams for a connection between two Attachments and Trails for a path recorded as two Attachments move through space.

## Production workflow

1. Decide whether the effect needs a persistent connection (Beam) or a historical motion trace (Trail).
2. Place and orient Attachments at the true start/end or ribbon edges.
3. Establish the path silhouette with a simple solid colour before adding texture.
4. Tune curvature, width, segment resolution, camera-facing behaviour, lifetime, and texture mode.
5. Animate source attachments or compatible properties with controlled timing.
6. Disable or clear the effect deliberately when it ends.
7. Test from multiple camera angles and during rapid movement.

## Beam rules

A Beam connects `Attachment0` and `Attachment1`. Its curve is a cubic Bézier curve shaped by the attachment orientations and `CurveSize0`/`CurveSize1`. It must be in Workspace with both attachments also in Workspace descendants to render. `FaceCamera` can help maintain visibility, but can change the spatial appearance.

## Trail rules

A Trail records the positions of two attachments as they move. `Lifetime` controls how long segments persist; `WidthScale`, `Color`, and `Transparency` shape the ribbon. Setting `Enabled` false stops new segments, while existing segments fade out naturally. Use `Clear()` when immediate removal is required.

## Quality rules

- Keep a clear start and end.
- Avoid crossing ribbons that create a confusing knot.
- Match ribbon width to motion speed and camera distance.
- Use texture only when it adds directional flow or material identity.
- A Beam is not a projectile simulator; move its attachments or animate relevant properties explicitly.
- Do not leave unused Beam/Trail instances active after the effect ends.

See the references for Beam geometry, Trail setup, stylised energy motifs, and attachment motion.
