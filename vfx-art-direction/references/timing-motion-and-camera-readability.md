# Timing, motion, and camera readability

## Timing grammar

A common ability sequence may use:
- **Anticipation:** a brief gather, pulse, or directional cue.
- **Action:** the main release, movement, or state change.
- **Peak:** clearest silhouette and strongest contrast.
- **Decay:** controlled fade, drift, or breakup.

Not every effect needs all phases. A quick confirmation can be one burst and a short fade. A sustained state needs a clear start, stable loop, and clean stop.

## Motion grammar

Give each layer one principal motion:
- expand or contract;
- translate along a readable path;
- orbit around a stable centre;
- flicker or pulse with controlled rhythm;
- drift or settle;
- follow a moving anchor;
- reveal or dissolve.

Avoid random motion on every axis. The main direction should remain understandable at normal playback speed.

## Camera and world tests

Review:
- intended first-person and third-person views;
- side and oblique angles for 3D ribbons;
- close and distant views;
- camera movement during the effect;
- effect against bright and dark backgrounds;
- overlapping player effects and crowded combat-free gameplay scenes.

Beam and Trail are 2D projections in 3D space; FaceCamera can improve view readability but changes the spatial appearance. Test both settings rather than assuming one is always correct.

## Timing and feedback

The visual peak should coincide with the event the player needs to understand. Avoid an effect that signals success before the server validates the action. For multiplayer feedback, use authoritative event timing and tolerate realistic network delay.

## Accessibility and restraint

Keep flashes brief and avoid repeated full-screen brightness. Provide a lower-intensity or reduced-effects option when the game has frequent high-contrast effects. Preserve important state information using shape and animation as well as colour.

## Polish test

First review at normal speed. Slow-motion inspection is useful for diagnosing clipping and timing, but an effect is not polished if it only looks good in slow motion.