# V4 Lifetime sequences, motion craft and controlled variation

## Author the full lifespan

ParticleEmitter Size, Transparency and Color sequences are sampled along each particle's normalized lifetime. Design the entire evolution, not only its birth appearance.

A useful sequence outline:
- **birth:** reveal smoothly or pop crisply by design;
- **formation:** expand, sharpen or become visible;
- **readable phase:** preserve the material/silhouette;
- **resolution:** fade, shrink, disperse or dissolve.

Use NumberSequence and ColorSequence keypoints with intent. Avoid accidental sudden jumps and overly complex curves. Keypoint changes should correspond to a real visual beat.

## Motion roles

- **Speed:** initial velocity selected at emission.
- **SpreadAngle:** variation around the emission direction.
- **Acceleration:** global-axis acceleration of active/future particles.
- **Drag:** reduces velocity over time.
- **VelocityInheritance:** transfers source velocity to particles when emitted.
- **LockedToPart:** makes active particles follow the source.
- **WindAffectsDrag:** lets Workspace.GlobalWind influence particle drag behaviour.

These properties are not interchangeable. Decide whether each particle belongs to the source, a moving path or the world.

## Orientation and texture stability

Current ParticleOrientation modes include FacingCamera, FacingCameraWorldUp, VelocityParallel and VelocityPerpendicular. Select based on the particle's geometry:
- soft billboard: usually camera-facing;
- streak/fragment: often velocity-aligned;
- ring/flat disc: test camera and world-up behaviour carefully.

Use Rotation/RotSpeed only where texture orientation contributes to material. Squash can accentuate direction, but excessive stretching distorts the texture and looks cheap.

## Controlled variation

Randomisation should create life without destroying art direction. Vary only selected dimensions—size, rotation, speed, hue/value or lifetime—inside a defined envelope. Do not randomise everything. Hero particles should retain a recognisable shape; atmosphere can vary more freely.

## Loop density

Inspect one particle, then inspect all overlapping lifetimes. Watch for density waves, clumps, bands and sudden spikes. Rate, lifetime, emission shape and source motion combine to create the final field.

## Validation

Use a neutral test texture first. Approve orientation, silhouette and motion before applying the final texture/flipbook. Review against multiple background values and at actual game camera distance.
