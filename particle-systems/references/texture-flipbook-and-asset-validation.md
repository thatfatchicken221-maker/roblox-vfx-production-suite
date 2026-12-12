# Particle texture, flipbook, and asset validation

## Texture design

Create or select a texture for a specific role: soft glow, sharp spark, wisp, dust fleck, stylised star, ring, streak, or abstract material fragment.

- Keep the important artwork inside a safe region.
- Inspect alpha edges on both bright and dark backgrounds.
- Avoid visible square borders, accidental halos, and excessive transparent padding.
- Maintain consistent edge treatment across textures in one effect family.
- Verify asset ownership and permissions before publishing.

## Flipbook layout

A flipbook is a sprite sheet whose frames animate over the particle's lifetime. Configure the layout to match the actual uploaded sheet:
- Grid2x2: 4 frames;
- Grid4x4: 16 frames;
- Grid8x8: 64 frames;
- Custom: use FlipbookSizeX and FlipbookSizeY for the grid dimensions.

The texture dimensions must be an exact multiple of the selected frame grid. Inspect the FlipbookIncompatible property/error when Studio reports a mismatch.

## Flipbook modes

- **Loop:** repeats the frame sequence.
- **OneShot:** plays once across the particle's lifetime; the configured framerate does not drive it like the other modes.
- **PingPong:** plays forward then backward.
- **Random:** chooses frames randomly and can blend between them for organic variation.

FlipbookFramerate has a documented maximum of 30 FPS. FlipbookBlendFrames controls whether frames crossfade. FlipbookStartRandom chooses a random start frame per particle.

## Art and layout review

- Inspect the entire sheet at 1:1 scale.
- Confirm equal frame dimensions and alignment.
- Keep critical shapes away from cell edges to prevent bleed.
- Check alpha on both light and dark backgrounds.
- Verify the sheet in Studio; a correct PNG alone does not prove correct flipbook playback.
- Keep filenames/version labels organised and avoid duplicate near-identical texture assets.

## Acceptance

The frame order, timing, edges, and texture mode match the intended motion. No frame seams or unintended empty cells appear during playback.