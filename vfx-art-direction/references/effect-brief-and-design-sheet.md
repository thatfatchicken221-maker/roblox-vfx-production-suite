# Effect brief and design sheet

A VFX brief is a build contract, not a mood paragraph. Complete it before constructing a multi-layer effect.

## Production brief

| Field | Required decision |
|---|---|
| Name / version | Stable internal identifier |
| Gameplay meaning | What should a player understand? |
| Event class | Anticipation, confirmed feedback, ambient state, UI feedback |
| Trigger | Exact game event/state transition |
| Anchor | World CFrame, Attachment, moving rig, surface, or screen |
| Audience | Local player, affected player, team, nearby players, everyone |
| View | First person, third person, fixed view, distant environment |
| Timing | Start delay, active duration, loop, fade, cancellation |
| Frequency | Expected activations and simultaneous instances |
| Style | Shape language, material feel, edge quality |
| Palette | Main value, support value, accent value |
| Constraints | Mobile, low graphics, UI/character visibility, asset limits |
| Fallback | Smallest version that still communicates the mechanic |
| Acceptance | Observable pass/fail conditions |

## One-sentence concept
> A [primary silhouette/material metaphor] communicates [gameplay meaning] at [anchor], using [motion/timing] and [palette/value hierarchy], with [one focal moment] as the emphasis.

The concept should be specific enough that two builders would create roughly the same visual hierarchy.

## Layer contract

| Layer | Job | Roblox primitive | Start | Stop |
|---|---|---|---|---|
| Primary | First-read silhouette | Part/Mesh, Beam, Trail, emitter | Main event | Main fade |
| Support | Direction, depth or material | Beam, Trail, particles | Action | Before/with primary |
| Accent | Brief focal cue | Burst, light, tween | Peak | Short |
| Ambient | Persistent state only | Low-rate emitter/part | State start | State end |

This is a vocabulary, not a quota. One well-designed layer is often better than four redundant layers.

## Timing sheet
Record phase start/end as relative times or fractions of total duration. Mark whether time is driven by a server event, client presentation, tween completion or particle lifetime. Define what happens when the event is cancelled halfway through.

## Acceptance contract
- Primary silhouette identifiable at the target camera.
- Effect appears at the correct anchor.
- Peak coincides with the correct event.
- No essential state is communicated by colour alone.
- No layer obscures critical scene information.
- End/cancel/respawn leaves no orphaned effect.
- Reduced tier preserves the key message.
- Performance is measured in a representative scene.

Attach screenshots or a short Studio capture when actual testing is complete.