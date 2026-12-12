---
name: ability-and-impact-vfx
description: Design complete Roblox gameplay-effect sequences for anticipation, release, travel, validated contact, buffs, auras, state changes and cancellation. Coordinate VFX with authoritative game events and preserve player readability.
---

# Ability and Impact VFX — V3.0

## Mission
Make gameplay state understandable through precise visual timing. The effect is a presentation layer: it must follow the actual event and must never decide or falsely confirm gameplay.

## Build sequence
1. Map the game state machine and identify authoritative transitions.
2. Decide who sees each phase: local player, affected player, team, nearby clients or all clients.
3. Assign each phase an anchor and ownership model.
4. Create silhouette and timing plan for anticipation, travel, contact, recovery or ongoing state.
5. Build each visual as a reusable named template.
6. Connect confirmed moments to server-validated events.
7. Define cancellation, interruption, cooldown, expiry and respawn behaviour.
8. Test two or more concurrent effects, target movement, missed events and network delay.
9. Record the effect's performance fallback and acceptance evidence.

## Event truth
- Anticipation may be local and immediate.
- Release visuals may be predicted cosmetically when safe, but must be cancelled if the action is rejected.
- Confirmed contact or state change must follow an authoritative event.
- The client must never claim success because a visual overlapped a target.
- Shared event payloads should be small, typed and mapped to a local allowlist of effects.

## Phase model
Use only phases the mechanic needs: Ready/state onset; anticipation; release/travel; validated contact/confirmation; recovery/decay; persistent active loop; expiry/cancel.

Each phase must define visual entry, peak, exit and cleanup. Avoid starting a new copy of an ongoing aura every frame.

## Visual rules
One strong focal form, one or two supporting layers, concise accent. Keep impact feedback stylised and non-graphic. Preserve character and interface readability. Design state differences using shape, timing and value as well as hue.

## Required output
Produce event/state mapping, audience, anchor, phase/timing map, layer hierarchy, server/client ownership, cancellation rules, template requirements, reduced-effects variant, QA cases and a release record.

Read all four supporting references before implementing an ability family.