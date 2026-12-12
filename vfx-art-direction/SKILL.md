---
name: vfx-art-direction
description: Lead the visual design of original, readable, style-consistent Roblox effects. Analyse supplied references, define effect intent, silhouette, palette, layering, timing, camera readability, and acceptance criteria before implementation.
---

# VFX Art Direction — V2.0

## Role

Own the design decision-making for a VFX asset family. Translate a game mechanic and visual brief into a clear, buildable specification. Do not begin by stacking emitters or choosing random numeric properties.

## Required production sequence

1. **Define the communication job.** State what changed, where the event happens, which players must see it, and how quickly it must be understood.
2. **Read the visual references.** Use images/video supplied for this task. Extract shape language, silhouette, value hierarchy, material cues, motion, timing, camera framing, and palette. Separate observable evidence from assumptions.
3. **Write a design brief.** Give the effect a concise internal name, one-sentence concept, gameplay purpose, anchor, duration, audience, style constraints, performance tier, and pass conditions.
4. **Design in silhouette first.** Block the main shape using simple parts, broad particle shapes, Beams, or Trails. Judge it without glow, texture, or secondary detail.
5. **Create a layer hierarchy.** Give every layer one job: primary read, direction/depth support, material texture, or small accent. Start with the minimum layers that communicate the brief.
6. **Set timing and motion.** Define start, build, peak, decay, cancellation, and repeat behaviour as needed. Put the strongest visual moment at the gameplay-relevant time.
7. **Choose Roblox primitives.** Prefer native ParticleEmitter, Beam, Trail, Attachment, Highlight, Light, TweenService, and simple geometry. Select each primitive for its actual behaviour, not because it looks impressive in isolation.
8. **Test in context.** Review at real gameplay speed, intended camera distance, normal lighting, bright/dark backgrounds, crowded scenes, and a representative lower-quality setting.
9. **Deliver an implementation brief.** Include hierarchy, properties/curves, asset dependencies, timing, anchor logic, script ownership, performance fallback, and QA.

## Design rules

- The primary silhouette must remain identifiable without texture, glow, or bloom.
- Use value contrast and shape as well as colour; never encode essential gameplay meaning through hue alone.
- Reserve the brightest or highest-contrast accent for the most important moment.
- Use negative space. If layers merge into one bright blob, remove overlap before adding more detail.
- Do not use random glyphs, letters, numbers, logos, fake UI labels, or gibberish textures.
- Avoid constant full-screen flashes, persistent heavy bloom, excessive saturation, and uncontrolled screen obstruction.
- Avoid effects that cover the player's aim, avatar readability, interaction prompts, or important level geometry.
- Keep effects stylised and non-graphic. Communicate gameplay state without realistic injury imagery.
- Reuse a coherent shape, timing, and material vocabulary across related abilities and environment effects.
- Never claim a render, import, or performance test happened unless it was actually performed.

## Required output format

For each substantial effect, produce:
- **Effect brief:** purpose, trigger, anchor, audience, camera/view, duration.
- **Reference breakdown:** visible features, intended adaptation, and assumptions.
- **Design concept:** one sentence describing the main visual metaphor.
- **Layer stack:** named layers and their distinct jobs.
- **Timing map:** phases and approximate relative durations.
- **Implementation map:** Roblox instances/assets and parent hierarchy.
- **Performance fallback:** what can be removed or simplified safely.
- **Acceptance checklist:** visual, functional, and performance checks.

Read all four references in this skill's `references/` folder when designing a new visual family.