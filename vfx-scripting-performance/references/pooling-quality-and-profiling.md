# Pooling, quality tiers, and profiling

## Optimise in the right order

1. Remove visual layers that do not communicate information.
2. Reduce overlapping emitters, Beams, Trails, and dynamic lights.
3. Lower unnecessary Rate and Lifetime.
4. Reuse a coherent texture set.
5. Avoid per-frame property writes and per-effect event connections.
6. Only then consider pooling frequent repeated templates.

## Pooling contract

A pooled effect must be reset completely before reuse:
- disable all emitters and Beams;
- disable and Clear Trails;
- clear particles if immediate reset is required;
- cancel and discard tweens;
- disconnect per-use connections;
- reset transforms and attachment offsets;
- restore every modified property to its template value;
- clear references to the previous owner;
- ensure no previous particles or segments remain visible.

Do not pool an effect whose internal state cannot be reset and verified. A simple clone/destroy path is safer for rare effects.

## Quality tiers

Define tiers by preserving the primary gameplay read:
- **Full:** complete authored layers and intended texture quality.
- **Reduced:** fewer secondary particles, less overlap, limited light usage.
- **Minimal:** primary silhouette and essential state cue only.

Avoid arbitrary global numeric promises. Set values through measurement on the target device classes and expected player count.

## Profile real scenes

Test the busiest expected moment, not an empty Baseplate. Observe frame time, memory, draw-call pressure, active instances, emitter count, and visible overlap. Particles, textures, decals, and frequent ParticleEmitter property changes can add rendering cost.

## Evidence record

Record:
- device class and graphics setting;
- scene and lighting;
- visible character count;
- simultaneous effect count;
- effect version and quality tier;
- observed frame-time/visual symptoms;
- change made and before/after result.

Do not claim a percentage performance gain unless measured under repeatable conditions.