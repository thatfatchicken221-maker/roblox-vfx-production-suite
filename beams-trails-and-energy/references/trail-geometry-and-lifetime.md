# Trail geometry, lifetime and history control

## How a Trail works
A Trail joins two Attachments and records their positions every frame while Enabled. The current positions are connected to the prior frame's positions, producing a ribbon surface.

## Attachment contract
- Attachment0 and Attachment1 define the two ribbon edges.
- Separation between attachments affects ribbon width.
- Keep their relative spacing and orientation stable on the moving source.
- Changing the attachments while drawing removes previously recorded segments.
- Reparenting or replacing the source can create a discontinuity; clear or restart intentionally.

## Main properties
- Lifetime: how long each recorded segment remains.
- WidthScale: width multiplier along the segment's life.
- Color and Transparency: change the appearance across the trail.
- Texture, TextureMode and TextureLength: surface pattern.
- FaceCamera: orient ribbon toward CurrentCamera.
- MaxLength: maximum ribbon length; zero means no length cap.
- MinLength: minimum attachment movement required before drawing another segment.

## Start and stop
- Set Enabled true to record new segments.
- Set Enabled false to stop adding segments.
- Existing segments expire naturally according to Lifetime.
- Call Clear() when the design requires immediate removal. Disable first if no new segments should be created.

## Design patterns
- Tight movement trace: short Lifetime and restrained WidthScale.
- Long energy ribbon: longer Lifetime with MaxLength to prevent unbounded streak length.
- Smooth motion: attachment movement is continuous and free from teleport jumps.
- Footstep or short contact marks: choose MinLength to avoid excessive segment density.

## Debugging
Gaps: inspect attachment movement and distance.
Sudden long streak: detect teleport/respawn and clear on discontinuity.
Ribbon too broad: adjust attachment separation and WidthScale.
Excessive smear: lower Lifetime or set MaxLength.
Camera dependence: test FaceCamera on/off.
Trail persists after end: disable new recording and decide between natural expiry and Clear().