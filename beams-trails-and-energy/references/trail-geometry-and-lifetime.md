# Trail geometry and lifetime

## How a Trail works
A Trail connects two Attachments and records their positions as they move. Each frame adds ribbon geometry between the current attachment positions and the previous positions. The distance between the attachments strongly influences ribbon width.

## Key properties
- `Attachment0` and `Attachment1`: ribbon edges.
- `Lifetime`: how long each segment remains.
- `WidthScale`: width multiplier over the segment lifetime.
- `Color` and `Transparency`: gradients through the trail's life.
- `Texture`, `TextureMode`, and `TextureLength`: appearance and texture mapping.
- `FaceCamera`: changes orientation to face the current camera.
- `MinLength` and `MaxLength`: control when segments are drawn and the maximum trail length.

## Start/stop behaviour
Set `Enabled = false` to stop recording new segments. Existing segments normally disappear when their lifetime expires. Call `Clear()` when all existing segments must disappear immediately; set Enabled false as well if no new segments should be created.

## Common uses
Movement traces, curved ribbons, stylised slash arcs, projectile paths, footprints, and continuous energy streams. Use the simplest pair of attachments that creates the intended contour.

## Troubleshooting
- Gaps: check attachment spacing and whether their movement is continuous.
- Flat ribbon: adjust attachment separation and orientation.
- Excessively long smear: lower Lifetime or use MaxLength.
- Trail remains after effect: disable and optionally Clear.
- Camera-dependent shape: test FaceCamera both enabled and disabled.
