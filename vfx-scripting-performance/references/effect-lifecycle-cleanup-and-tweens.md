# Effect lifecycle, cleanup, and tweens

## Lifecycle states

Treat an effect as a small state machine:

- **Created:** template cloned or pool item acquired.
- **Configured:** anchor, properties, and any owner references assigned.
- **Playing:** emitters, Beams, Trails, and tweens are active.
- **Stopping:** no new particles/segments are created; active particles may fade.
- **Cleaned:** tweens/connections stopped and instance destroyed or returned to pool.

## Cleanup rules

- Set continuous ParticleEmitters to `Enabled = false` when the state ends.
- Set Beams to disabled when they are not required.
- Disable Trails to stop new segments; use `Clear()` for immediate removal.
- Cancel tweens when their target is destroyed or the effect is interrupted.
- Disconnect event connections owned by the effect.
- Remove temporary Instances after their last visible element has finished.

`Debris:AddItem(instance, lifetime)` schedules an Instance for destruction. Roblox documents a hard cap of 1,000 Debris items; if more are added, the oldest can be destroyed early. Treat the lifetime as an upper bound, not an exact timer or unlimited cleanup queue.

## TweenService

TweenService interpolates compatible Instance properties using TweenInfo. Avoid creating competing tweens for the same property on the same object: a newer tween can cancel/overwrite the older one. Keep references to tweens that may need cancellation.

## Example: safe one-shot template cleanup

```lua
local Debris = game:GetService("Debris")

local function playBurst(template, worldCFrame, visibleLifetime)
    assert(template and template:IsA("Model"), "Expected a Model VFX template")
    assert(typeof(worldCFrame) == "CFrame", "Expected a world CFrame")

    local effect = template:Clone()
    effect:PivotTo(worldCFrame)
    effect.Parent = workspace

    for _, descendant in ipairs(effect:GetDescendants()) do
        if descendant:IsA("ParticleEmitter") then
            descendant.Enabled = false -- this template is burst-only
            descendant:Emit(12) -- tune per effect, not as a universal default
        end
    end

    Debris:AddItem(effect, math.max(visibleLifetime, 0.1))
    return effect
end
```

The template must contain correctly parented emitters, and `visibleLifetime` must cover the longest intended particle life. Test and tune the burst count in Studio.
