# Lifetime sequences and particle motion

## Lifetime-based sequences
ParticleEmitter Size, Transparency and Color sequences are sampled across each particle's own lifetime from 0 to 1.

A useful starting pattern:
- 0.0: birth/fade-in;
- 0.1–0.25: growth or initial burst;
- 0.3–0.75: readable hold;
- 0.8–1.0: fade, shrink or dissolve.

This is a scaffold, not a fixed curve. A spark may peak immediately; drifting dust may hold a stable size then fade near the end.

## Motion properties
- **Speed:** random initial velocity selected on emission.
- **SpreadAngle:** directional variance around the emission direction.
- **Acceleration:** global-axis acceleration; affects active and future particles.
- **Drag:** reduces motion over time.
- **VelocityInheritance:** transfers source velocity to new particles.
- **LockedToPart:** keeps active particles moving with their source.
- **WindAffectsDrag:** allows Workspace.GlobalWind to influence particles when Drag is above zero.

Do not combine extreme values of speed, spread, acceleration, lifetime and size without a specific reason.

## Orientation
Current ParticleOrientation modes include FacingCamera, FacingCameraWorldUp, VelocityParallel and VelocityPerpendicular.

Use FacingCamera for soft billboard shapes; use velocity alignment for streaks and directional fragments. Test moving camera views so particles do not unexpectedly become thin or edge-on.

## Rotation and Squash
Use Rotation and RotSpeed when the texture's orientation contributes to the visual. Squash can alter the particle's aspect along its motion. Check that stretched shapes still look intentional and do not read as accidental texture distortion.

## Looping motion
For continuously emitted particles, design the life of one particle and then inspect the entire system. Overlapping lifetimes can create density spikes, banding or visual clumping. Random envelopes should add controlled variation, not destroy silhouette consistency.

## Validation
Use a plain texture first. Tune motion and life sequences, then replace the texture. Disable secondary emitters to make sure the primary particle still communicates the intended material or direction.