---
name: vfx-scripting-performance
description: Engineer production Roblox VFX systems using server-validated event contracts, client-side template dispatch, typed payload validation, lifecycle cleanup, pooling reset rules, MicroProfiler/render profiling, device quality tiers and release QA.
---

# VFX Scripting and Performance — V3.0

## Mission
Make the visual system reliable, safe and maintainable under real gameplay concurrency. Separate game truth from presentation, use reusable templates, validate all event contracts, and measure actual rendering/script cost.

## Architecture rules
- Server owns gameplay authority: ability validation, state, cooldown, success/failure and canonical event position.
- Client owns local rendering of cosmetic effects where practical.
- Only allowlisted effect identifiers may be requested by a remote payload.
- Validate incoming payload types, ranges and frequency on the server.
- Never trust a client-supplied hit result, arbitrary asset ID, instance path or unbounded spawn location.
- Use local-only effects when other players do not need the visual.
- RemoteEvent is reliable and ordered; UnreliableRemoteEvent is unordered and can drop events. Use it only when losing/reordering an ephemeral cosmetic update is acceptable.
- Never replicate individual particles or send a per-frame stream when clients can render the visual locally.

## Required lifecycle
Every effect must specify acquisition, configuration, play, stop, decay/clear, connection/tween cancellation, destroy or reset, and owner-removal behaviour.

## Code standards
- Use named folders and stable template identifiers.
- Validate required descendants and template class before use.
- Keep template data separate from active effect instances.
- Give every connection, tween and task an owner and cancellation path.
- Avoid one RunService connection per effect if a native sequence, TweenService, Beam or Trail can perform the work.
- Use Debris for bounded one-shot instances, not unlimited high-frequency scheduling. Its documented hard cap is 1,000 scheduled items.
- Pool only when profiling justifies it and every property is reset before reuse.
- Never report “optimised” without a repeatable before/after measurement.

## Reference implementation
The code in the references is a pattern, not a drop-in game framework. Adapt paths, event names, effect keys, permissions and gameplay event source to the actual experience. Run it in Studio and inspect Output.

## Performance validation
Use Studio Render Stats and MicroProfiler to find the real bottleneck. Check draw calls, frame time, active instances, transparency overdraw, emitters, textures and unnecessary property writes. Particles, decals and textures can contribute significant draw-call overhead; frequent ParticleEmitter property changes can also be costly.

## Definition of done
A release requires a documented event contract, known template hierarchy, valid cleanup on every exit path, an explicit reduced tier, concurrent-player test, profiling notes and unresolved issue list. Read all four references before creating a reusable VFX framework.