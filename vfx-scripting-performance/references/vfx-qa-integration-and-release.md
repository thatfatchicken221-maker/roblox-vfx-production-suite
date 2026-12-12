# V4 VFX visual QA, integration and release scorecard

## A. Visual quality gate

- [ ] Hero silhouette reads with glow/texture/support layers disabled.
- [ ] Signature shape and material identity are distinct, not generic.
- [ ] Primary, structural, atmosphere and accent roles are clear.
- [ ] Depth, negative space and occlusion are intentional.
- [ ] Motion has authored timing, direction and a memorable focal beat.
- [ ] Texture edges, flipbook frames and transitions are clean.
- [ ] Lighting preserves form; no bloom-only readability or whiteout.
- [ ] Bright/dark backgrounds and real camera angles are reviewed.
- [ ] Target, character, UI and critical geometry stay visible.
- [ ] Related effects share the project's material and motion language.
- [ ] Full, Reduced and Minimal versions preserve core meaning.

Any failed core item means Revise.

## B. Functional and network QA

- [ ] Correct game event and anchor are used.
- [ ] Server owns gameplay truth.
- [ ] Client effect keys are allowlisted.
- [ ] Malformed, non-finite or unknown payloads fail safely.
- [ ] Rejected/predicted actions cancel their cosmetic anticipation.
- [ ] Repeated triggers do not create duplicate loops.
- [ ] Character respawn/removal cleans owned effects.
- [ ] Missing templates fail safely without breaking gameplay.
- [ ] Beam/Trail endpoint ownership remains valid.
- [ ] ParticleEmitters, Beams and Trails stop/clear correctly.
- [ ] No obsolete visuals remain after teleport, target swap or cancel.

## C. Performance QA

- [ ] Expected player/effect concurrency is tested.
- [ ] Peak overlap has been inspected.
- [ ] Full, Reduced and Minimal tiers are tested.
- [ ] No unbounded tasks, connections, or Instance growth.
- [ ] No unnecessary per-frame property updates.
- [ ] Pool reset is verified if pooling is used.
- [ ] Target device classes and graphics settings are documented.
- [ ] Before/after profiling uses repeatable conditions.

## D. Release record

Record effect ID/version, template path, asset dependencies/permissions, trigger/event contract, anchor and owner, expected duration/frequency, concurrency, quality tiers, test scene, device/graphics setting, Studio validation date, measured symptoms, unresolved issues and known limitations.

## Definition of done

An effect is complete only when its V4 visual gate, event contract, lifecycle and cleanup, device fallback, functional QA and profiling evidence are documented.

“Looks good in the editor,” “more particles,” or “AAA quality” are not test results. State what was actually built and tested. Never claim Studio-tested or optimised unless those checks were performed.
