# Attachments, shapes, and emission placement

## Parent choice

A ParticleEmitter must be parented to a BasePart or an Attachment inside a BasePart to render.

- **BasePart parent:** useful when particles should spawn throughout a part's supported volume or surface.
- **Attachment parent:** use when the spawn point and orientation must be precise.
- **Character attachment:** parent to the intended body part/rig attachment when an effect must follow that point through animation.
- **World effect:** use a controlled invisible anchor part with a documented lifetime when the effect belongs at a fixed world position.

Avoid using a moving part's origin when the visual source is elsewhere. Place and orient the Attachment at the actual emission point.

## Shape and direction

Use the current ParticleEmitter Shape options in Studio and the API reference. Select Box, Sphere, Disc, or other documented shape according to the actual emission volume. ShapeStyle and ShapeInOut further affect how particles originate within or around the shape.

Decide:
- volume or surface;
- inward, outward, or edge-biased emission;
- narrow or broad spread;
- local orientation;
- whether the source moves while particles are alive.

Do not tune speed and spread before confirming the direction axis. Attachment orientation can change the resulting emission direction.

## Motion inheritance

- Use VelocityInheritance when particles should receive some movement from the source when emitted.
- Use LockedToPart when already-emitted particles must remain attached to the moving source.
- Use world-space movement when particles should drift away and remain behind.

These are different visual behaviours. Do not enable both without a specific reason.

## Placement validation

Move and rotate the source while testing. Check that particles:
- originate at the intended point;
- emit in the correct local direction;
- do not spawn inside opaque geometry unintentionally;
- follow or detach from the source as specified;
- remain visible from required camera angles.

## Common faults

- Wrong side: inspect Attachment orientation and EmissionDirection.
- Particles follow unexpectedly: inspect LockedToPart and parent hierarchy.
- Source movement is missing: inspect VelocityInheritance and source velocity.
- Spread is too broad: reduce SpreadAngle before reducing particle count.
- Volume looks hollow or uneven: inspect Shape/ShapeStyle and attachment placement.