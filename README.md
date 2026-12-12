# Roblox VFX Production Suite V2.0

**Five specialised skills · 20 focused references · Markdown-only RoPilot package**

V2.0 is a production-workflow upgrade. It preserves the five V1 specialisations while adding stronger design gates, implementation rules, current Roblox API guidance, multiplayer ownership boundaries, explicit effect lifecycles, performance workflows, and release QA.

## The five skills

| Skill folder | Responsibility |
|---|---|
| `vfx-art-direction` | Convert briefs and supplied references into original, readable effect designs with silhouette, palette, layering, timing, and camera tests. |
| `particle-systems` | Build ParticleEmitter systems with precise attachments, emission shapes, property curves, bursts, continuous emission, texture and flipbook validation. |
| `beams-trails-and-energy` | Build Beams and Trails with correct attachment topology, curve control, ribbon width/lifetime, texture flow, and cleanup. |
| `ability-and-impact-vfx` | Design ability anticipation, release, travel, validated contact feedback, auras, buffs, and state transitions. Effects remain stylised and non-graphic. |
| `vfx-scripting-performance` | Integrate VFX with client/server architecture, allowlisted events, reusable templates, lifecycle cleanup, pooling, profiling, quality tiers, and QA. |

Each skill contains one `SKILL.md` plus exactly four skill-local Markdown references. There are 25 skill files total: five instruction files and 20 references. The package is Markdown-only so importers that accept skill documents do not silently omit separate script files.

## V2 production standards

1. **Design before construction.** Establish the gameplay message, anchor, audience, visual reference evidence, silhouette, layer roles, and timing.
2. **Use the correct Roblox primitive.** Choose ParticleEmitter for detached particles, Beam for a live two-attachment connection, Trail for recorded motion history, and simple geometry when a stable 3D silhouette is required.
3. **Keep APIs accurate.** Verify properties and behaviour against current Creator Hub documentation before relying on unfamiliar or changed APIs.
4. **Separate game truth from presentation.** The server validates gameplay outcomes; clients render the visual response. Never treat a client-only visual as proof of a successful game event.
5. **Give every effect a lifecycle.** Define start, stop, cancellation, owner removal, cleanup, and reuse behaviour.
6. **Optimise by measurement.** Test peak overlap, expected players, camera distance, and target device classes. Avoid unsupported universal performance promises.
7. **Prove the release.** A clean editor preview is not enough. Test in Studio at normal gameplay speed and document what was actually verified.

## RoPilot import

Import the five skill folders from this repository as separate skills. Expected structure: five `SKILL.md` files and four nested Markdown references per skill. If the importer displays a reference count for each skill, the expected count is four reference documents (five Markdown files when the main `SKILL.md` is included).

Read the relevant `SKILL.md` first, then its four supporting references. A file being present in GitHub does not prove the agent has loaded or read it for a task.

## Embedded code and testing

Luau examples inside Markdown are source guidance; importing a skill does not execute code or connect the AI to Roblox Studio. Adapt examples to the actual game's folder structure, test them in Studio, and inspect Output for runtime errors. Save a project backup before running scene-changing tools or scripts.

V2 includes workflows and example patterns, not a Roblox validator or guarantee that a game is optimised. Record test devices, scene conditions, expected effect concurrency, and measured observations before making performance claims.

## Current Roblox Creator Hub references

- [Effects overview](https://create.roblox.com/docs/effects)
- [ParticleEmitter API](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter)
- [Beams guide](https://create.roblox.com/docs/effects/beams)
- [Beam API](https://create.roblox.com/docs/reference/engine/classes/Beam)
- [Trails guide](https://create.roblox.com/docs/effects/trails)
- [Trail API](https://create.roblox.com/docs/reference/engine/classes/Trail)
- [RemoteEvent API](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent)
- [UnreliableRemoteEvent API](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)
- [Client/server runtime](https://create.roblox.com/docs/projects/client-server)
- [TweenService API](https://create.roblox.com/docs/reference/engine/classes/TweenService)
- [Debris API](https://create.roblox.com/docs/reference/engine/classes/Debris)
- [Performance optimisation](https://create.roblox.com/docs/performance-optimization/improve)

This independently authored workflow pack is not an official Roblox product. Roblox APIs and Studio interfaces can change; consult the current Creator Hub when a property or behaviour is uncertain.
