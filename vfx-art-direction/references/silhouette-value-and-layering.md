# Silhouette, value hierarchy, depth and camera composition

## Silhouette-first method
1. Build the primary shape in plain white/grey.
2. Test it against bright and dark backgrounds.
3. Test front, side and oblique views.
4. Reduce the form to a thumbnail or small on-screen size.
5. Only after the shape reads, add material and motion layers.

If the effect becomes understandable only after glow or texture is enabled, the base form is not finished.

## Shape vocabulary
- **Radial:** pulse, ring, area cue, source-centred burst.
- **Directional:** travel, transfer, aim/flow cue.
- **Enclosing:** shell, shield, containment, active boundary.
- **Flowing:** stream, mist, ribbon, drifting field.
- **Fragmented:** sparks, motes, stylised chips, short-lived accents.
- **Volumetric:** custom mesh/parts when stable 3D mass is required.

These are design options, not fixed gameplay meanings.

## Value hierarchy
A typical hierarchy:
1. focal shape or confirmed event;
2. support shape explaining direction or depth;
3. low-contrast material texture;
4. very brief accent.

Do not make all layers equally bright, opaque or large. Preserve open space between the main form and secondary accents.

## Depth and occlusion
- Avoid transparent layers stacked at nearly the same depth unless their overlap is intentional.
- Check effect visibility over the target character and level geometry.
- Use ZOffset only for a deliberate particle render-order correction; do not use it as a general geometry-placement fix.
- Ensure world-space effects do not clip through surfaces unexpectedly.
- Review camera-facing projections from different angles.

## Lighting discipline
ParticleEmitter LightEmission affects blending; it is not a world light source. LightInfluence controls environmental lighting influence. Use a real PointLight/SpotLight only when nearby geometry must actually illuminate, and control range, brightness, shadows and lifetime.

## Camera and scale tests
Inspect actual first/third-person field of view, close range and maximum useful distance, standard camera movement and character animation, crowded backgrounds, and multiple copies of the effect at once.

## Pass/fail
Pass when the main contour stays recognisable, no decorative layer steals focus, and the effect remains readable without bloom. If it fails, simplify overlap and contrast before increasing brightness.