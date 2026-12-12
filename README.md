# Roblox VFX Production Suite V1.0

**Five specialised skills · 20 supporting references · Markdown-only package**

This suite helps an AI production agent design, build, script, optimise, and review polished real-time visual effects for Roblox experiences. It focuses on readable, stylised, game-ready effects rather than generic stacks of glowing particles.

## Skills

| Skill folder | Responsibility |
|---|---|
| `vfx-art-direction` | Translate a visual brief and supplied references into a coherent effect design. |
| `particle-systems` | Build ParticleEmitter effects using attachments, sequences, shapes, textures, and flipbooks. |
| `beams-trails-and-energy` | Design and tune Beams, Trails, ribbons, arcs, and connected energy effects. |
| `ability-and-impact-vfx` | Create stylised charge, release, projectile, impact, aura, and feedback effects. |
| `vfx-scripting-performance` | Implement safe effect lifecycles, client presentation, cleanup, pooling, performance checks, and QA. |

Each skill contains one `SKILL.md` and four focused documents inside its own `references/` folder. Every reference is deliberately compact so the individual skill remains comfortably below common per-skill importer limits.

## How the agent should work

1. Read the relevant `SKILL.md` first.
2. Read the specific references named by that skill for the requested effect.
3. Use the user's supplied visual references whenever available. Analyse silhouette, shape language, palette, timing, density, and camera readability before building.
4. Build a small, coherent effect hierarchy with clear primary, secondary, and accent layers. Avoid random particle spam, excessive glow, clutter, fake text, and decorative noise.
5. Implement with real Roblox instances and documented properties. Do not invent APIs or claim a feature was tested when it was not.
6. Test in Studio from the intended camera distance, at gameplay speed, and on lower-powered devices where possible.

## Import notes

Import the five skill folders as separate skills. Expected layout: five `SKILL.md` files and four nested Markdown references per skill. If your importer has a reference limit, keep the four references grouped under their matching skill folder.

Lua code shown in Markdown is source guidance; importing a skill does not execute it. Scripts must be created in Roblox Studio and tested in the target experience. A VFX skill cannot independently publish assets, create image textures, or verify runtime performance unless the connected tools and project provide those capabilities.

## Technical reference links

- ParticleEmitter: https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter
- Effects overview: https://create.roblox.com/docs/effects
- Beams: https://create.roblox.com/docs/effects/beams
- Beam API: https://create.roblox.com/docs/reference/engine/classes/Beam
- Trail API: https://create.roblox.com/docs/reference/engine/classes/Trail
- TweenService: https://create.roblox.com/docs/reference/engine/classes/TweenService
- Debris: https://create.roblox.com/docs/reference/engine/classes/Debris
- Performance optimisation: https://create.roblox.com/docs/performance-optimization

This is an independent community-made workflow pack, not an official Roblox product. Roblox APIs and Studio interfaces can change; check current Creator Hub documentation when property behaviour is uncertain.
