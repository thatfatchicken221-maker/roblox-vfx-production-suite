---
name: vfx-art-direction
description: Lead end-to-end art direction for original Roblox VFX. Translate mechanics and supplied visual references into a signed-off effect brief, silhouette, material language, timing map, implementation plan, and measurable acceptance criteria.
---

# VFX Art Direction — V3.0

## Mission
Own the visual problem before anyone builds the effect. Convert the gameplay requirement and visual evidence into a precise, original effect design that survives Roblox camera angles, real gameplay speed, crowded scenes, and varied device quality.

This skill is the design authority for the VFX suite. It does not replace Blender modelling for custom 3D meshes or UI/UX design for screen-space interface effects. Hand off those parts explicitly while retaining one coherent art direction.

## Production pipeline

### Gate 0 — Understand the actual game event
Record what has happened or is about to happen; whether the cue is anticipation, confirmed feedback, ambient state, or interface feedback; which players must see it; the world anchor/rig attachment/surface/screen-space context; intended camera and viewing distance; duration, loop and cancellation behaviour; frequency and expected simultaneous instances; and performance/accessibility constraints.

Never design a confirmed-success visual for an event that has not been validated by gameplay logic.

### Gate 1 — Analyse visual references
Use supplied images or clips as evidence. Record silhouette, scale, value, palette, edge quality, materials, motion, rhythm, camera framing and layer roles. Mark observations as observed, inferred or chosen. Do not invent details hidden by crops or low resolution.

### Gate 2 — Define the visual contract
Write a one-sentence concept and a layer plan. The main shape must have one clear job. Every secondary layer must add direction, depth, material or state information. If a layer has no unique job, remove it.

### Gate 3 — Greybox the silhouette
Build with plain shapes, untextured emitters, solid Beams or simple parts. Review at target scale and camera distance before glow, gradients, texture or extra particles.

### Gate 4 — Design timing and motion
Create a phase timeline. Align the visual peak with the actual gameplay event. Define cancel, interrupt, respawn and repeated-trigger behaviour before scripting.

### Gate 5 — Choose the right primitive
- ParticleEmitter: detached or drifting 2D particles.
- Beam: a live connection between two Attachments.
- Trail: a ribbon recording two moving Attachments over time.
- Part/MeshPart: stable 3D silhouette or volume.
- Highlight/Light: selective emphasis, not a substitute for form.
- TweenService: controlled interpolation of compatible properties.
Use the simplest system that produces the required result.

### Gate 6 — Polish and integrate
Use a restrained value hierarchy, coherent palette, clean edge treatment and motion with a readable direction. Define effect ownership, asset dependencies, script integration and performance fallbacks.

### Gate 7 — Prove it in context
Test normal speed, slow-motion diagnosis, first/third person, close/far views, bright/dark backgrounds, busy geometry, multiple simultaneous characters and the reduced-quality version.

## Non-negotiable quality rules
- The effect must read without relying on bloom or texture.
- Silhouette and value hierarchy outrank particle count and visual noise.
- Colour cannot be the only indicator of gameplay state.
- Preserve character, UI, aiming and level readability.
- Avoid random glyphs, labels, logos, numbers, placeholder text and gibberish textures.
- Keep flashes brief and non-graphic; do not use realistic injury imagery.
- Do not fake physical illumination with particle additive blending. Use a real Light only when world illumination is actually required.
- Do not copy a distinctive protected effect wholesale. Translate design principles into an original shape, palette, timing and arrangement.
- Never claim an effect was imported, tested or optimised without evidence.

## Required deliverable
Every substantial VFX task ends with: effect brief; reference breakdown; layer hierarchy; timing chart; Roblox instance tree; key property/sequence values; asset requirements; anchor and owner; cancellation/cleanup contract; performance fallback; QA checklist; known limitations.

Read all four references in this skill before directing a new effect family.