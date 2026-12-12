---
name: vfx-scripting-performance
description: Implement, manage, clean up, optimise, and test Roblox VFX systems with Luau, client/server event flow, effect templates, pooling, and device-aware quality. Use when connecting effects to gameplay or shipping reusable effect systems.
---

# VFX Scripting and Performance — V1.0

## Mission
Make effects reliable, reusable, and affordable at gameplay scale. Separate gameplay authority from visual presentation, give every effect a lifecycle, and test under realistic load.

## Architecture principles

- The server validates gameplay and decides whether an event truly occurred.
- Clients render presentation effects from a small, validated event payload (effect identifier, position/orientation, and any required visual parameters).
- Do not send every particle position or replicate every visual instance when a client can render the same presentation locally.
- Store reusable templates in a controlled location such as ReplicatedStorage and clone them only when needed.
- Keep asset/template names explicit and versioned.

## Lifecycle

1. Acquire or clone the effect template.
2. Place it at the validated anchor and configure only the properties that vary.
3. Trigger burst emitters with `Emit(count)` or enable continuous emitters.
4. Start Beam/Trail/tween motion if required.
5. Stop new emission when the effect ends.
6. Clear Trail segments when immediate removal is needed.
7. Destroy the effect after its maximum visible lifetime, or return it to a correctly reset pool.
8. Handle cancellation, character removal, and repeated triggers.

## Performance workflow

Profile the real scene. Count active effect instances, emitters, particles, lights, and overlapping effects. Roblox documentation notes that particles, textures, and decals can increase draw calls, and ParticleEmitter property changes can have a significant performance impact. Avoid changing many emitter properties every frame.

Use lower density, shorter lifetimes, fewer overlapping layers, fewer unique textures, and simpler fallback effects before relying on pooling. Pooling is useful only when reset logic is correct and the object is reused often enough to justify it.

## Code quality

Use clear module boundaries, validate inputs, avoid uncontrolled loops, and avoid one RunService connection per particle. Disconnect event connections and cancel tweens when their owner ends. Avoid assuming every effect template has the same children; check required instances before use.

See the references for client/server architecture, cleanup, pooling/quality, and QA.
