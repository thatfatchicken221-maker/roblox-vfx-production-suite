# V4 Energy ribbon composition, branching and debugging

## Start with one unmistakable path

Draw the primary trajectory or contour before adding texture or extra ribbons. Establish where the path begins, where it leads, how it bends and what focal point it supports. Keep negative space around it.

## Designed layer stack

A strong energy ribbon may use:
- a **body** with controlled width and lower contrast;
- a **core** with a narrower, clearer value line;
- an **edge accent** or travelling pulse for the focal beat;
- sparse **atmospheric fragments** to suggest scale.

Do not make every layer equally bright. Remove redundant paths until each remaining layer has a clear purpose.

## Branching grammar

Branch only when the branches communicate something: an energy split, a forked direction, a controlled discharge or an area connection. Use a few larger deliberate branches rather than many random zigzags. Keep secondary branches subordinate to the hero path.

## Texture flow

Texture scrolling reinforces travel direction; it does not move endpoints or simulate projectile travel. Set TextureMode, TextureLength and TextureSpeed for clean repetition. Inspect whether the pattern slides consistently around curves and whether it distracts from the contour.

## Camera and depth

Test FaceCamera on/off, front/side/oblique angles, close and distant views. Check that layered ribbons do not collapse into one white strip. A slight spatial offset may help depth, but excessive separation can make components look unrelated.

## Performance

Use only enough Beams and Segments for the intended silhouette at target distance. Limit dynamic light and particle companions. Test the full effect at concurrency, not only in an isolated viewport.

## Debugging

- Blob instead of ribbon: reduce overlapping width/brightness and restore negative space.
- Random lightning clutter: remove branches and establish one route.
- Curve kink: correct endpoint orientation and curve values.
- Texture distortion: review mapping mode and length.
- Effect hides target: lower opacity/width, change path and preserve open space.
- Path snaps: inspect moving endpoints, ownership and teleport handling.

## Deliverable

Record path drawing, hero/support roles, endpoint rig, width hierarchy, curve controls, texture settings, animation owner, camera test and cleanup behaviour.
