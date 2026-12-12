# Contact, impact and feedback grammar

## Confirm only the event that happened
Contact feedback belongs at a validated event position. It must not appear because a client-only prediction or visual overlap suggests contact.

## Anchor and orientation
A contact event may provide a world position, surface normal, target identifier, effect category and validated timestamp/state.

Use the surface normal to orient a planar ring or decal-like effect when the data is trustworthy. If only position is known, use a stable world orientation that reads from the gameplay camera. Do not guess a surface normal from an arbitrary part pivot.

## Stylised sequence
A compact confirmation may use:
1. primary contact shape;
2. controlled outward expansion;
3. short accent or material cue;
4. decay.

Keep it non-graphic. Do not use realistic injury imagery or excessive debris. Match effect language to the target material and the experience's art direction.

## Layer discipline
Keep the strongest value at the actual event centre. A larger outer shape can fade slower, but should not cover nearby players or important geometry. Do not add multiple independent flashes when one clear cue is enough.

## QA matrix
- flat ground;
- sloped surface;
- wall or vertical surface if supported;
- moving target;
- contact near camera;
- event at range;
- overlapping events;
- cancelled or invalid event.

## Pass criteria
Correct anchor, correct orientation, no false confirmation, readable silhouette, restrained duration and clean removal.