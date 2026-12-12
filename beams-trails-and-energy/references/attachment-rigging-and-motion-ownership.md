# V4 Attachment rigging, path architecture and motion ownership

## Design the path in space first

Sketch the path as a line in the intended gameplay camera before constructing the Beam or Trail. Decide whether it is a live connection, motion history, travelling object or fixed sculpted arc. A strong path has an identifiable origin, direction and destination.

## Endpoint ownership

Each endpoint must have one clear owner:
- fixed world anchor;
- moving BasePart;
- animated character bone/body part or Attachment;
- temporary effect rig;
- client-side presentation anchor driven by validated data.

Use physical parenting when the visual should follow that part. Use a separate effect rig when you need controlled offsets or a custom trajectory.

## Naming and placement

Use role-based names: Beam_Start, Beam_End, Trail_Left, Trail_Right, Arc_Inner, Arc_Outer. Record local CFrame offsets and the owner. Do not leave production rigs with ambiguous Attachment1/Attachment2 naming.

For Trails, Attachment0/Attachment1 separation defines the ribbon's cross-section. For Beams, endpoint orientation affects curve control. Validate both in the actual animated rig.

## Motion strategies

- Parent Attachments to the moving part for physical following.
- Animate effect anchors when the path needs authored motion.
- Move both Beam endpoints to create a changing live connection.
- Use Trail to record motion history.
- Use a mesh/part when the path must have a stable sculpted 3D cross-section.

Do not animate attachments and their parent rig independently unless the composition requires the combined motion.

## Lifecycle and discontinuities

Handle character spawn, replacement, death, respawn, removal, teleport and target swap. On discontinuity, decide whether the line should snap, fade, break, clear or rebind. A Trail can record a long streak across a teleport unless it is disabled/cleared intentionally.

## Debugging

- Beam invisible: inspect attachment references and Workspace ancestry.
- Beam curve wrong: inspect endpoint orientation and curve sizes.
- Trail has unexpected width: inspect attachment separation.
- Trail vanishes after reparent: attachments may have been moved during recording.
- Old segments survive: disable, Clear or wait for Lifetime according to design.
- Reused rig begins with stale path: reset attachments and trail history before play.

## Acceptance

Test stationary source, fast movement, reversal, teleport, respawn, target replacement, cancel and rapid retrigger. Confirm every path belongs to the correct current owner.
