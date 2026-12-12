# Pooling, quality tiers and real profiling

## Optimise in the correct order
1. Remove decorative layers with no unique visual job.
2. Reduce overlapping semi-transparent surfaces.
3. Reduce unnecessary ParticleEmitter Rate and Lifetime.
4. Reuse texture/mesh assets rather than uploading near-identical copies.
5. Reduce dynamic lights, property writes and effect instances.
6. Only then consider pooling frequent templates.

## Pool reset contract
Before returning an effect to a pool:
- disable every ParticleEmitter and clear particles if required;
- disable every Beam;
- disable and clear every Trail;
- cancel and forget tweens;
- disconnect all per-use connections;
- reset transforms and attachment offsets;
- restore modified properties and attributes;
- clear owner/player references;
- verify no prior visual segments or particles remain;
- set the template to a known dormant state.

A clone/destroy path is preferable when an effect is rare or reset correctness is uncertain.

## Quality tiers
- **Full:** intended authored layers and texture detail.
- **Reduced:** lower supporting particle density, fewer redundant layers, restrained light/texture detail.
- **Minimal:** primary silhouette plus essential state cue.

Do not remove the visual element that communicates the gameplay event. Expose quality as an intentional configuration, not a random frame-by-frame degradation.

## Profiling method
1. Define test scene, device class, graphics level and expected player/effect count.
2. Capture a baseline with VFX disabled or with a known control.
3. Re-enable one effect family at a time.
4. Use Studio Render Stats to inspect Timing/draw calls.
5. Use MicroProfiler to inspect frame-time spikes and engine tasks.
6. Test peak overlap, not only average activity.
7. Change one factor at a time and record the result.

Roblox documentation notes that particles, decals and textures can add draw-call overhead; transparency overdraw and frequent ParticleEmitter property changes can also be costly. Profile before assuming the bottleneck is script CPU.

## Evidence record
Record test scene, client device, graphics level, visible character count, simultaneous effect count, frame-time/draw-call observations, quality tier and before/after changes. Never claim a percentage gain without repeatable measurements.