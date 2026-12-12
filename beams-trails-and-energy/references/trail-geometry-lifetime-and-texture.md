# Trail geometry, lifetime, and texture

## How a Trail records motion

A Trail connects two Attachments and records their positions as they move through the world. New ribbon segments are created between current and previous attachment positions. The spacing between the attachments influences ribbon width, so attachment placement is part of the art direction.

## Attachment placement

- Name the edges clearly, such as Trail_Left and Trail_Right.
- Keep attachment separation consistent with the intended ribbon width.
- Parent attachments to the moving object or rig component that should define the motion history.
- Avoid reparenting the attachments during an active Trail unless a visible break is intended.
- Confirm the local axes and orientation on the real animated rig.

## Lifetime and appearance

- Lifetime determines how long each segment remains.
- Color and Transparency can vary across the segment's age.
- WidthScale changes ribbon width through its lifetime.
- Texture, TextureMode, and TextureLength define texture appearance and mapping.
- FaceCamera changes the ribbon's presentation toward the camera; test both modes where the view angle varies.

A short lifetime creates a tight motion mark. A longer lifetime creates a longer history and can clutter the view. Choose based on movement speed and gameplay clarity.

## Start, stop, and clear

- Set Enabled true to record new segments.
- Set Enabled false to stop recording new segments.
- Existing segments normally remain until their lifetime expires.
- Call Clear() when all currently recorded segments must disappear immediately.
- When reusing a rig, wait for the prior ribbon to finish or Clear it before a fresh activation.

## Quality and debugging

- Gaps: check attachment separation and update continuity.
- Flat ribbon: adjust attachment orientation and spacing.
- Excessive smear: shorten Lifetime or constrain MaxLength.
- Sudden streak: inspect teleport/respawn movement and whether the Trail should be cleared.
- Wrong facing: compare FaceCamera on and off.
- Persistent segments after effect: disable new recording and confirm lifetime/clear policy.

## Acceptance

The Trail follows the intended motion, stays legible from the real camera, stops cleanly, and does not leave ribbons attached to a removed or replaced character.