# Lifetime sequences and motion design

## Think in normalized lifetime

ParticleEmitter Size, Transparency, and Color use sequences from 0 to 1 across each particle's own lifetime.

A useful baseline:
- **0.0:** clear initial shape or fade-in;
- **0.1–0.3:** growth or first visible movement;
- **0.4–0.7:** stable readable body;
- **0.8–1.0:** controlled fade or shrink.

This is a design example, not a required curve. A sharp spark may peak immediately; a drifting mote may stay stable until its final fade.

## Property roles

- **Size:** defines growth, hold, shrink, or a deliberate pop.
- **Transparency:** controls entry, readable hold, and exit.
- **Color:** supports material identity or a controlled energy shift.
- **Rotation/RotSpeed:** use only when visible rotation improves the design.
- **Speed/Acceleration/Drag:** define initial motion and later change.
- **VelocityInheritance:** transfers source motion into newly emitted particles.
- **LockedToPart:** keeps already-emitted particles rigidly attached to the source.

Do not combine maximum size, speed, spread, lifetime, and opacity without a reason. That often creates visual noise and more active particles.

## Orientation choice

Use the current ParticleEmitter Orientation enum:
- FacingCamera for typical billboard particles;
- FacingCameraWorldUp when world-up rotation should remain stable;
- VelocityParallel or VelocityPerpendicular when the texture should follow motion.

Test on a moving camera. A texture that reads from one view may look like a line or disappear from another.

## Design iteration

1. Use a plain circle or simple texture.
2. Tune source direction and speed.
3. Tune lifetime and acceleration/drag.
4. Tune Size/Transparency/Color sequences.
5. Add final texture and rotation.
6. Test the same emitter on a moving source.
7. Verify the effect still reads after disabling any secondary emitter.

## Acceptance

The particle has a clear birth, useful visual middle, and intentional end. Its motion does not contradict the effect's direction, and the sequence remains legible at normal playback speed.