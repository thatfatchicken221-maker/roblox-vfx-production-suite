# Effect brief and design sheet

Use this before building any effect that has more than one layer or is reused in a game.

## 1. Brief template

| Field | Record |
|---|---|
| Internal effect name | Stable, descriptive name; never rendered as random text |
| Gameplay purpose | What the player should understand |
| Trigger | Validated game event or state |
| Anchor | World position, Attachment, moving part, character, surface, or camera |
| Audience | Local player, nearby players, team, or all players |
| View | First person, third person, fixed camera, distant environment |
| Duration | Total time; identify looping portions |
| Style | Soft, sharp, magical, mechanical, organic, atmospheric, etc. |
| Palette | Main value, support value, accent value |
| Constraints | Mobile, crowded scene, accessibility, asset availability |
| Fallback | Minimum readable version |

## 2. One-sentence concept

Use this pattern:

> A [main form/material metaphor] communicates [gameplay purpose], using [motion] and [palette], with [one focal moment] as the visual emphasis.

If the sentence needs several unrelated ideas joined together, simplify the concept.

## 3. Reference evidence sheet

For each supplied reference, record:
- outer silhouette and major shape proportions;
- number of visible layers and what each appears to do;
- brightest and darkest regions;
- edge quality: soft, sharp, broken, tapered, or noisy;
- motion direction, speed changes, orbit, pulse, and easing;
- timing: anticipation, peak, hold, fade, loop;
- camera distance and whether the effect is view-dependent;
- textures/material cues that matter;
- details that are not essential and can be omitted.

Mark each note as **observed**, **inferred**, or **design choice**. Do not present a guess as something visible in the reference.

## 4. Layer plan

| Layer | Job | Primitive | Start/end | Must remain visible? |
|---|---|---|---|---|
| Primary | Owns the first read | Part, Beam, or emitter | Main event | Yes |
| Support | Direction, depth, or material | Trail, Beam, or particles | Action/decay | Usually |
| Accent | Short focal cue | Burst, small light, or tween | Peak | No |

This is a planning scaffold, not a quota. A strong one-layer effect is better than three meaningless layers.

## 5. Build gates

- Gate A — concept: effect meaning and anchor are unambiguous.
- Gate B — silhouette: readable using plain colour and simple shapes.
- Gate C — timing: important event is aligned with the game event.
- Gate D — polish: textures, gradients, and lighting improve rather than hide the form.
- Gate E — integration: effects stop, cancel, and clean up correctly.
- Gate F — release: performance fallback and QA record exist.