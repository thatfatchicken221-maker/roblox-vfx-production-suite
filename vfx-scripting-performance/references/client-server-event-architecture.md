# Client/server VFX architecture and event contracts

## Responsibility split

**Server**
- validates ability use and game state;
- decides whether an event truly occurred;
- computes/validates canonical event position and orientation;
- decides which clients need the visual;
- sends a small allowlisted effect key and required presentation data.

**Client**
- validates the payload shape again;
- maps effect key to a local template;
- creates/animates the visual;
- handles camera-local polish;
- cleans the instance when the event lifetime ends.

A client visual is never proof of a game outcome.

## Remote selection

- **RemoteEvent:** use when reliable, ordered delivery is required.
- **UnreliableRemoteEvent:** use only for ephemeral cosmetic updates where dropping or reordering is acceptable.
- Do not use either for a per-particle or per-frame firehose. Keep payloads small and fire only on meaningful events.

Creator Hub currently documents an approximate 500 client-to-server requests/second rate limit shared across RemoteEvents and UnreliableRemoteEvents of the same type per client. This is a throttle ceiling, not a target; production VFX should be dramatically sparser. UnreliableRemoteEvent payloads over 1,000 bytes are dropped. Keep cosmetic payloads tiny.

## Payload contract

A simple cosmetic event may contain:
- effectKey: string from a fixed allowlist;
- worldCFrame: server-computed CFrame;
- optional bounded style variant;
- optional owner/entity identifier when client attachment is needed.

Do not accept arbitrary Instance paths, arbitrary asset IDs, claimed hit outcomes or unrestricted parameters.

## Server-side example

Call this only after existing server gameplay code confirms the event and computes the position. It does not validate or implement the game mechanic itself.

```lua
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local PlayVFX = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("PlayVFX")
local MAX_VIEW_DISTANCE = 180

local function broadcastConfirmedVFX(effectKey: string, eventCFrame: CFrame)
    assert(effectKey == "ImpactSmall" or effectKey == "StatePulse", "Unknown VFX key")

    for _, player in Players:GetPlayers() do
        local character = player.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")

        if root and root:IsA("BasePart") then
            if (root.Position - eventCFrame.Position).Magnitude <= MAX_VIEW_DISTANCE then
                PlayVFX:FireClient(player, effectKey, eventCFrame)
            end
        end
    end
end

return broadcastConfirmedVFX
```

The allowlist and distance are example project policy, not a universal Roblox limit. For large games, use the experience's existing spatial relevance system rather than iterating all players for every event.

## Client-side dispatcher example

Place this LocalScript in StarterPlayerScripts. Create a RemoteEvent at ReplicatedStorage/Remotes/PlayVFX and store approved burst-only Model templates under ReplicatedStorage/VFXTemplates. Each template should contain anchored, non-colliding visual parts and disabled ParticleEmitters with a numeric BurstCount attribute. Do not put live Trails or persistent Beams in these one-shot templates.

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Debris = game:GetService("Debris")

local PlayVFX = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("PlayVFX")
local Templates = ReplicatedStorage:WaitForChild("VFXTemplates")

local ALLOWED = {
    ImpactSmall = true,
    StatePulse = true,
}

local activeFolder = workspace:FindFirstChild("ClientVFX")
if not activeFolder then
    activeFolder = Instance.new("Folder")
    activeFolder.Name = "ClientVFX"
    activeFolder.Parent = workspace
end

local function isFinite(value: number): boolean
    return value == value and value > -100000 and value < 100000
end

local function isValidCFrame(value: any): boolean
    if typeof(value) ~= "CFrame" then
        return false
    end

    for _, component in ipairs({ value:GetComponents() }) do
        if not isFinite(component) then
            return false
        end
    end

    return true
end

local function playBurst(effectKey: string, worldCFrame: CFrame)
    local template = Templates:FindFirstChild(effectKey)
    if not template or not template:IsA("Model") then
        warn("Missing VFX template:", effectKey)
        return
    end

    local effect = template:Clone()
    effect:PivotTo(worldCFrame)
    effect.Parent = activeFolder

    local maxLifetime = 0.25
    for _, item in ipairs(effect:GetDescendants()) do
        if item:IsA("ParticleEmitter") then
            item.Enabled = false
            local count = item:GetAttribute("BurstCount")

            if typeof(count) == "number" and count > 0 then
                local safeCount = math.clamp(math.floor(count), 1, 120)
                item:Emit(safeCount)
            end

            maxLifetime = math.max(maxLifetime, item.Lifetime.Max)
        end
    end

    Debris:AddItem(effect, maxLifetime + 0.5)
end

PlayVFX.OnClientEvent:Connect(function(effectKey, worldCFrame)
    if typeof(effectKey) ~= "string" or #effectKey > 40 then
        return
    end
    if not ALLOWED[effectKey] or not isValidCFrame(worldCFrame) then
        return
    end

    playBurst(effectKey, worldCFrame)
end)
```

This example is intentionally limited to one-shot ParticleEmitter burst templates. Persistent auras, Beams and Trails need their own stop/cancel lifecycle and should not be placed in a burst-only model. The count clamp is an example safety bound; tune it to each approved effect.

## Client-side validation
Check key, type, finite position and expected template before cloning. A client may safely ignore malformed or unknown visual events. Never let a payload choose arbitrary code or assets.

## Testing
Use Studio multi-client tests and network simulation. Check missing listener, delayed event, dropped unreliable event, duplicate event, character replacement and template not found.