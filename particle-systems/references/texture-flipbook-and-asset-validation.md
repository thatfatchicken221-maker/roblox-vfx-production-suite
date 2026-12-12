# V4 Texture, flipbook craft and asset validation

## Texture as a designed material

Choose a texture for a specific role: soft volume, sharp spark, energy streak, crystal chip, dust, ring fragment, wisp or another intentional surface. A high-resolution texture is not automatically good; clean alpha edges, correct contrast and shape at actual on-screen size matter more.

Review:
- silhouette at target distance;
- alpha fringe on bright and dark backgrounds;
- transparent padding and visible square edges;
- edge sharpness and pixel density;
- whether texture contrast competes with the hero shape;
- consistency with the rest of the effect family.

Avoid stock-looking repeated sprites and generic radial glow textures as the only visual layer.

## Flipbook layout

A flipbook is a sprite sheet whose frames animate over a particle's lifetime. Match the Studio configuration to the uploaded image:
- Grid2x2: 4 frames;
- Grid4x4: 16 frames;
- Grid8x8: 64 frames;
- Custom: set FlipbookSizeX and FlipbookSizeY to the actual grid.

Frame cells must be equal size and aligned. Inspect the full sheet at 1:1 scale and keep critical art away from cell boundaries to prevent bleed.

## Playback modes and timing

- Loop repeats the frame sequence.
- OneShot plays once across the particle lifetime.
- PingPong plays forward and backward.
- Random selects frames in random order.

Use FlipbookFramerate, FlipbookBlendFrames and FlipbookStartRandom deliberately. Verify current property behaviour and supported options in Studio/API before relying on exact playback assumptions. Creator Hub documents a maximum flipbook framerate of 30 FPS.

## Premium animation tests

Watch the full particle lifespan at normal speed and slowed diagnostic speed. Look for:
- frame popping;
- seams or inconsistent cell alignment;
- sudden scale changes unrelated to animation;
- flicker from inconsistent alpha;
- motion that fights particle velocity;
- texture detail that disappears at normal camera distance.

## Asset governance

Use assets the project owns or has permission to use. Track asset ID, source, author/permission, resolution, intended role, version and dependency. Verify the actual uploaded asset and playback in Studio. A locally correct PNG does not prove that the uploaded Roblox asset is available or configured correctly.

## Acceptance

The texture communicates material, animates cleanly, keeps consistent edge treatment, and has no unintended borders, empty frames or visual seams.
