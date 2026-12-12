# Effect lifecycle, cancellation, cleanup and TweenService

## Lifecycle state machine
Treat each effect as:

`Dormant → Acquired → Configured → Playing → Stopping → Cleaned`

A pooled instance returns to Dormant only after every stateful property and child has been reset.

## Stop versus clear
- ParticleEmitter.Enabled = false stops future emission; existing particles remain until they expire.
- ParticleEmitter:Clear() immediately removes its existing particles.
- Beam.Enabled = false stops rendering the live Beam.
- Trail.Enabled = false stops new segments; existing segments expire by Lifetime.
- Trail:Clear() immediately removes existing segments.
- Destroy() removes the effect instance and its descendants.

Choose natural decay when it is part of the design. Use immediate clear for cancellation, owner removal or reuse where stale visuals would be incorrect.

## Tween ownership
Store references to tweens owned by an effect. Two tweens targeting the same property on the same instance conflict: the newer tween cancels/overwrites the earlier one. Define which state owns that property and cancel the previous tween before starting a replacement.

A tween's Completed event includes a playback state; only treat Completed as success when it actually completed, not when it was cancelled.

## Cleanup order
1. Mark effect as stopping so new triggers are ignored.
2. Disable all continuous ParticleEmitters and Beams.
3. Disable Trails; Clear if immediate removal is required.
4. Cancel active tweens.
5. Disconnect per-effect RBXScriptConnections.
6. Destroy temporary anchors/listeners.
7. Wait only for designed natural particle decay if needed.
8. Destroy or reset the root.

## Debris
Debris:AddItem schedules destruction without yielding and continues even if the calling script is disabled/destroyed. Its hard-coded queue cap is 1,000 scheduled items; when exceeded, older items may be removed early. Treat lifetime as an upper bound, not exact timing. Do not use Debris as a substitute for lifecycle design in a high-frequency system.

## Cancellation tests
Test early cancellation, cancellation at peak, character removal, missing owner, repeated activation, template destruction, tween replacement and immediate reuse. No connection, tween, emitter, Trail or temporary root should survive beyond its ownership contract.