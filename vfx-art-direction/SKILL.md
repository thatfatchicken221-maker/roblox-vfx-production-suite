---
name: vfx-art-direction
description: Design original, readable, style-consistent Roblox visual effects from a brief and visual references. Use before constructing particles, beams, trails, ability effects, or environmental VFX.
---

# VFX Art Direction — V1.0

## Mission
Turn the brief into a clear visual design before building instances. The result should communicate one idea quickly, read at gameplay distance, and belong to the game's visual identity.

## Required process
1. **Understand the use case.** Identify what triggers the effect, what it communicates, where it appears, how long it lasts, whether it follows an object, and whether it is seen in first or third person.
2. **Study references.** Use supplied images or clips as evidence. Extract silhouette, scale, palette, contrast, layering, motion rhythm, and material response. Do not copy protected characters or branded signatures wholesale; derive an original design language.
3. **Write a one-sentence concept.** State the subject, visual metaphor, energy/material feel, and intended player read.
4. **Create a layer plan.** Usually define a primary shape, one supporting motion/texture layer, and a restrained accent. Each layer must have a distinct job.
5. **Define timing.** Break the effect into readable phases such as anticipation, action, peak, and decay. Tiny effects may skip phases.
6. **Choose Roblox primitives.** Prefer the simplest appropriate combination of ParticleEmitter, Beam, Trail, Attachment, light, Highlight, and tweens.
7. **Review in context.** Inspect at intended camera distance, gameplay speed, lighting, and background. Remove anything that does not improve communication.

## Quality rules
- Prioritise silhouette and timing over particle count.
- Keep a strong value hierarchy: the important shape must remain visible against likely backgrounds.
- Use a small deliberate palette. Reserve the brightest value for the focal moment.
- Use negative space so layers do not collapse into a noisy blob.
- Motion must have a readable direction and centre of action.
- Reuse a consistent shape vocabulary across a game's VFX family.
- Do not add random symbols, letters, numbers, logos, UI labels, or gibberish textures.
- Avoid constant full-screen bloom, excessive saturation, and every-layer-is-glowing treatment.
- Keep effects non-graphic and suitable for a broad Roblox audience.

## Deliverables
Produce an effect brief, layer/timing plan, required assets and instances, integration notes, and a short QA checklist. Read the four references in this skill's `references/` folder for detailed workflows.
