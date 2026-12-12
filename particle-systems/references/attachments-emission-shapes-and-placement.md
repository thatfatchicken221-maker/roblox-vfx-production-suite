# Attachments, shapes and emission placement

## Parent and anchor selection
A ParticleEmitter renders when parented to:
- **BasePart:** particles can spawn throughout the supported volume/shape.
- **Attachment:** particles spawn from that attachment's position and orientation.

Prefer Attachment parenting for character sockets, effect origins, precise sparks and direction-controlled bursts. Use BasePart parenting for a broader surface or volume emission.

## Source ownership
For a moving object, choose whether particles should:
- remain at their emitted world positions;
- move rigidly with the source using LockedToPart;
- inherit some source velocity through VelocityInheritance.

Choose before tuning. Changing the parent or attachment mid-effect can produce jumps or confusing ownership.

## Emission shape
Select Shape and ShapeStyle to match the intended source volume. ShapeInOut controls how particles emit relative to the shape; ShapePartial can limit the emitting portion where supported. Use only settings that create a visible design improvement.

## Orientation and direction
- EmissionDirection defines the local emission direction.
- Attachment orientation determines the local axes used by emission.
- SpreadAngle adds directional variation.
- Orientation selects camera-facing or velocity-aligned particle presentation.

Test by rotating the source. If particles emit from the wrong side, fix attachment orientation and local direction before compensating with a broad spread.

## Validation
Check exact spawn origin, expected volume/surface, local direction, geometry clipping, movement inheritance, source rotation and first/third-person camera angles.

## Troubleshooting
- Spawn offset: inspect Attachment.Position and parent transform.
- Wrong emission axis: inspect Attachment orientation and EmissionDirection.
- Particles follow source when they should drift: disable LockedToPart and reconsider VelocityInheritance.
- Particles remain behind when they should stick: enable LockedToPart.
- Uncontrolled spread: fix the source axis before changing SpreadAngle.