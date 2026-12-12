# ParticleEmitter property and budget matrix

Use this as a decision guide. There is no universal property preset for every VFX style.

## Design matrix

| Design question | Main controls | Validation |
|---|---|---|
| Where do particles appear? | Parent, Attachment, Shape, ShapeStyle | Spawn position and volume |
| Which way do they travel? | EmissionDirection, SpreadAngle, Speed | Main direction and cone |
| How do they move? | Acceleration, Drag, VelocityInheritance | Arc, drift, deceleration |
| How long are they visible? | Lifetime | Readability and concurrency |
| How dense is it? | Rate or Emit(count) | Peak simultaneous count |
| How do they evolve? | Size, Transparency, Color | Start, peak, fade |
| How do they orient? | Orientation, LockedToPart | Camera and source motion |
| How do they blend? | LightEmission, LightInfluence | Bright/dark scene contrast |
| How does texture animate? | FlipbookLayout, Mode, Framerate | Correct frame order and sheet |

## Burst versus continuous

- Continuous ambience or an aura: Enabled true with an intentional Rate; switch Enabled off when the state ends.
- One-shot burst: set Rate to zero and call Emit(count) on the event.
- Hybrid: a brief burst plus a low-rate tail, with separate clearly named emitters and stop logic.

Never leave a burst template accidentally running at a non-zero Rate.

## Estimate concurrency

For steady emission:

`N ≈ Rate × average Lifetime`

Example: a Rate of 12 particles/second with an average lifetime of 0.75 seconds gives roughly 9 concurrent particles for that emitter under steady conditions. Add every emitter and every overlapping player's effect for the scene estimate.

For a burst, count emitted particles and account for their lifetime and overlapping activations. Burst effects can produce a short peak much higher than the steady average.

## Performance discipline

- Reduce unnecessary layers before reducing silhouette quality.
- Lower Rate and lifetime together when density is too high.
- Reuse a coherent texture set; unique particle textures can add rendering cost.
- Avoid frequent property changes across many emitters.
- Do not use particles as a substitute for a clean Beam, Trail, or simple mesh form.
- Measure the busiest expected moment on target device classes.

## Common misunderstandings

- LightEmission is a blend property, not a world light.
- LightInfluence controls environmental lighting response.
- Changing Rate does not rewrite the lifetime or motion of already spawned particles.
- Changing Speed affects newly emitted particles; use Acceleration/Drag for ongoing motion.
- Disabled stops future emission; Clear removes active particles.