# Energy ribbons, arcs and composition debugging

## Path before polish
Draw the main route using one plain Beam/Trail. Decide whether it is a live link, a moving arc, a ribbon history or a travelling accent. Establish start/end and direction before adding texture.

## Three-level hierarchy
A controlled ribbon can use:
- **Body:** broad, lower-contrast mass.
- **Core:** narrower high-contrast centre.
- **Accent:** short pulse or highlight at a focal moment.

Not every effect needs all three. Equal-width, equal-brightness overlaps collapse into one noisy band.

## Branches and arcs
Use branches only when they explain a connection or reinforce the main direction. Lightning-like shapes should have intentional major turns and subordinate small breaks, not random zigzags everywhere.

## Texture flow
TextureSpeed supports apparent movement along a Beam. It does not move endpoints or simulate a projectile. Confirm TextureMode and TextureLength before changing speed.

## Composition and cost
- Use only enough Segments to support the curve and gradients.
- Minimise duplicate ribbons and decorative branches.
- Avoid stacked semi-transparent surfaces in the same screen area.
- Check intersection with level geometry and character silhouettes.
- Review against bright/dark backgrounds and different camera angles.

## Debugging
No visible Beam: check Workspace ancestry and both endpoints.
Flat curve: inspect attachment local X axes and CurveSize.
Banding: inspect Segment count against gradient keypoints.
Texture swimming: check mode/length and whether endpoints move.
Visual mass too bright: remove layers and preserve negative space.

## Handoff
Record path shape, number of ribbons, attachment layout, curvature, width hierarchy, texture mapping, animation owner, lifetime and tested camera views.