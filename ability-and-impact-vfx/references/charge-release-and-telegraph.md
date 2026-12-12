# Charge, release, and telegraph design

## Anticipation without delay

A charge cue should show intent and direction while preserving control responsiveness. Make the cue shorter and simpler for urgent gameplay. Use an expanding or tightening shape, a gathering particle field, or a focused light accent only when the mechanic needs anticipation.

## Escalation

Increase one or two visual dimensions over time: scale, density, speed, or value contrast. Do not increase all of them simultaneously. A clear final state is more readable than a constant maximum-intensity effect.

## Release

Make the release a distinct transition. Stop or clear the charge layer, then spawn the release effect from the correct anchor. A small pause or contrast change can separate charge from action without adding unnecessary duration.

## Cancellation

Plan what happens if the action is cancelled, interrupted, or the character is removed. Disable continuous emitters and beams, clear trails when appropriate, and return pooled effects only after cleanup.

## QA cases

Test normal completion, early cancellation, rapid repeated use, respawn, and server/client timing. No charge layer should remain attached to a missing or unrelated character.
