# Effect lifecycle, cleanup, tweens, and Debris

## Lifecycle states

Treat every effect as a small state machine:
- **Created:** template cloned or pool item acquired.
- **Configured:** anchor, properties, and owner assigned.
- **Playing:** emitters, Beams, Trails, and tweens active.
- **Stopping:** no new particles/Trail segments; ongoing short-lived elements may fade.
- **Cleaned:** connections and tweens stopped; instance destroyed or fully reset.

## Cleanup contract

When an effect ends:
- set continuous ParticleEmitter.Enabled to false;
- call ParticleEmitter:Clear() when immediate particle removal is needed;
- set Beam.Enabled false;
- set Trail.Enabled false to stop new segments;
- call Trail:Clear() when immediate ribbon removal is needed;
- cancel tweens that still target the effect;
- disconnect event connections owned by the effect;
- destroy temporary anchors and folders;
- detach owner references and character listeners.

Do not destroy a container early if its visible elements are expected to finish naturally. Calculate the maximum required lifetime from the actual emitters and trails.

## Debris

Debris:AddItem(instance, lifetime) schedules an Instance for destruction. The lifetime is an upper bound rather than an exact timer. Roblox documents a hard limit of 1,000 scheduled objects; when exceeded, the oldest may be destroyed immediately. Do not schedule unbounded transient objects and assume the exact visual lifetime is guaranteed.

## TweenService

Use TweenService for compatible property interpolation. Keep a reference to tweens that may need cancellation. A newer tween targeting the same property can cancel/overwrite the earlier tween, so define ownership and interruption behaviour.

## Safe cleanup pseudocode

```lua
local function stopEffect(root: Instance)
    for _, item in ipairs(root:GetDescendants()) do
        if item:IsA("ParticleEmitter") then
            item.Enabled = false
        elseif item:IsA("Beam") or item:IsA("Trail") then
            item.Enabled = false
            if item:IsA("Trail") then
                item:Clear()
            end
        end
    end
end
```

This stops new particles/segments and immediately clears Trails. It does not clear existing particles; call ParticleEmitter:Clear() only when immediate removal is intended.

## Character and owner removal

Connect cleanup to the effect owner, not a global assumption. Handle CharacterRemoving, model destruction, cancellation, and repeated triggers. Avoid leaving an aura or Trail attached to a previous character after respawn.