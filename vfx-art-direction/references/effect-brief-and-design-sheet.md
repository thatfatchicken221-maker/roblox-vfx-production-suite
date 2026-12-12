# Effect brief and design sheet

Use this before creating an effect. Keep the brief short enough to guide production.

## Required brief

- **Effect name:** concise internal name; not rendered as text.
- **Gameplay purpose:** what the player should understand.
- **Trigger:** event, action, state change, or environment condition.
- **Anchor:** world position, character attachment, moving part, surface, or camera space.
- **View:** first person, third person, fixed camera, or distant environment.
- **Duration:** total target duration and whether any part loops.
- **Style:** stylised, soft, sharp, magical, mechanical, organic, atmospheric, etc.
- **Palette:** primary, secondary, accent, and background contrast.
- **Constraints:** mobile readability, multiplayer visibility, asset availability, and performance.

## Design statement

Write one sentence in this pattern:

> A [shape/material metaphor] effect that [communicates gameplay purpose], using [motion] and [palette], with [focal moment] as the visual emphasis.

## Layer plan

| Layer | Visual job | Candidate Roblox tool | Phase |
|---|---|---|---|
| Primary | Owns the silhouette and first read | Mesh/part, ParticleEmitter, Beam | peak/action |
| Secondary | Explains direction, depth, or material | Trail, Beam, particles | action/decay |
| Accent | Adds one controlled highlight or response | small burst, light, Highlight | peak |

Do not add a layer unless its visual job is distinct. A three-layer plan is a starting point, not a quota.

## Acceptance questions

- Can a player identify the effect's purpose at actual gameplay distance?
- Is its focal point obvious within the first few frames?
- Does it remain legible against both bright and dark backgrounds?
- Does it fit the visual family of the experience?
- Can any layer be removed without losing information? If yes, remove it unless it adds a clear stylistic benefit.
