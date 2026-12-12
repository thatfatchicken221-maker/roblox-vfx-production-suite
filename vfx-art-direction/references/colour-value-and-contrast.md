# Colour, value, and contrast for game VFX

## Build a palette with roles

Choose a primary hue that identifies the effect family, a secondary hue that supports depth/material, and one accent for the focal instant. Keep the accent rare enough to matter.

## Value hierarchy

Colour alone is not enough. Separate the effect from its background using brightness, opacity, size, and edge definition. Test the effect over the darkest and brightest common environment surfaces.

## Glow discipline

Roblox particle properties such as LightEmission and LightInfluence affect particle blending and environmental-light response; they do not make a particle emitter illuminate the world. Use a PointLight or other actual light source when environmental illumination is required, and keep its range and lifetime limited.

Do not set every layer to maximum brightness. Use a bright core, a softer body, and a low-contrast outer layer only when the design needs them.

## Readability safeguards

- Preserve a visible outer contour at the target camera distance.
- Avoid red/green or other colour-only distinctions when shape or value can also distinguish states.
- Do not make important gameplay feedback dependent on subtle hue differences alone.
- Keep flashes brief and avoid persistent full-screen brightness that obscures play.

## Palette review

Capture the effect against a representative scene. If the focal layer disappears, adjust value or contour first; do not automatically increase saturation and glow across all layers.
