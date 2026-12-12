---
name: ability-and-impact-vfx
description: Design polished, stylised Roblox gameplay effects for ability charge/release, projectiles, impacts, auras, buffs, and state changes. Use for readable non-graphic game feedback and magical or energy-based visual effects.
---

# Ability and Impact VFX — V1.0

## Mission
Build gameplay effects that communicate state and timing without obscuring the player or scene. Effects must be stylised, non-graphic, and readable at normal gameplay speed.

## Standard effect breakdown

1. **Anticipation:** communicate that an action is preparing. Use controlled gathering, a small pulse, or an anchored cue.
2. **Release/travel:** show direction and movement with a clear core, Beam, Trail, or restrained particle stream.
3. **Contact/activation:** emphasise the event with a concise focal burst, ring, flash, or shape change.
4. **Decay:** remove secondary particles and light quickly enough to restore scene clarity.

Not all effects need all phases. A simple buff confirmation may need only activation and decay.

## Build workflow

- Define the gameplay message and trigger first.
- Choose the anchor and replication approach with the scripting skill.
- Sketch the silhouette and timeline.
- Build one primary form, one supporting motion layer, and at most a few small accents.
- Use matching palette, scale, and timing across the ability family.
- Keep screen coverage and brightness under control.
- Validate at the player's real camera distance and in multiplayer.

## Design rules

- Use rings for radial state cues, arcs for directional motion, compact bursts for confirmation, and persistent low-density particles for ongoing auras.
- Ensure the effect's centre corresponds to the actual gameplay event.
- Avoid random debris-like clutter, excessive screen flashes, and unreadable overlapping layers.
- Keep hit/activation feedback distinct from continuous ambience.
- Never use graphic injury imagery or realistic violence. Use clean, stylised shapes and colour-coded feedback.

See the references for timing grammar, activation/impact structure, projectile/aura patterns, and coordinated effect families.
