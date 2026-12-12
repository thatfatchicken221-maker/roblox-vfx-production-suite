# Timing, motion grammar and camera readability

## Timing phases
A complex ability may contain:
- **Anticipation:** short gather or intent cue.
- **Release:** clear transition from source to action.
- **Travel:** directional motion if the mechanic has travel time.
- **Peak/contact:** strongest and clearest visual moment.
- **Recovery/decay:** return to normal scene readability.

Not all effects need all phases. A quick state confirmation may need a single pulse and short fade.

## Motion grammar
Give each layer one dominant behaviour: expand, contract, travel, orbit, pulse, drift, flicker, reveal or dissolve. Avoid random motion on every axis.

Use consistent easing and rhythm across an ability family. A charge that accelerates should have a visible reason; do not combine random speed, rotation and scale noise just to make it feel active.

## Camera behaviour
Beams and Trails are 2D projections in 3D space. FaceCamera may improve readability from moving camera angles but changes spatial appearance. Compare both settings. Check near-camera clipping and effect overlap with the player's own character.

## Gameplay synchronisation
The visual peak for confirmed success must be triggered by the validated game event. A local anticipation cue may begin immediately, but it must be cancellable if the server rejects or interrupts the action.

## Accessibility and restraint
- Keep bright flashes brief.
- Avoid repeated full-screen brightness.
- Do not communicate critical state by hue alone.
- Preserve target visibility, aim, UI and critical scene geometry.
- Offer reduced-effects settings for frequent or persistent effects when suitable.

## Review sequence
Review normal speed first. Use slow motion only to diagnose timing, collision, attachment jumps or particle issues. Record what was actually tested: camera, lighting, scene density, player count and quality tier.