# V4 Effect lifecycle, cancellation and TweenService ownership

## Lifecycle state machine

Use an explicit lifecycle:

`Dormant → Acquired → Configured → Playing → Stopping → Cleaned`

A persistent effect may have a separate Active/Refreshing state, but it must still have one owner and a single safe exit path.

## Stop vs clear

- ParticleEmitter.Enabled = false stops new emission; current particles normally remain until they expire.
- ParticleEmitter:Clear() immediately removes existing particles.
- Beam.Enabled = false stops the Beam from rendering.
- Trail.Enabled = false stops new segments; existing segments normally age out.
- Trail:Clear() immediately removes current segments.
- Destroy() removes the instance and its descendants.

Choose natural decay when designed. Use immediate clear on cancellation, owner removal or reuse when stale visuals would be incorrect.

## Ownership contract

Every active effect owns its temporary:
- connections;
- tweens;
- tasks;
- anchor parts and attachments;
- emitters, Beams and Trails;
- render/update callbacks;
- pooled-instance lease.

Shared templates and global dispatcher connections are not owned by a single effect instance and must not be destroyed by per-effect cleanup.

## Tween rules

Store tweens created by an effect. Two tweens targeting the same property on the same instance conflict; cancel the previous tween or define a clear state owner. Check the Completed playback state before treating a tween as a successful transition; cancellation is not successful completion.

Avoid repeated overlapping tweens that make the effect jitter or fight itself.

## Safe cleanup order

1. Mark the effect Stopping and reject new triggers.
2. Disable continuous ParticleEmitters and Beams.
3. Disable Trails and Clear if immediate removal is required.
4. Cancel owned tweens/tasks.
5. Disconnect per-effect connections.
6. Remove temporary anchors and owner-specific listeners.
7. Wait only for intended natural particle decay, if appropriate.
8. Destroy the root or reset a pooled instance completely.

Use protected/finally-style cleanup patterns where an error could otherwise skip destruction.

## Debris

Debris:AddItem schedules destruction without yielding and can survive the calling script being disabled/destroyed. Its hard-coded queue cap is 1,000 scheduled items, and lifetime is not guaranteed to be exact. Treat it as a bounded one-shot cleanup helper, not a complete lifecycle or pooling system.

## Cancellation matrix

Test cancel before start, during charge, at release, at peak, during decay, owner removal, character respawn, repeated activation, template deletion and immediate reuse. No stale layer, connection, task, tween or anchor should outlive its owner contract.
