---
name: beams-trails-and-energy
description: Create premium Roblox Beams, Trails, energy ribbons and motion paths with engineered attachment rigs, controlled 3D depth, elegant curve geometry, layered width/value, authored texture flow and mandatory AAA/NTE/SOL'S RNG-inspired visual acceptance.
---

# Beams, Trails and Energy — V4.0

## Mission

Build intentional spatial lines, arcs, ribbons and energy paths with a premium visual finish. These systems should feel designed in three dimensions, not like default flat neon strips.

**V4 quality target:** a clear hero path, deliberate taper and curvature, coherent layer/value hierarchy, refined texture flow, camera-aware depth and polished start/end transitions. Spectacle comes from form and choreography—not a pile of equally bright Beams.

## Select the correct primitive

- **Beam:** a live surface connecting two Attachments.
- **Trail:** a ribbon recording the movement history of two Attachments.
- **ParticleEmitter:** separate motes, sparks or atmosphere supporting the line.
- **Part/MeshPart:** a stable 3D core, volumetric arc or designed geometry when a projected ribbon is insufficient.

A Beam is not a travelling object. A Trail is not a live connection. Move endpoints or source objects intentionally.

## Mandatory line/energy quality gate

- Path has a distinct start, direction and destination.
- Hero line/ribbon has a clear width and value hierarchy.
- Curve is smooth and intentional from required camera views.
- Secondary ribbons add depth/material, not confusing duplicates.
- Texture flow supports travel and never distracts from the path.
- Ends, tapers, intersections and branching are deliberately composed.
- Beams/Trails preserve target, character and environment visibility.
- Attachment ownership, teleport, respawn and cancellation are handled.
- Full, Reduced and Minimal tiers are defined and load-tested.

Reject thick featureless neon tubes, random zigzag clutter, uncontrolled parallel ribbons, texture stretching, abrupt attachment jumps and trails that remain on removed characters.

## Beam production workflow

1. Create correctly named/oriented Attachments with documented local offsets.
2. Assign Attachment0 and Attachment1 and confirm Workspace ancestry.
3. Establish path shape with solid colour and simple width.
4. Tune CurveSize0/CurveSize1 using endpoint orientation.
5. Define Width0/Width1 and taper profile.
6. Select Segments sufficient for curvature and sequence keypoints.
7. Design Color/Transparency along the beam length.
8. Add texture with deliberate TextureMode/TextureLength/TextureSpeed.
9. Test FaceCamera both ways from real camera views.
10. Animate endpoints, curve or texture with a clear motion owner.
11. Disable/destroy cleanly when the event ends.

## Trail production workflow

1. Place two edge Attachments at the intended ribbon width.
2. Assign Trail attachments before enabling.
3. Tune Lifetime, WidthScale, MaxLength, MinLength and texture.
4. Test moving source and camera motion before layering detail.
5. Enable only during the motion that should be recorded.
6. Disable to stop new segments; Clear() for immediate removal.
7. Clear before reusing a rig if old segments should not survive.
8. Handle teleport, respawn, ownership transfer and rapid retrigger.

## Premium composition

Use one hero path, then add at most a few supporting elements only when needed: a quieter underlay, a narrow high-contrast core, a limited edge accent or a small atmospheric particle family. Create contrast through width, opacity, curve, texture and timing—not only colour.

## Required output

Provide the instance tree, Attachment names/local positions/orientations, curve/width/segment settings, texture mapping, motion ownership, camera test matrix, cancellation/cleanup, quality tiers and V4 acceptance scorecard.

Read all four references before implementing a production energy system.
