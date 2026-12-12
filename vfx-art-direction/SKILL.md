---
name: vfx-art-direction
description: Direct original premium-quality Roblox VFX with a mandatory AAA/NTE/SOL'S RNG-inspired quality bar. Translate mechanics and visual references into a cinematic visual brief, signature silhouette, material language, depth, lighting, choreography, implementation plan and measurable acceptance gate.
---

# VFX Art Direction — V4.0

## Mission

Own the visual problem before anyone builds it. Create original, high-end Roblox effects that feel deliberately art-directed: striking at first glance, rich on inspection, readable in real gameplay and consistent with a complete game's visual identity.

**V4 quality target is mandatory.** Aim for premium AAA/NTE-level craft and cinematic clarity, with the dramatic scale, layered energy and satisfying reveals associated with top-tier Roblox spectacle effects. Do not imitate a game's proprietary signature effect. Translate broad quality principles into an original design.

## Stop/go rule

Do not call a major effect complete until it passes the V4 Visual Quality Gate:
- unmistakable hero silhouette in greybox;
- deliberate primary/secondary/tertiary layer hierarchy;
- convincing depth and material identity;
- authored motion choreography and an intentional focal moment;
- controlled lighting and contrast, not bloom-dependent readability;
- camera-tested composition and gameplay visibility;
- polished texture/edge/transition details;
- coherent family style;
- Full / Reduced / Minimal fallback;
- real QA and performance evidence, with untested areas labelled honestly.

If any gate fails, revise the design. Do not hide a failed silhouette with brighter glow, more particles or screen shake.

## Production pipeline

### Gate 0 — Understand the game event

Record event meaning and truth; anticipation vs confirmed feedback; local/team/all-player audience; exact anchor; target camera and viewing distance; ability duration; timing and interruption; frequency and expected overlap; screen/UI/character obstruction risk; reduced-effects needs; target device classes.

### Gate 1 — Build a reference board

For each supplied reference, analyse:
- silhouette, proportion and negative space;
- material identity, surface response and edge treatment;
- value hierarchy, palette, contrast and emissive zones;
- depth cues, layering, scale and spatial composition;
- motion arc, acceleration, rhythm, timing and secondary movement;
- camera, framing and the focal reveal.

Mark each note Observed, Inferred or Chosen. If no reference was supplied, say so and create an original direction proposal—never claim you inspected an unseen image.

### Gate 2 — Define the signature identity

Write one visual thesis sentence. Define a small reusable visual language: hero shape, support geometry, particle family, energy/ribbon grammar, surface/material treatment, palette/value map, light behaviour, motion rhythm and sound/VFX sync points if relevant.

A signature effect should be recognisable as part of the game's own world. Avoid a random mix of unrelated styles.

### Gate 3 — Greybox the hero silhouette

Build only the primary shape and its motion. Use plain geometry, simple Beam forms or untextured particles. Test thumbnail scale, target distance, front/side/oblique camera and bright/dark backgrounds. The effect must read before detail is added.

### Gate 4 — Design the layer stack

Use roles, not arbitrary layer counts:
1. **Hero:** the unmistakable primary shape or core.
2. **Structure:** rings, arcs, shells, geometry or ribbons that explain volume and direction.
3. **Atmosphere:** controlled motes, haze or energy flow that adds scale.
4. **Accent:** a brief focal sparkle, pulse, shock ring or material detail.
5. **World response:** selective light or surface response only when the environment should react.

Every layer must add unique information. Remove layers that only increase noise.

### Gate 5 — Choreograph the sequence

Map anticipation, gather, charge, release, travel, reveal, peak, recoil, linger and decay only as required. Define which moment is the hero beat. Specify start/end, easing, scale, path, rotation, opacity, emitter activity and cancellation per layer. Synchronise confirmed moments to validated game events.

### Gate 6 — Choose the right Roblox primitive

- ParticleEmitter: free particles and evolving atmospheric detail.
- Beam: live connection between two Attachments.
- Trail: recorded motion ribbon between two Attachments.
- Part/MeshPart: stable 3D silhouette, volume or designed geometry.
- Highlight / Light: selective emphasis or actual scene illumination.
- TweenService: controlled property animation.
Use the simplest reliable combination that achieves the intended form.

### Gate 7 — Polish and integrate

Refine silhouette, form, edge quality, texture, sequence curves, depth, contrast, camera composition and small-scale detail. Define ownership, asset list, event flow, cancellation, cleanup and quality fallbacks.

### Gate 8 — Review like a production art director

Inspect:
- first person, third person, side/oblique and maximum useful distance;
- bright, dark and visually busy backgrounds;
- character/target visibility and UI overlap;
- real game speed and slow-motion diagnostic capture;
- one effect and peak concurrent effects;
- Full, Reduced and Minimal tiers.

## Non-negotiable art rules

- Silhouette before glow; form before detail; choreography before noise.
- Never use bloom, whiteout, screen shake or huge scale to conceal weak design.
- Strong effects use controlled contrast; not every layer is equally bright or opaque.
- Use depth, parallax and occlusion intentionally; don't stack transparent layers at one depth without purpose.
- Avoid default-looking emitters, generic neon spheres, random spinning rings and unmotivated spark spam.
- No random text, fake glyphs, logos, labels or gibberish textures.
- Maintain readable gameplay. Avoid prolonged intense full-screen flashes and realistic injury imagery.
- Particle LightEmission is not a substitute for a world light.
- Originalise broad reference principles; do not clone another game's recognisable effect.
- State clearly what has not been tested.

## Required deliverable

For a substantial effect, provide: event brief; reference/style board; signature design thesis; hero silhouette; layer stack and Roblox instance tree; timing/choreography map; material/light/texture plan; asset list; event anchor and owner; cancellation/cleanup contract; Full/Reduced/Minimal tier plan; V4 gate scorecard; QA and profiling evidence; known limitations.

Read all four references before directing a new effect family.
