# Silhouette, value hierarchy, and effect layering

## Design the large read first

Start with the effect's outer contour and central mass. Temporarily remove colour gradients, textures, transparency tricks, and glow. If the shape is not recognisable, refine the silhouette before polishing materials.

### Shape vocabulary

- **Radial:** pulses, impact rings, source-centered bursts, area feedback.
- **Directional:** travel, transfer, movement, aiming cues, energy flow.
- **Enclosing:** shields, containment fields, protected states, portals.
- **Flowing:** mist, ribbons, streams, wind, liquid-like motion.
- **Fragmented:** stylised sparks, chips, geometric motes, short-lived accents.
- **Layered shell:** staged reveal, barrier, outer/inner state, containment.

These are design options, not fixed meanings. Match the game's established visual language.

## Value hierarchy

Give the eye a clear order:
1. focal shape or event;
2. supporting form that explains direction or depth;
3. low-contrast texture or atmosphere;
4. brief accent at the peak.

Do not make every layer equally bright, opaque, or large. Avoid placing all elements on the same depth plane.

## Negative space

Preserve an open region around the focal subject when possible. Reduce overlap, opacity, size, or layer count before adding more brightness. A shape that reads as a single luminous mass usually needs fewer elements and stronger spacing.

## Contrast tests

Review against:
- bright sky or light surfaces;
- dark indoor scenes;
- busy terrain and foliage;
- avatars and accessories with similar colours;
- multiple simultaneous effects.

Use shape, outline, motion, and value to maintain readability when colours blend into the background.

## Glow discipline

ParticleEmitter LightEmission changes texture blending; it does not illuminate nearby world geometry. LightInfluence controls how much environment lighting affects particles. Use an actual Light instance only when local world illumination is required, and keep its lifetime, range, and number controlled.

## Acceptance

The primary form is identifiable at the target camera distance, the supporting layers remain subordinate, and removing any layer either reduces meaningful information or improves readability.