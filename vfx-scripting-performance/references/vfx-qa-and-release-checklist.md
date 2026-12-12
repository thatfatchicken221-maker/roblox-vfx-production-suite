# VFX integration, QA and release standard

## Visual gate
- [ ] Gameplay meaning is clear at normal speed.
- [ ] Silhouette reads without texture or bloom.
- [ ] Effect remains visible on bright and dark backgrounds.
- [ ] Timing peak matches the intended event.
- [ ] Character, UI and important geometry remain readable.
- [ ] No random text, placeholder symbols or unintended texture seams.
- [ ] Reduced tier retains the primary gameplay cue.

## Technical gate
- [ ] Correct instance types and parent hierarchy.
- [ ] Attachments and anchors are valid.
- [ ] Beam endpoints are Workspace descendants.
- [ ] Trail attachments remain stable while recording.
- [ ] Flipbook layout matches the uploaded texture.
- [ ] Remote payload follows the documented contract.
- [ ] Unknown keys and malformed values fail safely.
- [ ] No client visual determines gameplay truth.
- [ ] Cancellation, respawn and owner removal clean up fully.
- [ ] Tweens and connections have explicit ownership.

## Performance gate
- [ ] Tested at intended camera distance.
- [ ] Tested with expected simultaneous players/effects.
- [ ] Tested a reduced quality tier.
- [ ] Checked peak overlap and transparency overdraw.
- [ ] Reviewed Render Stats and/or MicroProfiler.
- [ ] No unbounded Instance, connection or task growth.
- [ ] Pooling reset verified if pooling is used.

## Release record
Effect name/version; brief; template path; texture IDs/permissions; trigger; anchor; event audience; active duration; expected concurrency; quality fallback; cleanup contract; test device/scene; measured observations; known limitations; actual Studio validation date.

## Definition of done
Complete only when the art brief, hierarchy, event ownership, code contract, start/stop/cancel behaviour, reduced tier and test evidence are present. An editor preview alone is not a functional or performance test.