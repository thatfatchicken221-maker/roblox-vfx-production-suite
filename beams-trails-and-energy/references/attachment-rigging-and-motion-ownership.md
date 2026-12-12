# Attachment rigging and motion ownership

## Decide what owns the motion

Every Beam/Trail endpoint needs a clear owner:
- static world anchor;
- moving BasePart;
- character body part or rig attachment;
- temporary invisible effect root;
- client-side visual anchor driven by a validated event.

Use the object itself when the visual should follow its physical motion. Use a separate effect rig when the visual path needs custom offsets or motion.

## Attachment naming and layout

Use consistent role-based names:
- Beam_Start / Beam_End;
- Trail_Left / Trail_Right;
- Arc_A / Arc_B;
- Aura_Origin / Aura_Secondary.

Keep local offsets documented. Avoid ambiguous names such as Attachment1 when several effect rigs share a folder.

## Motion strategies

- Physical movement: parent attachments to the moving parts.
- Deterministic animation: tween an anchor or compatible property.
- Curved energy path: rotate/position attachments to establish the curve.
- Recorded motion: Trail captures attachment history.
- Live connection: Beam redraws between current endpoints.

Do not use a Trail when only a live link is required; do not use a Beam when the visual needs to preserve a path that has already travelled.

## Character lifecycle

Handle character spawn, replacement, death, and respawn. Disconnect listeners and remove effect rigs belonging to the old character. Rebind to the new character's intended body parts/attachments.

## Common errors

- Beam disappears: endpoints are not valid Workspace descendants.
- Trail loses prior segments: attachments were reparented or reset mid-recording.
- Effect follows the wrong body part: inspect rig ownership and local offsets.
- Effect inherits unwanted rotation/scale: use a deliberate effect root and test the complete animated rig.
- Reused effect begins with stale geometry: call Clear() where appropriate before re-enabling.

## Validation matrix

Test static source, moving source, fast direction change, teleport, respawn, cancellation, and rapid re-trigger. Confirm no old path remains after ownership changes.