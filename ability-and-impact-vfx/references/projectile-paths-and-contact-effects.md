# Travel paths and contact presentation

## Separate the game object from the cosmetic trace
The game may use an authoritative moving object or server-side simulation. Client VFX visualises the event. Never use cosmetic overlap to determine a gameplay result.

## Choose representation by visual job
- **Mesh/Part core:** stable 3D silhouette.
- **Beam:** current live link between two attachments.
- **Trail:** recent path history recorded from two moving attachments.
- **Particles:** detached supporting accents.
- **Tweened visual anchor:** deterministic presentation path when appropriate.

Do not stack all systems by default.

## Path design
Define origin, direction, target, curve, travel time and visual falloff. Keep the core distinct from the trace. The trail should communicate motion, not become a large opaque wall.

For a moving target, decide whether the effect tracks the target, follows a fixed validated route or ends at a calculated contact point. Document the choice.

## Multiplayer event coordination
The server validates game outcomes and sends a compact visual event to relevant clients. Clients map an allowlisted effect key to local templates. Use reliable delivery for important ordered cues; use unreliable delivery only when an occasional dropped or reordered cosmetic cue is acceptable.

## Contact and cleanup
On validated resolution: end the travel layer; spawn contact at the actual event position; stop or clear Trail history according to design; release the temporary visual root; clean up the template after its visual lifetime.

## Test cases
Successful travel, miss, cancellation, target movement, target removal, teleport, delayed event, respawn and rapid repeated use. No visual should remain at an obsolete location.