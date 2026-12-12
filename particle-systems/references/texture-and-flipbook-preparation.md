# Particle texture and flipbook production

## Texture requirements
Use a texture for one clear role: soft disc, sharp spark, streak, smoke wisp, dust fleck, ring, abstract shape, or custom material fragment.
- Keep essential artwork inside a safe cell region.
- Inspect alpha edges on both dark and bright backgrounds.
- Avoid unintended square outlines, black fringes, bright halos and oversized transparent padding.
- Keep edge treatment consistent across an effect family.
- Verify asset ownership, moderation status and usage permission.

## Flipbook layout
A flipbook is a sprite sheet animated across a particle's lifetime. Built-in layouts include:
- Grid2x2 = 4 frames;
- Grid4x4 = 16 frames;
- Grid8x8 = 64 frames;
- Custom = FlipbookSizeX columns and FlipbookSizeY rows.

The sheet dimensions must be exact multiples of the selected layout. Check FlipbookIncompatible in Studio when the sheet fails validation.

## Flipbook modes
- **Loop:** repeats the sequence.
- **OneShot:** traverses frames once across the particle lifetime. FlipbookFramerate does not control OneShot playback; the lifetime is divided across frames.
- **PingPong:** traverses forward then backward.
- **Random:** chooses frames in random order and blends between them.

FlipbookFramerate has a documented maximum of 30 FPS. FlipbookBlendFrames controls crossfade between frames. FlipbookStartRandom chooses a random initial frame.

## Authoring and QA
1. Create equal-sized frames with consistent camera and object scale.
2. Keep important artwork away from cell edges.
3. Use a consistent pivot/centre across all frames.
4. Check the entire sheet at 1:1 scale.
5. Preview alpha edges on bright and dark backgrounds.
6. Confirm the grid and mode in Studio.
7. Inspect animation at normal gameplay speed.

Do not use captions, watermarks, random symbols, cell labels or accidental empty frames in a production sprite sheet.

## Failure diagnosis
- Wrong tile order: rebuild the sheet using consistent frame numbering.
- Visible seams: fix cell alignment and edge bleed.
- Wrong animation speed: inspect Mode; OneShot uses particle lifetime rather than FlipbookFramerate.
- Incompatible texture: verify sheet dimensions against layout.
- Unclear result: test a simpler static texture before debugging the flipbook.