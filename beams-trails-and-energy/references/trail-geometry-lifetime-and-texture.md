# V4 Trail geometry, ribbon craft, lifetime and texture

## Understand the recorded ribbon

A Trail records the movement of two Attachments and joins their previous/current positions into ribbon segments. The Attachment separation defines the ribbon's cross-section. The recorded history is the visual; the Trail does not simulate a projectile.

## Build the ribbon silhouette

Before texture, confirm:
- left/right edge positions;
- intended width and taper;
- local axes and attachment ownership;
- path through the actual movement animation;
- whether the ribbon should stay camera-facing;
- how long its history should remain visible.

A narrow, shaped ribbon with clear contour often reads better than a broad flat smear.

## Property roles

- **Lifetime:** how long each segment remains.
- **WidthScale:** width through segment lifetime.
- **Color / Transparency:** value and palette through the Trail.
- **Texture / TextureMode / TextureLength:** pattern appearance and mapping.
- **MaxLength:** limits the recorded ribbon length.
- **MinLength:** suppresses segment creation until the distance threshold is met.
- **FaceCamera:** changes how the ribbon is projected toward the view.

Choose values through the intended movement speed and camera distance, not by copying a preset.

## Start, stop and reset

- Enabled true records new segments.
- Enabled false stops recording; existing segments normally age out.
- Clear() removes all currently recorded segments immediately.
- Reassigning attachments during recording can clear prior segments.
- Clear stale geometry before reusing a rig if a clean start is required.

## Premium motion review

Review the ribbon at slow, medium and fast source speeds. Watch for a heavy smear, sudden width changes, pinched corners, attachment flips, texture crawl and gaps. Ensure the Trail tapers or resolves in a deliberate way instead of disappearing as an abrupt strip.

## Lifecycle review

Test owner deletion, character respawn, teleport, rapid reactivation, attachment replacement and cancellation. Stop recording and clear or allow decay according to the intended exit. No old path should remain attached to a new character.

## Acceptance

The Trail has a defined width silhouette, follows the intended motion history, reads at actual camera scale, uses clean texture mapping and resets correctly.
