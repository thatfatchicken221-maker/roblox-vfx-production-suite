# Beam geometry, curvature, and property design

## Required topology

A Beam connects two Attachments through its Attachment0 and Attachment1 properties. The Beam and both endpoint Attachments must be descendants of Workspace for the Beam to render. A common hierarchy is:

```text
Workspace
└── EffectRoot
    ├── StartAnchor
    │   └── BeamStart
    ├── EndAnchor
    │   └── BeamEnd
    └── EnergyBeam
```

For a moving effect, parent or update the anchors deliberately. Avoid a Beam whose endpoints are still attached to deleted or streamed-out objects.

## Cubic Bézier shape

Roblox Beams use a cubic Bézier curve with four conceptual control points:
- P0: Attachment0 world position.
- P1: CurveSize0 studs along the positive X direction of Attachment0.
- P2: CurveSize1 studs along the negative X direction of Attachment1.
- P3: Attachment1 world position.

Attachment orientation affects the curve. Moving only positions may not produce the expected bend when the local axes are not aligned.

## Property decision guide

| Property | Design purpose | Review |
|---|---|---|
| Width0 / Width1 | Start/end thickness | Clear contour and taper |
| CurveSize0 / CurveSize1 | Curvature control | No accidental kink |
| Segments | Curve smoothness | Smooth enough at target distance |
| FaceCamera | Camera-facing projection | Check side views |
| Color / Transparency | Value and gradient over length | Focal point remains visible |
| Texture / TextureMode | Pattern mapping | No stretched or crowded repetition |
| TextureLength / TextureSpeed | Repetition and motion | Directional flow supports travel |
| LightEmission / LightInfluence | Blend and environment response | Avoid washed-out appearance |

## Reliable tuning order

1. Assign both attachments and confirm the Beam renders.
2. Set width with a plain colour.
3. Tune curve size and endpoint orientation.
4. Check from at least three camera angles.
5. Add colour and transparency gradients.
6. Add texture and speed only when it improves motion or material identity.
7. Tune Segments after the shape is established.

## Troubleshooting

- Invisible Beam: inspect both attachment assignments, hierarchy, and Workspace ancestry.
- Wrong bend: inspect attachment orientation and both CurveSize values.
- Flat or edge-on appearance: test FaceCamera and view angle.
- Stretched texture: review TextureMode and TextureLength.
- No visible flow: animate TextureSpeed or endpoints intentionally; texture scrolling is not endpoint motion.
- Jagged curve: raise Segments only as much as the camera requires.