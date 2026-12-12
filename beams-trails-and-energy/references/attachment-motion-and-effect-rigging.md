# Attachment motion and effect rigging

## Plan attachment ownership

Place effect attachments on the moving object or on a dedicated invisible/transparent effect rig, depending on whether the effect should follow the object exactly. Keep attachment names descriptive, such as `Beam_Start`, `Beam_End`, `Trail_Left`, and `Trail_Right`.

## Motion methods

- Move the attached part or rig when the path should follow physical motion.
- Use TweenService to interpolate compatible properties when a deterministic motion curve is needed.
- Animate attachment positions/orientations for designed arcs and pulses.
- Use Trail when movement history is the desired visual; use Beam when a live connection is desired.

## Lifecycle

Before reuse, stop recording new Trail segments. Clear old Trail geometry when an immediate reset is needed. Disable Beams when inactive. Destroy or return the effect rig to a pool only after its visible lifetime is complete.

## Common errors

- Reparenting an Attachment during a live Trail can remove prior segments.
- Two tweens targeting the same property can cancel/overwrite one another.
- A Beam will not appear if its attachments are not valid Workspace descendants.
- A decorative effect parented to a character may inherit unwanted scaling or rotation; test with the actual rig.

## Validation

Test start, movement, stop, rapid re-trigger, character respawn, and camera orbit. Confirm that no leftover ribbons remain after the owner is removed.
