---
name: vfx-scripting-performance
description: Integrate Roblox VFX with safe Luau architecture, server-authoritative game events, client-side presentation, reusable templates, lifecycle cleanup, pooling, profiling, quality fallbacks, and release QA.
---

# VFX Scripting and Performance — V2.0

## Role

Make VFX systems reliable at gameplay scale. Separate authoritative game logic from cosmetic rendering, make every effect lifecycle explicit, and measure real performance rather than inventing universal budgets.

## Architecture rules

- Server owns game truth: eligibility, outcomes, cooldowns, state, and event timing.
- Client owns local visual presentation where practical.
- Only allowlisted effect keys may be spawned from event payloads.
- Validate payload types, positions, optional parameters, and rate/frequency.
- Do not let a client-supplied key, position, or claimed result decide game state.
- Prefer local-only effects when no other player needs to see them.
- Use RemoteEvent when reliable, ordered delivery matters.
- Consider UnreliableRemoteEvent only for short-lived cosmetic events where a lost or out-of-order message is acceptable.
- Never send one network message per particle or per frame.

## Lifecycle contract

Every effect must define:
1. acquisition/clone;
2. placement and configuration;
3. play/start;
4. stop new emissions;
5. wait for or clear remaining visible elements;
6. cancel tweens and disconnect owned connections;
7. destroy or reset fully before reuse.

Effects must handle cancellation, character replacement, repeated activation, missing templates, streaming/removed anchors, and unexpected parent destruction.

## Implementation standards

- Use a dedicated client effect folder and a known template folder.
- Give templates stable names and documented attachment hierarchy.
- Check required children before using them.
- Use Debris for simple one-shot cleanup when a fixed upper lifetime is appropriate; remember its documented hard maximum of 1,000 scheduled objects and treat lifetime as an upper bound.
- Use pooling only for high-frequency reuse with a complete reset contract.
- Avoid a RunService connection per particle/effect where a tween, emitter sequence, Beam, or Trail can do the work.
- Avoid changing many ParticleEmitter properties every frame.
- Do not claim measured performance without a representative test.

## Reusable one-shot template pattern

The following is a reference pattern for a Model template containing disabled burst emitters. Adapt names, counts, and lifetime to the actual template. Store it in a ModuleScript or LocalScript used by the client; do not blindly paste into a server script.

```lua
local Debris = game:GetService("Debris")

local function getMaxParticleLifetime(root: Instance): number
    local maxLifetime = 0

    for _, item in ipairs(root:GetDescendants()) do
        if item:IsA("ParticleEmitter") then
            maxLifetime = math.max(maxLifetime, item.Lifetime.Max)
        elseif item:IsA("Trail") then
            maxLifetime = math.max(maxLifetime, item.Lifetime)
        end
    end

    return maxLifetime
end

local function playBurst(template: Model, worldCFrame: CFrame, parent: Instance)
    assert(template and template:IsA("Model"), "Expected a Model VFX template")

    local effect = template:Clone()
    effect:PivotTo(worldCFrame)
    effect.Parent = parent

    for _, item in ipairs(effect:GetDescendants()) do
        if item:IsA("ParticleEmitter") then
            item.Enabled = false
            local count = item:GetAttribute("BurstCount")
            if typeof(count) == "number" then
                item:Emit(math.clamp(math.floor(count), 0, 100))
            end
        end
    end

    local lifetime = getMaxParticleLifetime(effect)
    Debris:AddItem(effect, math.max(lifetime + 0.25, 0.5))
end

return playBurst
```

Template contract: all emitters used by this helper are burst-only and disabled in the source template; any active Beam/Trail must have its own explicit lifecycle. The example clamps authored BurstCount and is not a replacement for profiling.

## Performance workflow

1. Remove layers that add no information.
2. Reduce overlapping emitters, lights, and unique textures.
3. Tune Rate and Lifetime together.
4. Avoid frequent emitter property writes.
5. Add a low-effects mode that preserves the primary read.
6. Pool only after profiling proves frequent clone/destroy is material.
7. Test peak concurrency with expected players and effects.
8. Record device class, scene, visible player count, and observed result.

Read all four references in this folder before building a reusable or multiplayer VFX system.