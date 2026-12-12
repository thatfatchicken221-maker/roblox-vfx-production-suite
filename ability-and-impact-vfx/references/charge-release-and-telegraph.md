# Ability state machine, anticipation and release

## Start with state, not animation
Define the valid states and transitions before creating visuals. Example:

`Idle → Preparing → Released → Resolved`

Possible alternate exits: `Preparing → Cancelled`, `Released → Expired`, `Released → Interrupted`.

A visual must have an entry and exit for every state it represents.

## Telegraph design
A telegraph communicates intent and, when necessary, a relevant area or direction. It should not resemble a permanent UI label or hide important world information.

Record who sees it, whether it is local prediction or server-confirmed, where it is anchored, how long it remains, whether the action can be cancelled, and how it behaves when the target or owner moves.

## Timing map

| Phase | Visual job | Typical approach |
|---|---|---|
| Prepare | Signal intent | gather, pulse, contour |
| Release | Show transition | brief shape change or directional start |
| Travel | Explain route | core plus restrained Beam/Trail |
| Resolve | Confirm validated event | compact focal response |
| Decay | Restore clarity | fade, shrink, clear |

Do not use every row automatically.

## Charge design
Escalate one or two dimensions over time: scale, density, speed or value contrast. Increasing every dimension together creates uncontrolled visual intensity. Make the final charge state clearly different from idle.

## Cancellation contract
If an action is cancelled before release: stop continuous emitters; disable Beams; stop and clear Trails where appropriate; cancel tweens; remove the anticipation template; do not display a confirmed result.

If interrupted during travel, stop the visual at the correct owner/position and clean all dependent layers.

## Timing integrity
The server validates the action and event. Client-side anticipation is cosmetic only. A late or rejected server result must not leave a visual that claims success.

## Acceptance
Test normal release, cancellation, interruption, invalid request, rapid re-trigger, character respawn and network delay. No preparing layer may survive after the state is gone.