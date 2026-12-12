# V4 Beam geometry, curvature and line styling

## Topology

A Beam joins Attachment0 and Attachment1. The Beam and both attachments must be descendants of Workspace to render. Use a named effect root and keep endpoint anchors easy to inspect.

## Cubic curve model

The curve uses four conceptual Bézier points:
- P0: Attachment0 world position;
- P1: offset from P0 along Attachment0's positive X direction by CurveSize0;
- P2: offset from P3 along Attachment1's negative X direction by CurveSize1;
- P3: Attachment1 world position.

The attachment orientations determine the tangent directions. Adjust their orientation before making arbitrary CurveSize changes.

## V4 path hierarchy

For a layered energy path, decide:
- **hero path:** owns direction and main silhouette;
- **support path:** adds depth, width contrast or a second movement rhythm;
- **accent path:** brief high-contrast pulse or edge detail.

Each path needs a different job. Several identical Beams do not create premium depth.

## Property design matrix

| Property | Main purpose | Quality question |
|---|---|---|
| Width0 / Width1 | Start/end width | Is the taper intentional? |
| CurveSize0 / CurveSize1 | Curve control | Does the path flow naturally? |
| Segments | Curve sampling/smoothness | Is it smooth at target distance? |
| FaceCamera | Projection behaviour | Does it remain readable from moving views? |
| Color / Transparency | Value/colour along path | Is the focal zone clear? |
| Texture / TextureMode | Pattern mapping | Is the pattern clean and not stretched? |
| TextureLength / TextureSpeed | Repetition and flow | Does movement reinforce path direction? |
| LightEmission / LightInfluence | Blend response | Are details retained on bright/dark backgrounds? |

Ensure Segments is sufficient for the number of Color/Transparency keypoints and the smoothness required at the intended camera distance. Do not raise it without a visual reason.

## Tuning order

1. Set endpoints and confirm render.
2. Establish path and tangent directions.
3. Set width and taper.
4. Tune curve and review multiple angles.
5. Add value/color/transparency hierarchy.
6. Add texture flow only when it enhances material or travel.
7. Tune segment count for actual quality needs.

## Troubleshooting

- Flat/edge-on: compare FaceCamera and the view direction.
- Wrong bend: inspect endpoint local X axes and CurveSize.
- Jagged: inspect curve complexity and Segments.
- Texture crowded/stretched: correct TextureMode and TextureLength.
- Direction unclear: move endpoints or tune TextureSpeed intentionally; texture scroll alone is not object travel.
