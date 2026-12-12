# Energy ribbons, arcs, and directional composition

## Establish the path

Draw the main path as a plain line or curve before adding texture. Decide whether the visual represents a connection, a travelling streak, a curved arc, or a ribbon left by movement.

Use one primary route. Add branches only when they communicate a distinct relationship or focus the viewer's eye.

## Layer hierarchy

A readable energy ribbon may use:
- broad low-contrast body for mass;
- narrow high-contrast core for direction;
- one brief accent pulse for the focal event.

Avoid multiple equally bright overlapping Beams. They often merge into one noisy strip.

## Lightning-like visual language

Use intentional directional breaks and controlled turns rather than random zigzags everywhere. Keep major branches subordinate to the main route. For a stylised arc, make the silhouette understandable even when texture is disabled.

## Texture flow

Texture scrolling reinforces travel direction. It does not replace moving the endpoints or animating the path. Check TextureMode, TextureLength, and TextureSpeed so the pattern is neither stretched nor too repetitive.

## Cost and readability

- Use only the Segments needed for a smooth curve at intended distance.
- Avoid unnecessary branches, duplicate ribbons, and dense particle overlays.
- Test against bright backgrounds and opaque geometry.
- Review whether FaceCamera improves the required view or harms spatial depth.

## Troubleshooting

- Several Beams read as a flat blob: remove layers or reduce value overlap.
- Arc bends incorrectly: fix endpoint orientation before increasing curve values.
- Texture looks static: confirm TextureSpeed and texture mode.
- Texture swims oddly: inspect attachment motion and texture mapping.
- Effect hides the object: reduce width/opacity and preserve negative space.

## Deliverable

Record path shape, number of ribbons, attachment layout, curvature, width hierarchy, texture mode, animation owner, and camera review result.