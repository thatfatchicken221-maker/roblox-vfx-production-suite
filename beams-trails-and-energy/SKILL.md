---
name: beams-trails-and-energy
description: Produce Roblox Beam and Trail systems with correct Attachment topology, mathematically understood curvature, keypoint-aware Segments, texture mapping, ribbon width/lifetime, rig ownership, and reliable cleanup.
---

# Beams, Trails and Energy — V3.0

## Mission
Build controlled line-based effects: live links, arcs, streams, ribbons and motion history. Choose the primitive based on behaviour before designing appearance.

## Select the correct system
- **Beam:** a live textured surface connecting Attachment0 and Attachment1.
- **Trail:** a ribbon recording two attachments' positions over time.
- **ParticleEmitter:** detached supporting motes, sparks or soft material.
- **Part/MeshPart:** a stable 3D form when a projected ribbon cannot deliver the required silhouette.

A Beam is not a projectile simulation. A Trail is not a live connection. Move endpoints or source objects explicitly.

## Beam production workflow
1. Create two correctly oriented Attachments.
2. Assign Attachment0/Attachment1 and ensure all required objects are descendants of Workspace.
3. Start with a solid colour and basic width.
4. Tune CurveSize0/CurveSize1 using attachment orientation.
5. Set Width0/Width1 and Segments.
6. Ensure Segments is sufficient for every Color and Transparency sequence: at least one fewer segment than the number of keypoints in each sequence.
7. Add texture and choose TextureMode/TextureLength intentionally.
8. Tune TextureSpeed only if moving texture improves path direction.
9. Test FaceCamera on/off from real camera angles.
10. Disable and clean up the effect when its owner or event ends.

## Trail production workflow
1. Place two edge Attachments at a stable separation.
2. Assign them to the Trail before enabling.
3. Set width, Lifetime, MaxLength and MinLength for the required path.
4. Add colour/transparency/texture after the untextured ribbon reads.
5. Enable only while movement should be recorded.
6. Disable to stop new segments; use Clear() only for immediate removal.
7. Do not reassign attachments mid-recording unless the trail break is intentional; changing attachments removes existing segments.

## Technical rules
- Beam and both endpoints must be in Workspace descendants to render.
- Beam curvature is a cubic Bézier form defined by endpoint positions, attachment orientation and CurveSize0/CurveSize1.
- Trail records two attachment positions every frame while enabled.
- Trail MaxLength limits recorded ribbon length; zero means no maximum length.
- Trail MinLength suppresses new segments until movement meets the threshold.
- FaceCamera changes the 2D projection behaviour of both systems; it is not universally better.

## Deliverable
Provide hierarchy, attachment local positions/orientations, primitive selection, curve/width/segment/lifetime settings, texture mapping, motion ownership, cleanup contract and a camera QA matrix.

Read all four references in this skill before implementing a production Beam/Trail family.