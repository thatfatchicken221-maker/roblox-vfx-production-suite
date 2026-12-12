# Attachment rigging, motion ownership and integration

## Define ownership before parenting
Each Attachment must have a clear owner:
- stationary world anchor;
- moving part or prop;
- character body part or rig socket;
- dedicated effect rig;
- client-side visual anchor placed from a validated event.

Parent to the moving source when the effect must inherit its physical transform. Use a dedicated effect rig when the visual needs independent offsets or a custom path.

## Stable naming and offsets
Use names by role: Beam_Start / Beam_End; Trail_Left / Trail_Right; Arc_Origin / Arc_Terminus; Aura_Core / Aura_Accent.

Document local Position and Orientation. A descriptive attachment tree is easier to inspect and reuse than generated Attachment names.

## Motion options
- **Parent motion:** attachment inherits its ancestor transform.
- **Tween motion:** TweenService interpolates compatible properties.
- **Code-driven motion:** update an anchor only when a continuous path genuinely requires it; avoid one RunService connection per ribbon.
- **Trail history:** let Trail record moving attachments.
- **Beam live link:** let Beam connect current endpoint positions.

## Character lifecycle
When a character is replaced or removed:
1. disable emitters and Beams;
2. stop Trail recording and clear when appropriate;
3. cancel owned tweens;
4. disconnect owner-specific connections;
5. destroy or reset the effect rig;
6. bind to the new character only after required attachments exist.

## Common errors
- Beam invisible: invalid ancestry or missing endpoints.
- Trail history disappears unexpectedly: attachments were changed or reparented.
- Wrong body part: inspect rig hierarchy and ownership.
- Unwanted scale: test under animated rig transforms.
- Stale segments: clear before reusing the same Trail.

## Test matrix
Test stationary, normal movement, quick turns, jump/fall, teleport, respawn, interruption, repeated activation and camera orbit.