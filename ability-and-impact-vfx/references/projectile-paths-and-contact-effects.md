# Projectile paths and contact effects

## Readable travel

The projectile's visual core should be distinguishable from its trail. Use a Beam for a live connection between two attachments, a Trail for the path left by moving attachments, and particles for a softer surrounding field. Choose only what the design needs.

## Contact location

Use the actual gameplay contact position or validated event position. Avoid offsetting the effect far from the event merely for composition. Check floor, wall, and moving-target contacts.

## Contact sequence

A compact sequence can use:
1. primary shape or ring at contact;
2. brief outward accent for scale;
3. small fading particles for material character.

The effect should then clear rather than remain as a large persistent cloud.

## Camera and geometry

Test close and far camera views, walls, slopes, narrow corridors, and bright environments. Avoid effects that clip through solid surfaces or remain hidden inside geometry. Use a deliberate surface normal/orientation when a planar ring or decal-like effect is required.

## Multiplayer

The server should validate gameplay outcomes. Clients may render the corresponding visual effect locally from a trusted event payload. Do not trust client-only visual feedback as proof that gameplay succeeded.
