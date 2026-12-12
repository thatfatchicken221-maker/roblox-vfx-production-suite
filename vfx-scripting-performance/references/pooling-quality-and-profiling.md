# V4 Pooling, quality tiers and measured profiling

## Optimise the image, not only the instance count

Begin with visual analysis. Remove redundant layers, unnecessary transparency overlap and dynamic lights before reducing the hero form. A reduced effect must still look intentionally designed, not like the full effect with random pieces missing.

## Quality tier contract

- **Full:** complete authored hero, structural, atmospheric and accent layers.
- **Reduced:** preserve hero and structural read; simplify atmosphere, secondary particles, texture complexity and optional lights.
- **Minimal:** preserve the primary silhouette and essential gameplay state; remove optional detail.

Choose settings by target devices and real measurements. Do not promise universal particle counts or frame rates.

## Pooling decision

Pool only when profiling shows frequent clone/destroy churn is material. Cloning is often safer for rare cinematic effects. Pooling a complicated effect that cannot be reset perfectly creates visual leaks and state bugs.

## Pool reset checklist

Before returning to the pool:
- disable continuous emitters and Beams;
- disable and Clear Trails;
- Clear particles if immediate reuse requires it;
- cancel and discard tweens/tasks;
- disconnect per-use connections;
- reset transforms, attachments and owner references;
- restore every changed property to template defaults;
- restore visibility, Enabled states and attributes;
- ensure no previous particles/segments remain;
- return the instance only after reset is complete.

Never return an effect to the pool while it can still be seen or updated by the prior owner.

## Profile representative load

Test the busiest expected gameplay moment, not an empty Baseplate. Record:
- device class and graphics quality;
- camera mode and test scene;
- visible player count;
- simultaneous effect count and quality tier;
- frame time and any spikes;
- memory/instance growth;
- draw-call or transparency-overdraw symptoms;
- script/update work and unnecessary property writes.

Use Studio Render Stats and MicroProfiler. Change one major cost source at a time and compare under repeatable conditions.

## Practical optimisation order

1. Remove effects/layers without a unique communication role.
2. Reduce large transparent overlap and redundant ribbons.
3. Reduce optional emitter Rate, Lifetime or burst peaks.
4. Reduce dynamic light count/range and expensive secondary detail.
5. Reuse a coherent texture set and avoid needless texture variants.
6. Avoid per-frame property writes and one update connection per particle/effect.
7. Consider pooling only after measuring.

## Evidence requirement

Record before/after values, exact test conditions and visual trade-offs. Do not claim a percentage gain without repeatable measurement. Never sacrifice the hero silhouette first if optional detail can be reduced.
