# Beam geometry and curvature

## Core structure

A Beam connects two Attachments: `Attachment0` and `Attachment1`. Both attachments and the Beam must descend from Workspace for the Beam to render. The two attachments define the start and end points.

## Bézier curve

Roblox Beams use a cubic Bézier curve. The first and fourth control points are the attachment positions. The middle control points are affected by `CurveSize0`, `CurveSize1`, and each attachment's orientation. Attachment orientation therefore matters; moving only the attachment positions may not produce the expected curve.

## Important properties

- `Width0` and `Width1`: width at each end.
- `CurveSize0` and `CurveSize1`: curve control distances.
- `Segments`: curve resolution.
- `FaceCamera`: keeps the Beam facing the camera.
- `Color` and `Transparency`: gradients along the Beam.
- `Texture`, `TextureMode`, `TextureLength`, and `TextureSpeed`: texture appearance and flow.
- `LightEmission` and `LightInfluence`: blending and environmental light response.

## Build sequence

1. Connect the attachments and use a plain colour.
2. Set endpoint width and overall contour.
3. Tune curve size and attachment orientation.
4. Verify from multiple camera angles.
5. Add gradient and texture only after the silhouette works.
6. Animate attachments or texture flow only if motion improves the read.

## Debugging

Invisible Beam: check both attachments are assigned and descend from Workspace. Wrong bend: inspect attachment orientation and curve sizes. Flat or edge-on appearance: review camera angle and `FaceCamera`. Jagged curve: increase segments only as much as needed.
