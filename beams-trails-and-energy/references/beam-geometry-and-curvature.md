# Beam geometry, curvature and keypoint-aware resolution

## Topology contract
A Beam connects two Attachments. Its Attachment0 and Attachment1 must be set, and the Beam plus both attachments must be descendants of Workspace to render.

```text
Workspace
└── EffectRoot
    ├── StartAnchor
    │   └── Beam_Start
    ├── EndAnchor
    │   └── Beam_End
    └── MainBeam
```

## Cubic Bézier control points
Roblox Beam uses four conceptual points:
- P0 = Attachment0.WorldPosition.
- P1 = Attachment0.WorldPosition + Attachment0.WorldCFrame.RightVector × CurveSize0.
- P2 = Attachment1.WorldPosition - Attachment1.WorldCFrame.RightVector × CurveSize1.
- P3 = Attachment1.WorldPosition.

Attachment orientation affects the curve. Do not tune only the curve numbers while ignoring local attachment axes.

## Width and resolution
- Width0 and Width1 set endpoint widths.
- Segments controls the number of straight sections approximating the curve.
- Each segment can show only one transition between adjacent keypoints in Color and Transparency.
- A sequence with n keypoints therefore needs at least n−1 segments to display all transitions; use more only when needed for curvature/visual smoothness.

## Texture mapping
- TextureMode determines whether texture stretches or repeats across the Beam.
- TextureLength controls repetition/length according to the selected mode.
- TextureSpeed scrolls the texture along the Beam; it does not move the endpoints.
- Positive TextureSpeed moves from Attachment0 toward Attachment1; negative reverses direction.
- An unset or invalid texture can make the Beam appear as a solid surface.

## Reliable tuning order
1. Make the Beam visible with plain colour.
2. Verify endpoints and world-space placement.
3. Set widths.
4. Tune attachment orientation and curve size.
5. Set Segments for both smooth curve and Color/Transparency keypoints.
6. Add gradients.
7. Add texture and scrolling only when necessary.
8. Review FaceCamera and Lighting properties.

## Troubleshooting
Invisible: inspect Workspace ancestry and valid attachments.
Wrong bend: correct attachment orientation before changing CurveSize.
Gradient bands: increase Segments to at least keypoint-count minus one.
Overstretched texture: recheck TextureMode and TextureLength.
Visually flat ribbon: compare FaceCamera modes and inspect from side angles.