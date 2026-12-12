# Travelling effect paths and contact presentation

## Separate gameplay object from visual trace

A travelling ability may have an authoritative game object or event path, while clients render a cosmetic core, Beam, Trail, or particles. The visual should follow validated movement data and must not determine the gameplay result.

## Choose the visual representation

- **Core object/mesh:** use when the travelling form must have a stable 3D silhouette.
- **Beam:** use for a live connection between two endpoints.
- **Trail:** use to preserve the recent path of moving attachments.
- **Particles:** use for small supporting motes or a soft surrounding field.

Do not combine every primitive by default. Choose the simplest system that communicates travel.

## Path readability

Give the path a clear start, direction, and destination. Keep the core distinguishable from its trail. Use one primary route and limited secondary accents. Avoid a large opaque ribbon that hides the target or level geometry.

## Contact sequence

At the validated contact event:
- place the effect at the actual event position;
- orient to the supplied surface normal if appropriate;
- produce a brief focal shape;
- stop the travel layer;
- clean up or fade the prior trail;
- do not leave the visual attached to an expired object.

## Multiplayer presentation

The server validates game outcomes. Clients may interpolate or render the cosmetic path for smoothness, but should not infer hit success from visual overlap alone. Use compact identifiers and positions for effects, not per-particle replication.

## QA cases

Test missed travel, valid contact, cancelled travel, delayed event, target movement, object removal, teleport, and rapid repeat. A cosmetic effect should not remain at an obsolete location or continue after its owner is gone.