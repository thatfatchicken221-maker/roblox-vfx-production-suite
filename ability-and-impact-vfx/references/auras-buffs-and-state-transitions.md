# Auras, buffs, and state transitions

## Persistent-state design

An aura or buff communicates an ongoing state. Give it:
- an unmistakable but restrained silhouette;
- a stable attachment/anchor strategy;
- a consistent palette and rhythm;
- a defined start transition;
- a low-noise loop;
- a defined end transition.

Different states should differ in shape, rhythm, or value as well as colour.

## Attachment and ownership

Attach character effects to the intended body part or Attachment on the current character. Track which character owns the effect. On character replacement or removal, stop emitters, disable Beams, stop Trails, cancel tweens, disconnect event listeners, and clean up temporary instances.

## State transitions

When a state begins, create or enable the effect once. Do not rebuild all instances every frame. While active, animate only the properties that need motion. When the state ends, stop new emission and remove persistent components. Let short-lived particles fade only if their lifetime is intended to finish naturally.

## Performance

Auras multiply across players. Test with the expected number of visible characters. Provide a reduced version that keeps the state readable while lowering particle density, layers, and light usage.

## Avoid

- constant high-rate emission;
- multiple equally bright rings;
- effects anchored to a character that no longer exists;
- colour-only state differences;
- visual state that remains after the gameplay state expires;
- heavy loops when a single enabled/disabled state or tween is enough.

## Acceptance

State onset and expiry are visible, the visual follows the correct owner, and multiple simultaneous auras remain distinguishable without dominating the scene.