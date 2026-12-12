# V4 Client/server VFX architecture and cosmetic event contracts

## Core boundary

**Server owns game truth:** validates ability input and game state, decides whether an event truly occurred, computes canonical position/orientation and chooses relevant clients.

**Client owns presentation:** maps an approved effect key to a local template, creates the cosmetic effect, runs camera-aware polish and cleans it up.

A rendered visual never proves a gameplay result.

## Remote choice

- RemoteEvent: reliable and ordered; use for important effect triggers that should not be silently dropped.
- UnreliableRemoteEvent: unordered and may drop updates; use only for disposable short-lived cosmetic data where loss/reordering is acceptable.
- Neither should be used as a particle-by-particle or per-frame firehose.

Keep payloads small and send only on meaningful events. Consult current Creator Hub limits before designing rate or payload assumptions; never use a throttle ceiling as a design target.

## Payload contract

A simple event may include:
- `effectKey`: string in a fixed allowlist;
- `worldCFrame`: server-computed CFrame;
- optional bounded variant;
- optional owner/entity identifier for attachment binding.

Never accept arbitrary code, arbitrary asset IDs, arbitrary instance paths, claimed hit outcomes or unrestricted parameter tables.

## Server-side example

This is called only after existing server gameplay code confirms the result and computes the position. It is not a complete ability system.

```lua
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local PlayVFX = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("PlayVFX")
local MAX_VIEW_DISTANCE = 180

local ALLOWED = {
    ImpactSmall = true,
    StatePulse = true,
}

local function broadcastConfirmedVFX(effectKey: string, eventCFrame: CFrame)
    assert(ALLOWED[effectKey], "Unknown VFX key")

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

The distance and allowlist are example project policy, not universal Roblox limits. Use the game's spatial relevance system for large player counts.

## Client dispatcher example

This pattern handles burst-only templates. Persistent auras, Beams and Trails require separate lifecycle controllers.

Assumptions:
- a RemoteEvent exists at ReplicatedStorage/Remotes/PlayVFX;
- approved Model templates exist at ReplicatedStorage/VFXTemplates;
- templates contain anchored/non-colliding cosmetic parts;
- ParticleEmitters are disabled and carry a numeric BurstCount attribute.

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

local function finite(n: number): boolean
    return n == n and n > -100000 and n < 100000
end

local function validCFrame(value: any): boolean
    if typeof(value) ~= "CFrame" then
        return false
    end

    for _, component in ipairs({value:GetComponents()}) do
        if not finite(component) then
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
                item:Emit(math.clamp(math.floor(count), 1, 120))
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
    if not ALLOWED[effectKey] or not validCFrame(worldCFrame) then
        return
    end

    playBurst(effectKey, worldCFrame)
end)
```

The count clamp is a sample policy bound. Tune it per approved effect. Validate any added variant/owner fields before use. Never let the client payload choose an arbitrary template path.

## Event-state reconciliation

For predicted local anticipation:
1. start the local cosmetic phase;
2. send the gameplay request through the game's established input path;
3. wait for authoritative result;
4. transition to confirmed release or cancel the prediction;
5. remove temporary state and connections.

Do not let cosmetic code decide the authoritative ability result.

## Verification

Use Studio multi-client testing and network simulation. Test duplicate, delayed, missing, unknown and malformed events; character replacement; missing templates; ownership change; and relevant-player filtering.
