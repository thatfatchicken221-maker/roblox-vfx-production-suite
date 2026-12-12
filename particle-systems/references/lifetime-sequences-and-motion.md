# Lifetime sequences and particle motion

## Lifetime curve design

ParticleEmitter Size, Transparency, and Color use sequence keypoints evaluated over each particle's individual lifetime.

- **Size:** use a controlled growth, hold, or shrink pattern. Avoid a large initial jump unless the design needs a pop.
- **Transparency:** fade in only when necessary, preserve the readable middle, then fade out before the particle becomes clutter.
- **Color:** use a small gradient to communicate heat, magic, atmosphere, or material. More colour stops do not automatically improve the effect.

## Motion design

- **Speed:** choose the initial velocity range.
- **SpreadAngle:** controls directional variation around the emission direction.
- **Acceleration:** global-axis acceleration during the particle lifetime.
- **Drag:** slows particle motion over time.
- **VelocityInheritance:** transfers some source velocity to new particles.
- **LockedToPart:** makes particles move rigidly with the source. Use only when the effect should remain attached.

## Avoid conflicting motion

Do not combine high speed, extreme spread, strong acceleration, long lifetime, and large size without a specific reason. The result often becomes visually noisy and harder to optimise.

## Test methodology

1. Temporarily use a plain texture or simple shape.
2. Tune direction and motion first.
3. Tune lifetime and sequence curves.
4. Add the final texture and colour.
5. Test while the source object moves and rotates.
6. Confirm that disabling the emitter stops new particles while existing particles fade naturally.
