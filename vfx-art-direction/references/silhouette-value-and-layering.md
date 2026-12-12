# V4 Silhouette, value, depth and premium layer construction

## Hero-shape discipline

A premium effect has a recognisable primary form before it has decoration. Build the hero silhouette as a simple greybox first. It may be radial, directional, enclosing, flowing, fragmented or volumetric, but it must have intentional proportions and negative space.

Review at:
- thumbnail scale;
- intended gameplay distance;
- first-person and third-person camera;
- front, side and oblique angles;
- bright, dark and busy backgrounds.

If the hero disappears when glow and texture are disabled, redesign the shape instead of increasing brightness.

## Shape and structure

Prefer designed variation over repeated generic circles. Use controlled asymmetry, taper, interruption, scale contrast and silhouette rhythm. Secondary geometry should explain the main form: a shell can communicate containment, a narrow arc can define direction, and a segmented ring can imply an active boundary. Do not add these forms unless their role is clear.

## Value hierarchy

Organise the image into a few deliberate value levels:
1. focal hero region;
2. structural support;
3. low-contrast atmosphere/material detail;
4. a short accent at the peak.

Do not make all layers white, fully opaque or equally bright. Protect dark separation around the hero so its contour remains visible.

## Depth architecture

Design in spatial planes:
- foreground accent only when it adds perspective;
- hero/core occupies the primary focal plane;
- mid-layer structure frames or reinforces it;
- far particles/atmosphere add scale without filling every gap.

Use offset, scale variation and motion parallax intentionally. Avoid stacking multiple transparent surfaces at nearly identical depth. Check intersections with the character, map geometry and camera clipping.

## Material readability

The silhouette should suggest material even before texture:
- crystal/glass: crisp planes, facets, edge highlights and controlled transparency;
- energy: directional flow, coherent core, controlled breakup;
- mist: soft contour, low contrast, slow drift and density variation;
- liquid: continuous mass, cohesive surface and deliberate splash shapes;
- metal: stable hard forms and controlled highlight zones.

These are broad visual cues, not shader guarantees. Implement only with Roblox properties and assets that actually exist.

## Light discipline

LightEmission changes particle blending; it does not light the world. Use a real PointLight/SpotLight only where surrounding geometry should respond. Keep the light selective, short-lived and limited in range. Do not turn every particle into a light source.

## Pass/fail

Pass only when the hero reads without polish, support layers create depth rather than clutter, and the complete result remains composed against real gameplay backgrounds. If it fails, remove layers and fix value separation before adding visual intensity.
