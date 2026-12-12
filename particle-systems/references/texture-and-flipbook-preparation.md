# Particle texture and flipbook preparation

## Texture requirements

Use a clean transparent image designed for the particle's intended silhouette. Keep the important artwork inside the safe region and avoid unnecessary transparent padding that wastes the rendered quad area. Use a consistent edge treatment so particles do not show obvious square borders.

## Texture families

Useful texture roles include soft radial gradients, sharp streaks, simple sparks, smoke wisps, dust flecks, rings, stylised stars, and hand-authored abstract shapes. Choose one visual language per effect family; do not mix unrelated stock-looking textures.

## Flipbooks

A flipbook animates frames in a sprite sheet. Match the ParticleEmitter flipbook layout and frame dimensions to the actual texture sheet. Confirm the start-random option, framerate range, and blend behaviour intentionally. Incorrect layout settings can display frame seams or the wrong tile.

## Asset review

- Inspect the full sheet at 1:1 scale.
- Confirm even cell dimensions and consistent frame alignment.
- Keep key shapes away from cell edges to prevent visible bleed.
- Check alpha edges over both light and dark backgrounds.
- Verify texture ownership and permission before using uploaded assets.
- Preview in Studio; do not infer correct playback from the source PNG alone.

## Avoid

Do not use a spritesheet with captions, watermarks, random symbols, or unwanted text. Avoid a large number of unique texture IDs for effects that could share a small, coherent texture family.
