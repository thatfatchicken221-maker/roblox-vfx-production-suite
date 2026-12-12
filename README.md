# Roblox VFX Production Suite V4.0

**5 specialist skills · 20 focused references · 4 references per skill · Markdown-only RoPilot package**

V4.0 makes **premium AAA / NTE-inspired cinematic presentation and SOL'S RNG-scale VFX spectacle** a mandatory visual acceptance standard across the entire suite. It is a design target, not a claim that Roblox can reproduce every proprietary rendering feature of another game or that this pack has been Studio-tested.

The goal is not “more particles.” The goal is deliberate, layered, high-fidelity effects with a powerful silhouette, convincing material language, controlled lighting, authored motion, strong timing, cinematic composition and professional polish—while keeping gameplay readable and performance measurable.

## Mandatory V4 visual quality gate

Every major effect must pass all gates before it is called complete:

1. **Hero silhouette:** unmistakable at gameplay distance with glow, texture and secondary layers disabled.
2. **Material identity:** the visual reads clearly as energy, crystal, liquid, smoke, metal, flame-like stylisation, light or another chosen material—not generic neon.
3. **Layer hierarchy:** a designed core, secondary structure and restrained accents each have a distinct job. No random layer stacking.
4. **Depth and volume:** spatial form, parallax, occlusion and perspective feel intentional. A flat billboard is used only when the effect needs one.
5. **Motion choreography:** anticipation, acceleration, release, travel, impact, recoil and decay are timed to the mechanic. Use only the phases the effect needs.
6. **Lighting discipline:** contrast, emissive blending, selective real lights and environment response are balanced. Bloom is never used to hide weak geometry.
7. **Camera composition:** the effect reads in real gameplay framing and does not drown the character, target, UI or environment.
8. **Micro-detail polish:** edge quality, texture resolution, flipbook pacing, small accents and transitions are authored—not random noise.
9. **Consistency:** effect families share shape language, material grammar, palette logic, timing and level of finish.
10. **Performance fallback:** Full, Reduced and Minimal versions preserve the essential gameplay message and are tested at expected concurrency.

**Automatic rejection:** generic default particles; a single oversized neon ball passed off as a finished ultimate; random sparks with no visual hierarchy; excessive bloom/whiteout; unmotivated rotating rings; unreadable layered transparency; placeholder glyphs/text; copied signature effects; or a claim of AAA quality based only on brightness or particle count.

## Skill map

| Skill | Owns | Required output |
|---|---|---|
| `vfx-art-direction` | Art direction, reference translation, quality gate | Visual brief, mood/material board, silhouette, layer stack, choreography and review scorecard |
| `particle-systems` | ParticleEmitter craft and animated particle material | Emitter rig, shape/motion plan, authored lifetime curves, texture/flipbook spec and density budget |
| `beams-trails-and-energy` | Beams, Trails, ribbons and energy geometry | Rigged paths, curvature, width hierarchy, texture flow and camera-tested motion |
| `ability-and-impact-vfx` | Full ability choreography, impacts, auras and state changes | State map, timed phases, event anchors, signature moments and cancellation path |
| `vfx-scripting-performance` | Luau runtime, event architecture and optimisation | Validated event contract, client renderer, lifecycle, pooling rules, quality tiers and profiling evidence |

Each skill contains one `SKILL.md` and exactly four Markdown references. Keep these five specialist skills separate when importing. Do not merge this pack with Blender modelling or UI/UX engineering skills.

## V4 production workflow

1. **Understand the mechanic.** Identify the true game event, audience, anchor, camera, gameplay risk and concurrency.
2. **Study references.** Analyse supplied references for silhouette, material, form, lighting, motion, rhythm and framing. Separate observation from inference.
3. **Art-direct a signature effect.** Define a distinct original identity for the effect family and its role in the game's overall visual language.
4. **Block the hero shape.** Prove the silhouette in greybox before adding particles, texture, bloom or detail.
5. **Build depth and layers.** Establish core, structural support, atmosphere and accents, each with a clear visual purpose.
6. **Choreograph motion.** Time every layer against the real event and camera, then define interruptions and decay.
7. **Implement with the correct Roblox systems.** Use ParticleEmitter, Beam, Trail, parts/meshes, lights and TweenService intentionally.
8. **Integrate safely.** Server confirms gameplay truth; clients render cosmetic presentation from allowlisted event data.
9. **Validate at full load.** Test camera angles, backgrounds, overlapping effects, player counts and quality tiers.
10. **Release with evidence.** Document visual gate results, runtime tests, measured performance and limitations.

## Reference-led visual direction

Use a reference when supplied. If none is supplied, propose a concise original style board before construction: silhouette family, material vocabulary, palette/value map, lighting approach, motion grammar and quality target. Never pretend to have viewed references that were not provided.

Use AAA/NTE as broad quality aspirations: cinematic readability, crafted materials, layered depth, coherent art direction and premium presentation. Use SOL'S RNG as a broad spectacle aspiration: dramatic scale, satisfying reveals, strong energy layering and memorable timing. **Do not copy distinctive proprietary effect designs.** Build an original visual identity for the user's game.

## Cross-suite ownership

- VFX Art Direction decides what the effect communicates and how it should look.
- Particle / Beam / Trail skills own the Roblox runtime construction of those elements.
- VFX Scripting owns event flow, object lifecycle, client/server boundaries and performance.
- Blender Production Suite owns custom mesh modelling and mesh asset preparation.
- UI/UX Production Suite owns interface layout and screen-space interaction.

Coordinate handoffs; do not duplicate entire Blender or UI workflows inside this pack.

## RoPilot import

Import the five skill folders as separate skills. Each folder should contain exactly one `SKILL.md` and four Markdown references. A tool that shows five Markdown files per skill is showing the instruction file plus its four references.

Replace the existing VFX skills with the V4 versions. Leave other separate skill packs enabled; they cover different disciplines.

## Code, verification and limits

Code examples are implementation patterns, not automatically executed scripts or a complete game framework. Adapt service paths, names, permissions, event source and game state to the real experience. Test in Roblox Studio, inspect Output, use multi-client tests and profile target devices.

A repository commit verifies the text files and folder structure only. It does not prove RoPilot import, visual quality in Studio, asset availability or measured performance. Never claim those tests without evidence. Roblox engine capabilities and Creator Hub documentation can change; consult current API documentation when uncertain.

## Creator Hub references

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

This independently authored skill pack is not an official Roblox product.
