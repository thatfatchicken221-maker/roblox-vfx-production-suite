# Timing, rhythm, and motion grammar

## Phase structure

A useful ability or feedback effect may have:

1. **Anticipation:** a brief gather, pulse, or directional cue.
2. **Action:** the main movement, release, or state change.
3. **Peak:** the clearest silhouette or strongest contrast.
4. **Decay:** a controlled fade, drift, or breakup.

Not every effect needs all four phases. A quick confirmation sparkle may be a single burst and short fade.

## Motion rules

Give each layer one motion purpose: expand, contract, orbit, travel, flicker, trail, drift, or settle. Avoid random motion on every axis unless the effect represents turbulence. A clear main direction improves readability.

## Use Roblox timing tools appropriately

Use TweenService for deterministic property interpolation on compatible properties. Use ParticleEmitter sequences for per-particle changes over particle lifetime. A Beam or Trail has its own geometry and lifetime behaviour; do not assume it uses a particle sequence.

## Pacing checks

- The focal moment should occur when the player needs the information.
- Anticipation should not delay urgent feedback.
- Decay should not outlast its gameplay meaning.
- Repeated effects should not become a constant visual wall.
- In multiplayer, avoid timing differences that make important feedback misleading.

## Polish pass

Review at normal playback speed first. Slow motion is useful for inspecting a problem but should not be the only reason an effect appears polished.
