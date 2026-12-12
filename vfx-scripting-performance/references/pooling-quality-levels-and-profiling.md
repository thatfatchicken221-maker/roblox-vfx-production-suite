# Pooling, quality levels, and profiling

## Optimise in the right order

1. Remove visual layers that do not communicate anything.
2. Reduce unnecessary particle Rate and Lifetime.
3. Reduce overlapping emitters and lights.
4. Reuse a small coherent texture set where practical.
5. Avoid frequent changes to many ParticleEmitter properties.
6. Only then consider pooling frequently reused templates.

## Pooling discipline

A pooled effect must be reset before reuse: disable emitters, clear Trails, disable Beams/lights, cancel tweens, disconnect connections, clear owner references, reset transforms, and restore default properties. Do not return an effect to the pool while old particles or Trail segments are still visible unless that behaviour is intentionally supported.

## Quality tiers

Create visual tiers by removing secondary layers, reducing emission density, shortening distance visibility, or simplifying texture detail. Preserve the primary silhouette and gameplay message in every tier. Do not make lower-end devices lose essential state feedback.

## Profile real situations

Test busy scenes with the expected number of players and simultaneous effects. Inspect frame time, memory, draw-call pressure, active Instances, and the worst overlapping moment. An empty test place is not a representative performance test.

## Evidence

Record device class, scene conditions, number of visible characters/effects, observed hitch or frame-rate symptoms, and the change made. Avoid claiming a fixed performance gain without measurement.
