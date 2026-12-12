# Roblox VFX Production Suite V3.0

**Five specialised skills · 20 production references · Markdown-only RoPilot package**

V3.0 is a production-system upgrade, not a label-only revision. It preserves five VFX disciplines and four-reference import structure while deepening design contracts, Roblox API accuracy, multiplayer event architecture, lifecycle handling, profiling and release QA.

## Skill map

| Skill | Owns | Output |
|---|---|---|
| `vfx-art-direction` | Visual design and reference translation | Brief, silhouette, layer plan, timing and acceptance |
| `particle-systems` | ParticleEmitter construction and authoring | Emitter hierarchy, property/sequence plan, texture and density checks |
| `beams-trails-and-energy` | Beam and Trail production | Attachment rig, curve/ribbon settings, motion and lifecycle |
| `ability-and-impact-vfx` | Gameplay effect sequences and states | State map, timing, event anchors, cancellation and visual feedback |
| `vfx-scripting-performance` | Luau integration and runtime validation | Event contract, dispatcher, cleanup, quality tiers, profiling and QA |

Each skill contains one `SKILL.md` plus exactly four focused Markdown references. There are five skills and 20 references. The five instruction files and 20 references are all Markdown so RoPilot can import the complete skill content without separate script files being omitted.

## V3 production workflow

1. **Define the event and audience.** Identify what the visual communicates, who sees it, its anchor and how often it can occur.
2. **Analyse supplied references.** Record observable silhouette, value, shape, motion and timing. Separate observations from guesses.
3. **Design the effect contract.** Specify hierarchy, timing, property curves, asset dependencies, owner, cancellation and acceptance criteria.
4. **Build the greybox.** Test silhouette and motion with plain shapes before glow, gradients or texture.
5. **Implement with the correct Roblox primitive.** Use ParticleEmitter, Beam, Trail or simple geometry according to actual system behaviour.
6. **Integrate safely.** Server validates the game event; client renders cosmetic presentation from a small allowlisted payload.
7. **Clean up on every exit.** Handle expiry, cancel, interrupt, character removal, respawn and reuse.
8. **Profile real load.** Test peak overlap, draw calls, transparency, frame time and target device classes.
9. **Record release evidence.** State exactly what was tested and what remains unverified.

## Cross-suite responsibilities

- VFX Art Direction decides what the effect should communicate and how it should look.
- VFX Particle/Beam/Trail skills decide which Roblox runtime systems produce that look.
- VFX Scripting owns event flow, lifecycle and performance.
- Blender Production Suite owns custom 3D mesh authoring when a stable model is required.
- UI/UX Production Suite owns interface/screen-space interaction and UI visual hierarchy.

Do not duplicate a full Blender modelling or UI engineering workflow inside the VFX pack. Define the handoff and keep one consistent art direction.

## RoPilot import

Import the five skill folders as separate skills. Expected per-skill structure: one `SKILL.md` and four Markdown references. The main instruction file plus four references may display as five Markdown files in an importer.

Read the matching skill and its four references for each task. A file existing in GitHub does not prove RoPilot has loaded it.

## Code and testing

Luau examples are implementation patterns, not automatically executed scripts or a complete game framework. Adapt service paths, instance names, game state and event contracts to the actual experience. Test in Roblox Studio, inspect Output, use multi-client tests and profile on target device classes.

The pack cannot claim Studio testing or measured performance without actual evidence. Avoid universal numeric performance promises; build budgets from the target game and actual measurements.

## Current Creator Hub references

- [ParticleEmitter API](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter)
- [Beams guide](https://create.roblox.com/docs/effects/beams)
- [Beam API](https://create.roblox.com/docs/reference/engine/classes/Beam)
- [Trail API](https://create.roblox.com/docs/reference/engine/classes/Trail)
- [RemoteEvent API](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent)
- [UnreliableRemoteEvent API](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)
- [Debris API](https://create.roblox.com/docs/reference/engine/classes/Debris)
- [TweenService API](https://create.roblox.com/docs/reference/engine/classes/TweenService)
- [Improve performance](https://create.roblox.com/docs/performance-optimization/improve)
- [MicroProfiler](https://create.roblox.com/docs/performance-optimization/microprofiler)

This independently authored skill pack is not an official Roblox product. Roblox APIs and Studio interfaces can change; consult the current Creator Hub when a property or behaviour is uncertain.
