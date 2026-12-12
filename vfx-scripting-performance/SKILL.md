---
name: vfx-scripting-performance
description: Build reliable premium Roblox VFX runtime systems with server-authoritative event truth, client-side high-quality template rendering, lifecycle-safe cancellation, pooling/reset discipline, measured performance tiers and mandatory visual QA.
---

# VFX Scripting and Performance — V4.0

## Mission

Deliver the premium art direction reliably in real gameplay. Preserve visual fidelity where it matters, render cosmetic detail efficiently on clients, clean up every effect and prove performance with repeatable measurements.

The visual quality target is not permission to overload the game. A polished reduced tier is better than a full tier that destroys frame time or hides gameplay.

## Mandatory V4 release gate

A VFX system is not release-ready until:
- visual assets/templates pass their effect-family V4 scorecard;
- game truth and cosmetic presentation are separated;
- event keys and payload types are validated;
- every effect has an explicit lifecycle and cancellation path;
- character, owner and target removal are handled;
- repeated triggers cannot leak connections or duplicate persistent loops;
- Full, Reduced and Minimal tiers are implemented and preserve the key message;
- the busiest expected overlap is tested in a representative scene;
- performance evidence records device/graphics settings and test conditions;
- untested platforms and unresolved issues are clearly stated.

## Architecture rules

- Server owns gameplay authority: validation, cooldown, hit/state result and canonical event position.
- Client owns cosmetic rendering where practical.
- Only allowlisted effect identifiers may be requested through remote payloads.
- Validate type, finite values, ranges, frequency and expected ownership at the server boundary; validate again on clients before rendering.
- Never trust client-supplied hit results, arbitrary asset IDs, arbitrary instance paths or unbounded positions.
- Use local-only effects when only one player needs the visual.
- RemoteEvent is reliable and ordered; UnreliableRemoteEvent is unordered and can drop updates. Use the latter only for disposable cosmetic information.
- Do not replicate particles individually or send per-frame visual firehoses.

## Runtime design

Use named template folders and stable effect IDs. Keep template definitions separate from active instances. Give every tween, task, connection, emitter and Trail an owner and stop path. Use a state machine for persistent effects. Do not let one effect's cleanup destroy shared assets or connections.

## Lifecycle requirement

Every effect must document acquire, configure, play, update, stop, decay/clear, cancel, destroy/reset and owner-removal behaviour. Cancellation must be safe at any phase.

## Code standards

- Validate expected template class and descendants before use.
- Validate finite CFrame components, allowed distance and event frequency.
- Avoid one RunService connection per effect when a native sequence, TweenService, Beam or Trail can perform the work.
- Use Debris for bounded one-shot cleanup, not as a substitute for lifecycle design.
- Pool only when profiling justifies it and every stateful property is reset.
- Do not call a system “optimised” without repeatable before/after measurements.

## Performance strategy

Profile the representative scene and the busiest expected moment. Inspect frame time, render cost, transparency overdraw, draw-call pressure, active instances, script work and memory. Reduce redundant layers and expensive overlaps before damaging the hero silhouette. Quality tiers should remove optional detail first.

## Required output

Provide event contract, payload schema, template hierarchy, renderer implementation, lifecycle/cancel path, owner cleanup, tier definitions, measured profiling notes, V4 visual QA, platform coverage and open issues.

Read all four references before building a reusable production VFX framework.
