# Auras, buffs, and state transitions

## Continuous effects

Auras and status visuals communicate an ongoing state. Keep their particle rate, lifetime, size, and light restrained enough that several characters can be visible together. Use stable attachment points on the character rig.

## State changes

Different states should have distinct silhouette, animation rhythm, or value contrast—not colour alone. For example, a shield may use a containment shell while a speed state uses directional traces. These are visual metaphors; fit them to the game's style.

## Start and stop

When a state begins, create or enable the effect once. While active, do not rebuild all instances every frame. When the state ends, disable continuous emitters and beams, stop trails, clear temporary segments if needed, and let short-lived particles finish their designed fade.

## Respawn and character replacement

Track the character instance that owns the effect. Clean up when that character is removed or replaced. Never leave an aura anchored to an old rig.

## Performance

Auras multiply across players. Test with the expected number of visible characters, not just one character in an empty Baseplate. Provide a low-cost version that preserves the state cue.
