# Ability telegraph, charge, and release

## Design the promise

An anticipation cue tells players that an action is preparing. It should communicate intent without delaying urgent interaction or suggesting an outcome that has not occurred.

## Timing map

| Phase | Visual job | Typical elements |
|---|---|---|
| Ready | Establish source | small stable icon-like shape or restrained glow |
| Anticipation | Signal preparation | gathering arc, tightening ring, directional pulse |
| Release | Make direction clear | travelling form, Beam, Trail, or motion streak |
| Peak | Emphasise the event | brief high-contrast shape |
| Decay | Restore readability | fade, shrink, drift, or dissolve |

Do not use every phase automatically. A short cooldown-ready cue may need only a brief transition.

## Charge design

Escalate one or two dimensions over time: scale, density, speed, or value contrast. Increasing every dimension together creates an uncontrolled bloom.

Make the final charge state clearly different from the idle state. Preserve responsiveness: cancellation or interruption must remove the anticipation layer promptly.

## Release design

Make release a distinct transition:
- stop or reduce the charge layer;
- spawn the release visual at the correct anchor;
- make the main travel direction readable;
- tie the peak to the validated gameplay event;
- begin decay and cleanup.

## Cancellation cases

Test:
- action cancelled before release;
- character replaced or removed;
- repeated activation;
- action interrupted by another state;
- invalid or rejected action;
- release event delayed by network conditions.

No charge layer should remain after cancellation. Do not show confirmed success for an action that the server rejected.

## Readability

Keep the cue out of critical screen regions and avoid a long full-screen telegraph. Players should understand the signal without confusing it with a permanent UI element.