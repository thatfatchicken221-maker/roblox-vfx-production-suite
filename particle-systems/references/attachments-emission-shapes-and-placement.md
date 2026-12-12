# Attachments, emission shapes, and placement

## Choose a spawn anchor

Parent an emitter to a BasePart when the emission should cover its volume or surface. Parent it to an Attachment when the spawn point and orientation must be precise. For a character effect, use an attachment on the intended body part rather than a loose world position that will not follow the character.

## Shape selection

ParticleEmitter supports emission shapes such as Box, Sphere, Disc, and other documented shapes. Select the shape and surface/volume style that matches the intended form. Use shape partial settings only when they produce a clear directional or geometric result.

## Placement checks

- Put the attachment at the visual source, not merely at the part's origin.
- Check attachment orientation because emission direction and connected visual elements can depend on it.
- Avoid spawning particles inside opaque geometry unless the effect is intended to emerge from it.
- For moving sources, decide whether particles should inherit motion or remain locked to the source.
- Keep emitters and attachments named by purpose so later tuning is understandable.

## Quick Studio validation

Move and rotate the source. Check for particles spawning from the wrong side, clipping through geometry, or moving with the source when they should remain behind. Confirm the effect still reads from the intended camera angles.
