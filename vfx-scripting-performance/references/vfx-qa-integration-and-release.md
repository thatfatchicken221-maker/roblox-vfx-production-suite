# VFX integration, QA, and release checklist

## Visual QA

- [ ] The effect communicates the intended gameplay message.
- [ ] Primary silhouette reads at target camera distance.
- [ ] The focal moment is timed to the validated event.
- [ ] It reads on bright and dark backgrounds.
- [ ] It does not obscure important characters, UI, or geometry.
- [ ] No random placeholder text, symbols, or asset labels appear.
- [ ] No unintended particle squares, texture seams, or flipbook frame errors appear.

## Functional QA

- [ ] Correct trigger and anchor are used.
- [ ] Client/server ownership is correct.
- [ ] Unknown effect keys and malformed payloads fail safely.
- [ ] Repeated triggers do not create unintended loops.
- [ ] Cancellation stops all ongoing layers.
- [ ] Character respawn/removal cleans up owned effects.
- [ ] Missing template does not break gameplay.
- [ ] Beam and Trail endpoints remain valid.
- [ ] ParticleEmitters and Trails stop/clear correctly.

## Performance QA

- [ ] Tested with expected simultaneous players/effects.
- [ ] Tested with the reduced quality tier.
- [ ] Peak overlap has been inspected.
- [ ] No unbounded connections, tasks, or Instance growth.
- [ ] No unnecessary property updates every frame.
- [ ] Pool reset verified if pooling is used.
- [ ] Mobile or lower-powered device class reviewed.

## Release record

Record effect name/version, template path, required assets, trigger, owner/anchor, duration, network event, expected concurrency, quality fallback, test devices/scenes, unresolved issues, and actual Studio validation date.

## Definition of done

An effect is complete only when its design brief, instance hierarchy, code ownership, cancellation and cleanup rules, and QA evidence are documented. “Looks good in the editor” is not enough; test at normal speed in a representative gameplay scene.

Never report “Studio tested” or “optimised” unless the stated tests were actually performed.