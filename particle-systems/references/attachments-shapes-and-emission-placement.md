# V4 Attachments, emission shapes and placement craft

## Place particles where the design says they originate

A ParticleEmitter must be parented to a BasePart or an Attachment inside a BasePart. Use:
- **BasePart:** when the supported emission volume/surface of the part is the intended source.
- **Attachment:** when exact location and orientation matter.
- **Character Attachment:** when the source must follow an animated rig point.
- **World anchor:** a controlled temporary invisible part for a fixed-position effect.

Name Attachments by role. Document local position and orientation. Avoid relying on an arbitrary part origin.

## Define the emission volume

Before tuning Rate or Speed, decide whether the source should be:
- a point-like origin;
- a broad surface;
- a hollow/edge-biased form;
- an enclosed volume;
- a directional nozzle or arc source.

Choose the actual supported Shape, ShapeStyle, ShapeInOut and EmissionDirection settings in Studio/API. Verify them rather than guessing property availability.

## Hero particles vs atmosphere

A premium effect often separates:
- **hero fragments:** sparse and designed, reinforcing the central shape;
- **structural particles:** aligned to a ring, spiral, path or field;
- **atmosphere:** smaller, quieter and lower contrast;
- **peak accents:** brief, limited burst.

These are roles, not required emitters. Use the smallest rig that preserves the intended image.

## Attachment orientation

Emission direction depends on Attachment/part orientation. Test the source while rotating it and while the owner animates. Ensure the emission axis remains correct and no particles spawn inside opaque geometry unintentionally.

## Motion ownership

- VelocityInheritance transfers some source velocity to newly emitted particles.
- LockedToPart keeps active particles following their source.
- World-space motion allows emitted particles to drift away.

Do not enable motion options blindly. Define which particles are meant to stay attached and which must remain behind.

## Placement test

Check source point, surface normal, direction, volume, animation, camera angle and collision/occlusion. A high particle count from the wrong origin is still an incorrect effect.
