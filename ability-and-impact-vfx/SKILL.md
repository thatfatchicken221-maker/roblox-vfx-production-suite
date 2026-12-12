---
name: ability-and-impact-vfx
description: Design readable, stylised Roblox ability feedback including anticipation, release, energy travel, impact confirmation, auras, buffs, and state transitions. Keep effects non-graphic and tied to validated gameplay events.
---

# Ability and Impact VFX — V2.0

## Role

Create a consistent visual language for gameplay abilities and state changes. The effect must explain what happened, where it happened, and whether the state is temporary or ongoing. Keep it stylised, non-graphic, and clear at normal play speed.

## Event-first workflow

1. Identify the authoritative gameplay event: ability activated, ability cancelled, valid contact, buff applied, buff expired, object state changed.
2. Identify who should see it: only the activating player, nearby players, the affected player, teammates, or all players.
3. Define the visual anchor: character Attachment, world point, moving part, surface normal, or camera.
4. Choose the effect family: charge cue, travel cue, contact confirmation, aura, buff state, or environmental pulse.
5. Create the timing map and layer plan before building.
6. Match palette and silhouette to the ability's family and game art direction.
7. Integrate with the client/server event architecture. Cosmetic timing must not become proof of a gameplay outcome.
8. Test cancellation, interruption, respawn, repeated use, and overlapping states.

## Common phase grammar

- **Anticipation:** a brief cue that an action is preparing.
- **Release/travel:** clear direction and movement.
- **Contact/confirmation:** concise focal response at the validated event location.
- **Decay:** remove temporary layers and restore scene readability.

A buff or aura usually needs start, stable loop, and stop rather than all four phases.

## Effect design rules

- Use one focal form and a small number of supporting layers.
- Keep the contact effect at the real event position.
- Use a strong shape cue so gameplay meaning is not colour-only.
- Keep bright accents short and restrained.
- Use distinct silhouettes or rhythms for different states.
- Avoid random debris-like clutter and persistent visual noise.
- Keep flashes brief; preserve visibility of characters, UI, and geometry.
- Use a low-intensity fallback for frequent effects.

## Authority and timing

The server decides gameplay outcomes. The client can render anticipatory or local cosmetic feedback, but it must not display a confirmed hit, success, or state change before that result is validated. For shared effects, use a compact validated event payload and a known effect allowlist.

## Required output

Deliver an event-to-effect map, anchor and audience, phase/timing chart, layer hierarchy, cancellation rules, client/server ownership, fallback version, and test cases.

Read all four references in this folder for charge timing, contact feedback, travelling visuals, and persistent state effects.