-- ALEMANHA HUB | GAKURAN AUTO PARRY
-- Executor: Delta | Built from the supplied Gakuran dump | M1 + M2

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local ENV = (getgenv and getgenv()) or _G

-- Clean up a previous execution first.
if type(ENV.ALEMANHA_HUB_CLEANUP) == "function" then
    pcall(ENV.ALEMANHA_HUB_CLEANUP)
end

local Settings = {
    Enabled = false,
    ParryDistance = 15,
    ParryRotation = 180,
    Cooldown = 0.11,
    PerfectBlockWindow = 0.125,
    ParryLead = 0.035,
    BlockHold = 0.19,
    AttackerFacingDot = 0.15,
    AutoCounterEnabled = true,
    AutoCounterStartDelay = 0.08,
    AutoCounterRetryWindow = 1.0,
    AutoCounterRetryInterval = 0.12,
    AutoCounterMaxDistance = 18,
    Debug = true,
}

local Connections = {}
local CharacterConnections = {}
local LastParry = 0
local AutoBlockOwned = false
local BlockToken = 0
local EnableToken = 0
local CounterToken = 0
local LastCounterAt = 0
local HookedMethods = {}

local LastPrimarySignal = setmetatable({}, { __mode = "k" })
local LastFallbackSignal = setmetatable({}, { __mode = "k" })
local LastQueuedImpact = setmetatable({}, { __mode = "k" })
local SeenTracks = setmetatable({}, { __mode = "k" })
local SeenM1Tracks = setmetatable({}, { __mode = "k" })
local AttachedCharacters = setmetatable({}, { __mode = "k" })

local function keepConnection(connection)
    if connection then
        table.insert(Connections, connection)
    end
    return connection
end

local function keepCharacterConnection(character, connection)
    if not CharacterConnections[character] then
        CharacterConnections[character] = {}
    end
    table.insert(CharacterConnections[character], connection)
end

local function safeDisconnect(connection)
    pcall(function()
        connection:Disconnect()
    end)
end

-- Exact module path confirmed in the supplied dump:
-- ReplicatedStorage.CombatSystemClient.Combat.Base.Block
local Block
local BlockModuleOK, BlockModuleResult = pcall(function()
    local combatClient = ReplicatedStorage:WaitForChild("CombatSystemClient", 15)
    local combat = combatClient and combatClient:WaitForChild("Combat", 15)
    local base = combat and combat:WaitForChild("Base", 15)
    local blockModule = base and base:WaitForChild("Block", 15)
    assert(blockModule and blockModule:IsA("ModuleScript"), "Block ModuleScript not found")
    return require(blockModule)
end)

if BlockModuleOK then
    Block = BlockModuleResult
else
    warn("[ALEMANHA HUB] Failed to load Block module: " .. tostring(BlockModuleResult))
end

if type(Block) ~= "table" or type(Block.Block) ~= "function" or type(Block.Unblock) ~= "function" then
    warn("[ALEMANHA HUB] Block.Block / Block.Unblock are unavailable. Auto Parry cannot run.")
end

-- Combat modules and current style data from the live Gakuran build.
local CombatAnimationUtils
local CombatConfig
local CombatStepUtils
local CombatAwakenedUtils
local CombatUtils
local CombatM1Module
local CombatM2Module

local function safeRequire(instance)
    if not instance or not instance:IsA("ModuleScript") then
        return nil
    end
    local ok, result = pcall(require, instance)
    if ok then
        return result
    end
    return nil
end

pcall(function()
    local shared = ReplicatedStorage:WaitForChild("Shared", 15)
    local utils = shared and shared:WaitForChild("Utils", 15)
    local configFolder = shared and shared:WaitForChild("Config", 15)
    local packages = ReplicatedStorage:WaitForChild("Packages", 15)

    CombatAnimationUtils = safeRequire(utils and utils:FindFirstChild("CombatAnimationUtils"))
    CombatConfig = safeRequire(configFolder and configFolder:FindFirstChild("CombatConfig"))
    CombatStepUtils = safeRequire(utils and utils:FindFirstChild("CombatStepUtils"))
    CombatAwakenedUtils = safeRequire(utils and utils:FindFirstChild("CombatAwakenedUtils"))
    CombatUtils = safeRequire(packages and packages:FindFirstChild("CombatUtils"))

    local combatClient = ReplicatedStorage:WaitForChild("CombatSystemClient", 15)
    local combat = combatClient and combatClient:WaitForChild("Combat", 15)
    local base = combat and combat:WaitForChild("Base", 15)
    CombatM1Module = safeRequire(base and base:FindFirstChild("M1"))
    CombatM2Module = safeRequire(base and base:FindFirstChild("M2"))
end)

local function log(...)
    if Settings.Debug then
        print("[ALEMANHA HUB]", ...)
    end
end

local function getCharacter()
    return LocalPlayer.Character
end

local function getRoot(character)
    if not character then
        return nil
    end

    local root = character:FindFirstChild("HumanoidRootPart")
    if root and root:IsA("BasePart") then
        return root
    end
    return nil
end

local function getDistance(attacker)
    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)

    if not attackerRoot or not localRoot then
        return math.huge
    end

    return (attackerRoot.Position - localRoot.Position).Magnitude
end

-- Rotation is checked against the attacker's current position relative to our facing.
-- 90 = front cone, 180 = front half, 360 = no local-facing cone.
local function isInsideParryRotation(attacker)
    local rotation = Settings.ParryRotation
    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    -- Rotation controls the cone around our character. 360 disables only this
    -- cone; it does not disable the attacker-facing check below.
    if rotation < 360 then
        local offset = attackerRoot.Position - localRoot.Position
        local horizontalOffset = Vector3.new(offset.X, 0, offset.Z)
        local look = localRoot.CFrame.LookVector
        local horizontalLook = Vector3.new(look.X, 0, look.Z)

        if horizontalOffset.Magnitude >= 0.001 then
            if horizontalLook.Magnitude < 0.001 then
                return false
            end

            local dot = math.clamp(horizontalLook.Unit:Dot(horizontalOffset.Unit), -1, 1)
            local angle = math.deg(math.acos(dot))
            if angle > (rotation * 0.5) then
                return false
            end
        end
    end

    -- An M1/M2 is relevant only when the attacker is also facing our character.
    -- This removes side swings that happen to be close to the rotation cone.
    local attackerLook = attackerRoot.CFrame.LookVector
    local towardVictim = localRoot.Position - attackerRoot.Position
    local horizontalAttackerLook = Vector3.new(attackerLook.X, 0, attackerLook.Z)
    local horizontalTowardVictim = Vector3.new(towardVictim.X, 0, towardVictim.Z)
    if horizontalAttackerLook.Magnitude < 0.001 or horizontalTowardVictim.Magnitude < 0.001 then
        return false
    end

    local attackDot = math.clamp(
        horizontalAttackerLook.Unit:Dot(horizontalTowardVictim.Unit),
        -1,
        1
    )
    return attackDot >= Settings.AttackerFacingDot
end

local function isValidTarget(attacker)
    if not attacker or not attacker:IsA("Model") or attacker == getCharacter() then
        return false
    end

    if not attacker:IsDescendantOf(Workspace) then
        return false
    end

    local humanoid = attacker:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health <= 0 or not getRoot(attacker) then
        return false
    end

    if attacker:GetAttribute("Ragdoll") == true or attacker:GetAttribute("Dead") == true then
        return false
    end

    if getDistance(attacker) > Settings.ParryDistance then
        return false
    end

    return isInsideParryRotation(attacker)
end

local function getOneWayPing()
    local ok, ping = pcall(function()
        return LocalPlayer:GetNetworkPing()
    end)

    if ok and type(ping) == "number" then
        -- Roblox reports round-trip latency; half is the estimated one-way trip
        -- from this client to the server for the parry input.
        return math.clamp(ping * 0.5, 0, 0.20)
    end

    return 0
end

local function canStartParry()
    if not Settings.Enabled or type(Block) ~= "table" then
        return false
    end

    local character = getCharacter()
    if not character then
        return false
    end

    if character:GetAttribute("Equip") ~= true
        or character:GetAttribute("BlockCooldown") == true
        or character:GetAttribute("GuardBroken") == true
        or character:GetAttribute("Ragdoll") == true
        or character:GetAttribute("Downed") == true
        or character:GetAttribute("Stunned") == true
        or character:GetAttribute("SpecTimeSlowed") == true
        or character:GetAttribute("ParryWindowDisabled") == true
        or character:GetAttribute("CantAnything") == true
        or character:GetAttribute("Grappling") == true
        or character:GetAttribute("M1") == true
        or character:GetAttribute("Greenzone") == true
        or character:GetAttribute("RpCombatLocked") == true
        or character:GetAttribute("StaffModPeaceMode") == true then
        return false
    end

    local states = character:FindFirstChild("States")
    if states then
        for _, stateName in ipairs({ "BeingCarried", "BeingGripped" }) do
            local state = states:FindFirstChild(stateName)
            if state and state:IsA("ObjectValue") and state.Value ~= nil then
                return false
            end
        end
    end

    -- Never cancel a block being held manually by the player.
    if character:GetAttribute("Blocking") == true and not AutoBlockOwned then
        return false
    end

    return true
end

local function performParry(attacker, attackType)
    if not canStartParry() or not isValidTarget(attacker) then
        return
    end

    local now = os.clock()
    if now - LastParry < Settings.Cooldown then
        return
    end

    local character = getCharacter()
    if not character then
        return
    end

    if AutoBlockOwned then
        pcall(Block.Unblock)
        AutoBlockOwned = false
    end

    local ok, err = pcall(function()
        Block.Block()
    end)

    if not ok then
        warn("[ALEMANHA HUB] Block.Block failed: " .. tostring(err))
        return
    end

    LastParry = now
    log("Parry input:", attackType, "from", attacker.Name)

    if character:GetAttribute("Blocking") ~= true then
        return
    end

    AutoBlockOwned = true
    BlockToken = BlockToken + 1
    local thisToken = BlockToken

    task.delay(Settings.BlockHold, function()
        if thisToken ~= BlockToken or not AutoBlockOwned then
            return
        end

        AutoBlockOwned = false
        if getCharacter() == character then
            pcall(Block.Unblock)
        end
    end)
end

local function queueParryAfter(attacker, remainingSeconds, attackType, primary)
    if not Settings.Enabled or type(remainingSeconds) ~= "number" then
        return
    end

    if not isValidTarget(attacker) then
        return
    end

    if primary then
        LastPrimarySignal[attacker] = os.clock()
    end

    local delay = remainingSeconds - getOneWayPing() - Settings.ParryLead
    delay = math.clamp(delay, 0, 1.25)
    local scheduledEnableToken = EnableToken

    task.delay(delay, function()
        if not Settings.Enabled or scheduledEnableToken ~= EnableToken then
            return
        end
        performParry(attacker, attackType)
    end)
end

local function isCounterTargetValid(attacker)
    if not attacker or not attacker:IsA("Model") or attacker == getCharacter() then
        return false
    end
    if not attacker:IsDescendantOf(Workspace) then
        return false
    end

    local humanoid = attacker:FindFirstChildOfClass("Humanoid")
    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not humanoid or humanoid.Health <= 0 or not localRoot or not attackerRoot then
        return false
    end
    if attacker:GetAttribute("Ragdoll") == true or attacker:GetAttribute("Dead") == true then
        return false
    end

    return (attackerRoot.Position - localRoot.Position).Magnitude <= Settings.AutoCounterMaxDistance
end

local function scheduleAutoCounter(attacker)
    if not Settings.Enabled or not Settings.AutoCounterEnabled or not CombatM2Module
        or type(CombatM2Module.OnM2Activated) ~= "function" then
        return
    end
    if not isCounterTargetValid(attacker) then
        return
    end

    local now = os.clock()
    if now - LastCounterAt < 0.25 then
        return
    end
    LastCounterAt = now

    CounterToken = CounterToken + 1
    local thisCounterToken = CounterToken
    local character = getCharacter()
    local scheduledEnableToken = EnableToken

    task.spawn(function()
        task.wait(Settings.AutoCounterStartDelay)
        local deadline = os.clock() + Settings.AutoCounterRetryWindow

        -- Retry briefly while the game's own post-parry lockouts clear. The
        -- game's OnM2Activated performs its normal cooldown/state validation.
        while os.clock() <= deadline do
            if thisCounterToken ~= CounterToken
                or scheduledEnableToken ~= EnableToken
                or not Settings.Enabled
                or getCharacter() ~= character then
                return
            end

            if not isCounterTargetValid(attacker) then
                return
            end

            local localRoot = getRoot(character)
            local targetRoot = getRoot(attacker)
            if not localRoot or not targetRoot then
                return
            end

            local direction = targetRoot.Position - localRoot.Position
            local flatDirection = Vector3.new(direction.X, 0, direction.Z)
            if flatDirection.Magnitude > 0.001 then
                -- Face the actual parrying opponent before invoking the game's
                -- real M2 activation method (not a guessed RemoteEvent).
                localRoot.CFrame = CFrame.lookAt(
                    localRoot.Position,
                    localRoot.Position + flatDirection.Unit
                )
            end

            local ok, err = pcall(CombatM2Module.OnM2Activated)
            if not ok then
                warn("[ALEMANHA HUB] Auto Counter M2 failed: " .. tostring(err))
                return
            end

            task.wait(Settings.AutoCounterRetryInterval)
        end
    end)
end

local function hookPerfectBlockModule(module, moduleName)
    if type(module) ~= "table" or type(module.PerfectBlocked) ~= "function" then
        warn("[ALEMANHA HUB] " .. moduleName .. ".PerfectBlocked unavailable; Auto Counter cannot observe this style event.")
        return
    end

    local original = module.PerfectBlocked
    local wrapper = function(attacker, defender, ...)
        local localCharacter = getCharacter()
        local confirmedLocalParry = Settings.Enabled
            and Settings.AutoCounterEnabled
            and defender == localCharacter
            and isCounterTargetValid(attacker)

        local results = table.pack(original(attacker, defender, ...))
        if confirmedLocalParry then
            scheduleAutoCounter(attacker)
        end
        return table.unpack(results, 1, results.n)
    end

    module.PerfectBlocked = wrapper
    table.insert(HookedMethods, {
        module = module,
        key = "PerfectBlocked",
        original = original,
        wrapper = wrapper,
    })
    log("Auto Counter listener attached:", moduleName .. ".PerfectBlocked")
end

local function normalizedAnimationId(animationId)
    if type(animationId) ~= "string" then
        return ""
    end
    return string.match(animationId, "%d+") or animationId
end

local function getStyleInfo(character)
    local style = "basic"
    local configKey = style

    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatStyleForCharacter) == "function" then
        local ok, result = pcall(CombatAnimationUtils.GetCombatStyleForCharacter, character)
        if ok and type(result) == "string" and result ~= "" then
            style = string.lower(result)
            configKey = style
        end
    end

    if CombatAwakenedUtils and type(CombatAwakenedUtils.ConfigKey) == "function" then
        local ok, result = pcall(CombatAwakenedUtils.ConfigKey, character, style)
        if ok and type(result) == "string" and result ~= "" then
            configKey = result
        end
    end

    return style, configKey
end

local function getStyleConfig(configKey, style)
    if CombatConfig and type(CombatConfig.GetStyleConfig) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleConfig, configKey)
        if ok and type(result) == "table" then
            return result
        end
        ok, result = pcall(CombatConfig.GetStyleConfig, style)
        if ok and type(result) == "table" then
            return result
        end
    end

    if CombatConfig and type(CombatConfig.Styles) == "table" then
        return CombatConfig.Styles[configKey] or CombatConfig.Styles[style]
    end

    return nil
end

local function getAnimationFolders(character, style)
    local folders = {}
    local seen = {}

    local function add(folder)
        if folder and folder:IsA("Folder") and not seen[folder] then
            seen[folder] = true
            table.insert(folders, folder)
        end
    end

    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatAnimsFolderForCharacter) == "function" then
        local ok, folder = pcall(CombatAnimationUtils.GetCombatAnimsFolderForCharacter, character)
        if ok then
            add(folder)
        end
    end

    if CombatAwakenedUtils and type(CombatAwakenedUtils.GetAnimsFolder) == "function" then
        local ok, folder = pcall(CombatAwakenedUtils.GetAnimsFolder, style)
        if ok then
            add(folder)
        end
    end

    return folders
end

local M1TrackSteps = {
    ["1stm1"] = 1,
    ["2ndm1"] = 2,
    ["3rdm1"] = 3,
    ["4thm1"] = 4,
}

local function isM2AttackAnimationName(name)
    local lowerName = string.lower(name or "")
    if lowerName == "m2" or lowerName == "m2miss" or lowerName == "momentumm2" then
        return true
    end

    if string.match(lowerName, "^m2[%w_]*$") then
        if string.find(lowerName, "success", 1, true)
            or string.find(lowerName, "ehit", 1, true)
            or string.find(lowerName, "victim", 1, true) then
            return false
        end
        return true
    end

    return false
end

local function getAttackAnimationIndex(character)
    local m1Ids = {}
    local m2Ids = {}
    local m2Names = {
        m2 = true,
        m2miss = true,
        momentumm2 = true,
    }

    local style, configKey = getStyleInfo(character)
    local folders = getAnimationFolders(character, style)

    local function indexFolder(folder)
        for _, item in ipairs(folder:GetDescendants()) do
            if item:IsA("Animation") then
                local name = string.lower(item.Name)
                local id = normalizedAnimationId(item.AnimationId)

                local step = M1TrackSteps[name]
                if step and id ~= "" then
                    m1Ids[id] = step
                end

                if isM2AttackAnimationName(name) then
                    m2Names[name] = true
                    if id ~= "" then
                        m2Ids[id] = true
                    end
                end
            end
        end
    end

    for _, folder in ipairs(folders) do
        indexFolder(folder)
    end

    -- Add every M2 animation name declared by the live CombatConfig.
    if CombatConfig and type(CombatConfig.GetStyleM2Variants) == "function" then
        -- Use the resolved config key (including @awakened / @aerial).
        -- This respects explicit M2Variants = false overrides in the latest config.
        local ok, variants = pcall(CombatConfig.GetStyleM2Variants, configKey)
        if ok and type(variants) == "table" then
            for _, variant in pairs(variants) do
                if type(variant) == "table" and type(variant.Anim) == "string" then
                    local variantName = string.lower(variant.Anim)
                    m2Names[variantName] = true

                    for _, folder in ipairs(folders) do
                        local candidate = folder:FindFirstChild(variant.Anim, true)
                        if candidate and candidate:IsA("Animation") then
                            local id = normalizedAnimationId(candidate.AnimationId)
                            if id ~= "" then
                                m2Ids[id] = true
                            end
                        end
                    end
                end
            end
        end
    end

    -- Chain-style M2 follow-ups can use a non-standard name, e.g. M2Part2.
    local styleConfig = getStyleConfig(configKey, style)
    local chain = styleConfig and styleConfig.M2ChainAnim
    if type(chain) == "table" and type(chain.Anim) == "string" then
        local chainName = string.lower(chain.Anim)
        m2Names[chainName] = true

        for _, folder in ipairs(folders) do
            local candidate = folder:FindFirstChild(chain.Anim, true)
            if candidate and candidate:IsA("Animation") then
                local id = normalizedAnimationId(candidate.AnimationId)
                if id ~= "" then
                    m2Ids[id] = true
                end
            end
        end
    end

    return m1Ids, m2Ids, m2Names
end

local function getM1Step(character, track)
    local animation
    local ok = pcall(function()
        animation = track.Animation
    end)
    if not ok or not animation then
        return nil
    end

    local name = string.lower(animation.Name or "")
    local step = M1TrackSteps[name]
    if step then
        return step
    end

    local m1Ids = getAttackAnimationIndex(character)
    local id = normalizedAnimationId(animation.AnimationId)
    return id ~= "" and m1Ids[id] or nil
end

local function getTrackPlayback(track)
    local speed = 1
    local timePosition = 0

    pcall(function()
        if type(track.Speed) == "number" and track.Speed > 0.05 then
            speed = track.Speed
        end
        if type(track.TimePosition) == "number" and track.TimePosition >= 0 then
            timePosition = track.TimePosition
        end
    end)

    return speed, timePosition
end

-- M1 timing is style/combo-specific in the new CombatConfig.
-- M1Windup remains authoritative; this config-based calculation is fallback only.
local function getM1RemainingDelay(character, track, comboStep)
    local style, configKey = getStyleInfo(character)
    local attackSpeed = 1

    if CombatUtils and type(CombatUtils.GetCharacterAttackSpeedMultiplier) == "function" then
        local ok, result = pcall(CombatUtils.GetCharacterAttackSpeedMultiplier, character)
        if ok and type(result) == "number" and result > 0 then
            attackSpeed = result
        end
    end

    local styleAnimSpeed = 1
    local scaledStyleDelay

    if CombatConfig and type(CombatConfig.GetStyleM1AnimSpeed) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM1AnimSpeed, configKey, comboStep, attackSpeed)
        if not ok or type(result) ~= "number" then
            ok, result = pcall(CombatConfig.GetStyleM1AnimSpeed, style, comboStep, attackSpeed)
        end
        if ok and type(result) == "number" and result > 0 then
            styleAnimSpeed = result
        end
    end

    if CombatConfig and type(CombatConfig.GetScaledStyleM1HitboxDelay) == "function" then
        local ok, result = pcall(CombatConfig.GetScaledStyleM1HitboxDelay, configKey, comboStep, attackSpeed)
        if not ok or type(result) ~= "number" then
            ok, result = pcall(CombatConfig.GetScaledStyleM1HitboxDelay, style, comboStep, attackSpeed)
        end
        if ok and type(result) == "number" then
            scaledStyleDelay = result
        end
    end

    if type(scaledStyleDelay) ~= "number" then
        local styleConfig = getStyleConfig(configKey, style)
        local baseDelay = CombatConfig and CombatConfig.M1
            and CombatConfig.M1.DefaultHitboxDelay or 0.32
        if styleConfig and type(styleConfig.M1HitboxDelay) == "number" then
            baseDelay = styleConfig.M1HitboxDelay
        end
        local offsets = styleConfig and styleConfig.M1HitboxDelayOffsets
        local offset = type(offsets) == "table" and offsets[comboStep] or 0
        if type(offset) ~= "number" then
            offset = 0
        end
        scaledStyleDelay = math.max(0, baseDelay + offset) / attackSpeed
    end

    local expectedTrackSpeed = attackSpeed * styleAnimSpeed
    local actualTrackSpeed, timePosition = getTrackPlayback(track)
    if actualTrackSpeed <= 0.05 then
        actualTrackSpeed = expectedTrackSpeed
    end

    -- The game converts its scaled M1 delay into animation-track time before
    -- announcing the server hit timestamp. Mirror that calculation here.
    local hitboxTrackTime = scaledStyleDelay * expectedTrackSpeed
    return math.max(0, (hitboxTrackTime - timePosition) / actualTrackSpeed)
end

local function isM2Track(character, track)
    local animation
    local ok = pcall(function()
        animation = track.Animation
    end)
    if not ok or not animation then
        return false
    end

    local m1Ids, m2Ids, m2Names = getAttackAnimationIndex(character)
    local id = normalizedAnimationId(animation.AnimationId)
    local name = string.lower(animation.Name or "")

    if id ~= "" and m2Ids[id] then
        return true
    end

    if m2Names[name] then
        return true
    end

    -- Last-resort matching for assets whose folders have not replicated yet.
    if next(m2Ids) == nil then
        return isM2AttackAnimationName(name)
    end

    return false
end

local function scaleM2HitboxDelay(delay, speed)
    if CombatConfig and type(CombatConfig.GetScaledHitboxDelay) == "function" then
        local ok, result = pcall(CombatConfig.GetScaledHitboxDelay, delay, speed)
        if ok and type(result) == "number" then
            return result
        end
    end
    return delay / math.max(speed, 0.05)
end

-- The current CombatConfig includes style-specific M2 delays, directional
-- variants and multi-hit timelines. Use its methods instead of a static timer.
local function getM2RemainingDelays(character, track)
    local style, configKey = getStyleInfo(character)
    local speed, timePosition = getTrackPlayback(track)
    local elapsed = timePosition / speed

    local variantId
    if CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function" then
        local ok, result = pcall(CombatStepUtils.ResolveM2VariantId, configKey, character)
        if ok then
            variantId = result
        end
    end

    local hakariDouble = style == "hakari"
        and character:GetAttribute("HakariM2DoubleWindow") == true

    local delays
    if CombatConfig and type(CombatConfig.GetStyleM2MultiHitDelays) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM2MultiHitDelays, configKey)
        if not ok or type(result) ~= "table" then
            ok, result = pcall(CombatConfig.GetStyleM2MultiHitDelays, style)
        end
        if ok and type(result) == "table" and #result >= 2 then
            delays = result
        end
    end

    if not delays then
        local baseDelay = CombatConfig and CombatConfig.M2
            and CombatConfig.M2.DefaultHitboxDelay or 0.3

        if CombatConfig and type(CombatConfig.GetStyleM2HitboxDelay) == "function" then
            local ok, result = pcall(
                CombatConfig.GetStyleM2HitboxDelay,
                configKey,
                hakariDouble,
                variantId
            )
            if not ok or type(result) ~= "number" then
                ok, result = pcall(
                    CombatConfig.GetStyleM2HitboxDelay,
                    style,
                    hakariDouble,
                    variantId
                )
            end
            if ok and type(result) == "number" then
                baseDelay = result
            end
        else
            local styleConfig = getStyleConfig(configKey, style)
            if styleConfig and type(styleConfig.M2HitboxDelay) == "number" then
                baseDelay = styleConfig.M2HitboxDelay
            end
        end

        delays = { baseDelay }
    end

    local remaining = {}
    for index, hitDelay in ipairs(delays) do
        if type(hitDelay) == "number" and hitDelay >= 0 then
            local scaled = scaleM2HitboxDelay(hitDelay, speed)
            local left = scaled - elapsed
            if left >= -0.015 then
                table.insert(remaining, math.max(0, left))
            end
        end
    end

    return remaining
end

local function handleM1Track(character, track)
    if not Settings.Enabled or not track or SeenM1Tracks[track] then
        return
    end

    local comboStep = getM1Step(character, track)
    if not comboStep then
        return
    end

    SeenM1Tracks[track] = true
    local scheduledEnableToken = EnableToken

    local function tryStyleFallback(attempt)
        if not Settings.Enabled or scheduledEnableToken ~= EnableToken then
            return
        end

        local playing = false
        pcall(function()
            playing = track.IsPlaying
        end)
        if not playing then
            return
        end

        local lastPrimary = LastPrimarySignal[character] or -math.huge
        if os.clock() - lastPrimary < 0.24 then
            return
        end

        -- A track may begin just outside range/angle and turn into the player
        -- during its wind-up. Recheck briefly instead of permanently dropping it.
        if not isValidTarget(character) then
            if attempt < 5 then
                task.delay(0.04, function()
                    tryStyleFallback(attempt + 1)
                end)
            end
            return
        end

        local remaining = getM1RemainingDelay(character, track, comboStep)
        LastFallbackSignal[character] = os.clock()
        queueParryAfter(character, remaining, "M1 style timing fallback", false)
    end

    task.delay(0.10, function()
        tryStyleFallback(0)
    end)
end

local function handleM2Track(character, track)
    if not Settings.Enabled or not track or SeenTracks[track] then
        return
    end

    if not isM2Track(character, track) then
        return
    end

    SeenTracks[track] = true
    local scheduledEnableToken = EnableToken

    local function tryM2Timing(attempt)
        if not Settings.Enabled or scheduledEnableToken ~= EnableToken then
            return
        end

        local playing = false
        pcall(function()
            playing = track.IsPlaying
        end)
        if not playing then
            return
        end

        if not isValidTarget(character) then
            if attempt < 5 then
                task.delay(0.04, function()
                    tryM2Timing(attempt + 1)
                end)
            end
            return
        end

        local remainingDelays = getM2RemainingDelays(character, track)
        for index, remaining in ipairs(remainingDelays) do
            queueParryAfter(character, remaining, "M2 hit " .. tostring(index), index == 1)
        end
    end

    tryM2Timing(0)
end

-- Attribute changes are only a hint: inspect the active replicated tracks and
-- use each style's actual config timing instead of generic 0.3/0.4 second guesses.
local function scanActiveAttackTracks(character)
    if not Settings.Enabled or not isValidTarget(character) then
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
    if not animator then
        return
    end

    for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
        handleM1Track(character, track)
        handleM2Track(character, track)
    end
end

-- M1: server sends an authoritative hit timestamp generated using the latest
-- CombatConfig style/combo timing. This remains the preferred M1 signal.
local function connectM1Windup()
    local shared = ReplicatedStorage:WaitForChild("Shared", 15)
    local network = shared and shared:WaitForChild("Network", 15)
    local remote = network and network:WaitForChild("CombatBroadcastURE", 15)

    if not remote or not remote:IsA("UnreliableRemoteEvent") then
        warn("[ALEMANHA HUB] CombatBroadcastURE not found; M1 windup event unavailable.")
        return
    end

    keepConnection(remote.OnClientEvent:Connect(function(
        eventName,
        attacker,
        animationId,
        serverStartTime,
        serverHitTime,
        hitboxDelay,
        animationSpeed
    )
        if eventName ~= "M1Windup" or not Settings.Enabled then
            return
        end

        if typeof(attacker) ~= "Instance" or not attacker:IsA("Model") then
            return
        end

        if typeof(serverHitTime) ~= "number" or not isValidTarget(attacker) then
            return
        end

        local previousImpact = LastQueuedImpact[attacker]
        if type(previousImpact) == "number"
            and math.abs(previousImpact - serverHitTime) < 0.055 then
            return
        end

        LastQueuedImpact[attacker] = serverHitTime
        LastPrimarySignal[attacker] = os.clock()

        local secondsUntilImpact = serverHitTime - Workspace:GetServerTimeNow()
        queueParryAfter(attacker, secondsUntilImpact, "M1", false)
    end))

    log("M1Windup listener connected; CombatConfig-driven M1 timing is active.")
end

local function attachCharacter(player, character)
    if not character or AttachedCharacters[character] or player == LocalPlayer then
        return
    end

    AttachedCharacters[character] = true

    for _, attributeName in ipairs({ "M1", "M2", "CombatAttacking" }) do
        local wasActive = character:GetAttribute(attributeName) == true
        keepCharacterConnection(character, character:GetAttributeChangedSignal(attributeName):Connect(function()
            local isActive = character:GetAttribute(attributeName) == true
            if isActive and not wasActive then
                scanActiveAttackTracks(character)
            end
            wasActive = isActive
        end))

        if wasActive then
            scanActiveAttackTracks(character)
        end
    end

    task.spawn(function()
        local humanoid = character:FindFirstChildOfClass("Humanoid")
            or character:WaitForChild("Humanoid", 10)
        if not humanoid or not character.Parent or player.Character ~= character then
            return
        end

        local function connectAnimator(animator)
            if not animator or not animator:IsA("Animator") then
                return
            end

            keepCharacterConnection(character, animator.AnimationPlayed:Connect(function(track)
                handleM1Track(character, track)
                handleM2Track(character, track)
            end))

            -- Also inspect tracks already playing when the Animator listener attaches.
            for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                handleM1Track(character, track)
                handleM2Track(character, track)
            end
        end

        local animator = humanoid:FindFirstChildOfClass("Animator")
        if animator then
            connectAnimator(animator)
        else
            keepCharacterConnection(character, humanoid.ChildAdded:Connect(function(child)
                if child:IsA("Animator") then
                    connectAnimator(child)
                end
            end))
        end
    end)
end

local function attachPlayer(player)
    if player == LocalPlayer then
        return
    end

    if player.Character then
        attachCharacter(player, player.Character)
    end

    keepConnection(player.CharacterAdded:Connect(function(character)
        attachCharacter(player, character)
    end))
end

for _, player in ipairs(Players:GetPlayers()) do
    attachPlayer(player)
end

keepConnection(Players.PlayerAdded:Connect(attachPlayer))

keepConnection(Players.PlayerRemoving:Connect(function(player)
    if player.Character then
        local connections = CharacterConnections[player.Character]
        if connections then
            for _, connection in ipairs(connections) do
                safeDisconnect(connection)
            end
            CharacterConnections[player.Character] = nil
        end
    end
end))

connectM1Windup()

-- The game's own PerfectBlocked callbacks confirm that the parry actually landed.
-- Hooking these avoids countering on an attempted/failed block.
hookPerfectBlockModule(CombatM1Module, "M1")
hookPerfectBlockModule(CombatM2Module, "M2")

local styleCount = 0
if CombatConfig and type(CombatConfig.Styles) == "table" then
    for _ in pairs(CombatConfig.Styles) do
        styleCount = styleCount + 1
    end
end
log("Live CombatConfig loaded. Registered style configs:", styleCount)
log("M1: server M1Windup + style/combo-specific track fallback.")
log("M2: style/variant hitbox delays + multi-hit timings from CombatConfig.")

-- Compact ALEMANHA HUB interface: Auto Parry + Parry Rotation + Parry Distance.
local GUI_NAME = "ALEMANHA_HUB_GUI"
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = GUI_NAME
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 9999

local guiParent
if type(gethui) == "function" then
    local ok, hiddenGui = pcall(gethui)
    if ok and hiddenGui then
        guiParent = hiddenGui
    end
end

guiParent = guiParent or CoreGui
local parentOK = pcall(function()
    ScreenGui.Parent = guiParent
end)
if not parentOK then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(296, 184)
Main.Position = UDim2.new(0.5, -148, 0.5, -92)
Main.BackgroundColor3 = Color3.fromRGB(0, 0, 1)
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 8)
MainCorner.Parent = Main

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(58, 0, 0)
MainStroke.Thickness = 1.2
MainStroke.Transparency = 0.12
MainStroke.Parent = Main

local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Size = UDim2.new(1, -20, 0, 35)
Header.Position = UDim2.fromOffset(10, 8)
Header.BackgroundTransparency = 1
Header.Parent = Main

local Flag = Instance.new("Frame")
Flag.Name = "GermanFlag"
Flag.Size = UDim2.fromOffset(23, 15)
Flag.Position = UDim2.fromOffset(0, 9)
Flag.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Flag.BorderSizePixel = 0
Flag.Parent = Header

local FlagCorner = Instance.new("UICorner")
FlagCorner.CornerRadius = UDim.new(0, 2)
FlagCorner.Parent = Flag

local function addFlagStripe(name, color, y, parent)
    local stripe = Instance.new("Frame")
    stripe.Name = name
    stripe.Size = UDim2.new(1, 0, 1 / 3, 0)
    stripe.Position = UDim2.new(0, 0, y, 0)
    stripe.BackgroundColor3 = color
    stripe.BorderSizePixel = 0
    stripe.Parent = parent or Flag
end

addFlagStripe("Black", Color3.fromRGB(0, 0, 0), 0)
addFlagStripe("Red", Color3.fromRGB(190, 0, 0), 1 / 3)
addFlagStripe("Gold", Color3.fromRGB(255, 190, 0), 2 / 3)

local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, -62, 1, 0)
Title.Position = UDim2.fromOffset(32, 0)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.Text = "ALEMANHA HUB"
Title.TextColor3 = Color3.fromRGB(125, 12, 12)
Title.TextSize = 17
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

-- Minimize control: hides the panel and leaves a draggable German-flag button.
local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Name = "MinimizeButton"
MinimizeButton.Size = UDim2.fromOffset(25, 27)
MinimizeButton.Position = UDim2.new(1, -25, 0, 4)
MinimizeButton.BackgroundTransparency = 1
MinimizeButton.BorderSizePixel = 0
MinimizeButton.AutoButtonColor = true
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.Text = "—"
MinimizeButton.TextColor3 = Color3.fromRGB(235, 235, 235)
MinimizeButton.TextSize = 17
MinimizeButton.ZIndex = 5
MinimizeButton.Parent = Header

-- Floating icon shown while the main panel is minimized.
local MinimizedButton = Instance.new("TextButton")
MinimizedButton.Name = "ALEMANHA_HUB_RestoreButton"
MinimizedButton.Size = UDim2.fromOffset(46, 46)
MinimizedButton.Position = UDim2.new(0.5, -23, 0.5, -23)
MinimizedButton.BackgroundColor3 = Color3.fromRGB(5, 5, 6)
MinimizedButton.BorderSizePixel = 0
MinimizedButton.AutoButtonColor = false
MinimizedButton.Text = ""
MinimizedButton.Visible = false
MinimizedButton.ZIndex = 20
MinimizedButton.Parent = ScreenGui

local MinimizedCorner = Instance.new("UICorner")
MinimizedCorner.CornerRadius = UDim.new(0, 9)
MinimizedCorner.Parent = MinimizedButton

local MinimizedStroke = Instance.new("UIStroke")
MinimizedStroke.Color = Color3.fromRGB(95, 12, 12)
MinimizedStroke.Thickness = 1.4
MinimizedStroke.Transparency = 0.05
MinimizedStroke.Parent = MinimizedButton

local MinimizedFlag = Instance.new("Frame")
MinimizedFlag.Name = "GermanFlag"
MinimizedFlag.Size = UDim2.fromOffset(28, 20)
MinimizedFlag.Position = UDim2.new(0.5, -14, 0.5, -10)
MinimizedFlag.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
MinimizedFlag.BorderSizePixel = 0
MinimizedFlag.ZIndex = 21
MinimizedFlag.Parent = MinimizedButton

local MinimizedFlagCorner = Instance.new("UICorner")
MinimizedFlagCorner.CornerRadius = UDim.new(0, 2)
MinimizedFlagCorner.Parent = MinimizedFlag

addFlagStripe("Black", Color3.fromRGB(0, 0, 0), 0, MinimizedFlag)
addFlagStripe("Red", Color3.fromRGB(190, 0, 0), 1 / 3, MinimizedFlag)
addFlagStripe("Gold", Color3.fromRGB(255, 190, 0), 2 / 3, MinimizedFlag)

local Divider = Instance.new("Frame")
Divider.Name = "Divider"
Divider.Size = UDim2.new(1, -20, 0, 1)
Divider.Position = UDim2.fromOffset(10, 48)
Divider.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
Divider.BorderSizePixel = 0
Divider.Parent = Main

local Toggle = Instance.new("TextButton")
Toggle.Name = "AutoParryToggle"
Toggle.Size = UDim2.new(1, -20, 0, 36)
Toggle.Position = UDim2.fromOffset(10, 56)
Toggle.BackgroundColor3 = Color3.fromRGB(12, 12, 13)
Toggle.BorderSizePixel = 0
Toggle.AutoButtonColor = false
Toggle.Text = ""
Toggle.Parent = Main

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 6)
ToggleCorner.Parent = Toggle

local ToggleStroke = Instance.new("UIStroke")
ToggleStroke.Color = Color3.fromRGB(42, 42, 44)
ToggleStroke.Thickness = 1
ToggleStroke.Parent = Toggle

local FeatureName = Instance.new("TextLabel")
FeatureName.Name = "FeatureName"
FeatureName.Size = UDim2.new(1, -90, 1, 0)
FeatureName.Position = UDim2.fromOffset(12, 0)
FeatureName.BackgroundTransparency = 1
FeatureName.Font = Enum.Font.GothamMedium
FeatureName.Text = "Auto Parry"
FeatureName.TextColor3 = Color3.fromRGB(238, 238, 238)
FeatureName.TextSize = 14
FeatureName.TextXAlignment = Enum.TextXAlignment.Left
FeatureName.Parent = Toggle

local State = Instance.new("TextLabel")
State.Name = "State"
State.Size = UDim2.fromOffset(48, 25)
State.Position = UDim2.new(1, -60, 0.5, -12)
State.BackgroundColor3 = Color3.fromRGB(35, 35, 37)
State.BorderSizePixel = 0
State.Font = Enum.Font.GothamBold
State.Text = "OFF"
State.TextColor3 = Color3.fromRGB(180, 180, 180)
State.TextSize = 11
State.Parent = Toggle

local StateCorner = Instance.new("UICorner")
StateCorner.CornerRadius = UDim.new(0, 5)
StateCorner.Parent = State

local function updateToggle()
    if Settings.Enabled then
        State.Text = "ON"
        State.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
        State.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleStroke.Color = Color3.fromRGB(95, 12, 12)
    else
        State.Text = "OFF"
        State.BackgroundColor3 = Color3.fromRGB(35, 35, 37)
        State.TextColor3 = Color3.fromRGB(180, 180, 180)
        ToggleStroke.Color = Color3.fromRGB(42, 42, 44)
    end
end

local function setEnabled(enabled)
    local nextEnabled = enabled == true
    if Settings.Enabled and not nextEnabled then
        EnableToken = EnableToken + 1 -- Cancel queued parries when switched OFF.
        CounterToken = CounterToken + 1 -- Cancel a pending Auto Counter retry window.
    end
    Settings.Enabled = nextEnabled
    updateToggle()

    if not Settings.Enabled and AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
        pcall(Block.Unblock)
    end

    log("Auto Parry:", Settings.Enabled and "ON" or "OFF")
end

keepConnection(Toggle.Activated:Connect(function()
    setEnabled(not Settings.Enabled)
end))
updateToggle()

-- Small settings rows matching the supplied reference images.
local function createSelectorRow(rowName, labelText, y, initialValue)
    local row = Instance.new("Frame")
    row.Name = rowName
    row.Size = UDim2.new(1, -20, 0, 32)
    row.Position = UDim2.fromOffset(10, y)
    row.BackgroundColor3 = Color3.fromRGB(12, 12, 13)
    row.BorderSizePixel = 0
    row.Parent = Main

    local rowCorner = Instance.new("UICorner")
    rowCorner.CornerRadius = UDim.new(0, 5)
    rowCorner.Parent = row

    local rowStroke = Instance.new("UIStroke")
    rowStroke.Color = Color3.fromRGB(35, 35, 37)
    rowStroke.Thickness = 1
    rowStroke.Parent = row

    local marker = Instance.new("Frame")
    marker.Name = "Marker"
    marker.Size = UDim2.fromOffset(8, 8)
    marker.Position = UDim2.fromOffset(10, 12)
    marker.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
    marker.BorderSizePixel = 0
    marker.Parent = row

    local markerCorner = Instance.new("UICorner")
    markerCorner.CornerRadius = UDim.new(0, 1)
    markerCorner.Parent = marker

    local label = Instance.new("TextLabel")
    label.Name = "Label"
    label.Size = UDim2.new(1, -160, 1, 0)
    label.Position = UDim2.fromOffset(26, 0)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.Gotham
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = row

    local function makeStepButton(buttonName, buttonText, x)
        local button = Instance.new("TextButton")
        button.Name = buttonName
        button.Size = UDim2.fromOffset(18, 22)
        button.Position = UDim2.new(0, x, 0.5, -11)
        button.BackgroundColor3 = Color3.fromRGB(25, 25, 27)
        button.BorderSizePixel = 0
        button.AutoButtonColor = true
        button.Font = Enum.Font.GothamBold
        button.Text = buttonText
        button.TextColor3 = Color3.fromRGB(225, 225, 225)
        button.TextSize = 13
        button.Parent = row

        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 4)
        corner.Parent = button
        return button
    end

    local minus = makeStepButton("Decrease", "-", 158)

    local value = Instance.new("TextLabel")
    value.Name = "Value"
    value.Size = UDim2.fromOffset(64, 22)
    value.Position = UDim2.new(0, 180, 0.5, -11)
    value.BackgroundColor3 = Color3.fromRGB(20, 20, 22)
    value.BorderSizePixel = 0
    value.Font = Enum.Font.GothamMedium
    value.Text = initialValue
    value.TextColor3 = Color3.fromRGB(190, 190, 190)
    value.TextSize = 11
    value.TextXAlignment = Enum.TextXAlignment.Center
    value.Parent = row

    local valueCorner = Instance.new("UICorner")
    valueCorner.CornerRadius = UDim.new(0, 4)
    valueCorner.Parent = value

    local plus = makeStepButton("Increase", "+", 254)
    return row, minus, plus, value
end

local rotationRow, rotationMinus, rotationPlus, rotationValue = createSelectorRow(
    "ParryRotationRow", "Parry Rotation", 100, tostring(Settings.ParryRotation) .. "°"
)

local distanceRow, distanceMinus, distancePlus, distanceValue = createSelectorRow(
    "ParryDistanceRow", "Parry Distance", 139, tostring(Settings.ParryDistance) .. " studs"
)

local rotationOptions = { 90, 180, 360 }
local function changeRotation(step)
    local currentIndex = 1
    for index, option in ipairs(rotationOptions) do
        if option == Settings.ParryRotation then
            currentIndex = index
            break
        end
    end

    local nextIndex = ((currentIndex - 1 + step) % #rotationOptions) + 1
    Settings.ParryRotation = rotationOptions[nextIndex]
    rotationValue.Text = tostring(Settings.ParryRotation) .. "°"
    log("Parry Rotation:", Settings.ParryRotation)
end

local function changeDistance(step)
    Settings.ParryDistance = math.clamp(Settings.ParryDistance + step, 1, 15)
    distanceValue.Text = tostring(Settings.ParryDistance) .. " studs"
    log("Parry Distance:", Settings.ParryDistance)
end

keepConnection(rotationMinus.Activated:Connect(function() changeRotation(-1) end))
keepConnection(rotationPlus.Activated:Connect(function() changeRotation(1) end))
keepConnection(distanceMinus.Activated:Connect(function() changeDistance(-1) end))
keepConnection(distancePlus.Activated:Connect(function() changeDistance(1) end))

local function setMinimized(minimized)
    if minimized then
        local panelPosition = Main.AbsolutePosition
        local panelSize = Main.AbsoluteSize
        local iconSize = MinimizedButton.AbsoluteSize

        MinimizedButton.Position = UDim2.fromOffset(
            panelPosition.X + (panelSize.X - iconSize.X) * 0.5,
            panelPosition.Y + (panelSize.Y - iconSize.Y) * 0.5
        )
        Main.Visible = false
        MinimizedButton.Visible = true
        log("Panel minimized.")
    else
        local camera = Workspace.CurrentCamera
        local viewport = camera and camera.ViewportSize or Vector2.new(1920, 1080)
        local iconPosition = MinimizedButton.AbsolutePosition
        local panelSize = Main.AbsoluteSize

        -- Reopen around the floating icon and keep the full panel on-screen.
        local x = iconPosition.X + MinimizedButton.AbsoluteSize.X * 0.5 - panelSize.X * 0.5
        local y = iconPosition.Y + MinimizedButton.AbsoluteSize.Y * 0.5 - panelSize.Y * 0.5
        x = math.clamp(x, 0, math.max(0, viewport.X - panelSize.X))
        y = math.clamp(y, 0, math.max(0, viewport.Y - panelSize.Y))

        Main.Position = UDim2.fromOffset(x, y)
        MinimizedButton.Visible = false
        Main.Visible = true
        log("Panel restored.")
    end
end

keepConnection(MinimizeButton.Activated:Connect(function()
    setMinimized(true)
end))

-- The minimized flag can be dragged with mouse or touch. A drag does not trigger restore.
do
    local draggingIcon = false
    local dragInput = nil
    local dragStart = nil
    local startPosition = nil
    local movedIcon = false

    keepConnection(MinimizedButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            draggingIcon = true
            movedIcon = false
            dragStart = input.Position
            startPosition = MinimizedButton.Position
            dragInput = input.UserInputType == Enum.UserInputType.Touch and input or nil
        end
    end))

    keepConnection(MinimizedButton.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        local isMouseMove = input.UserInputType == Enum.UserInputType.MouseMovement and dragInput == nil
        local isTouchMove = dragInput ~= nil and input == dragInput

        if draggingIcon and (isMouseMove or isTouchMove) then
            local delta = input.Position - dragStart
            if delta.Magnitude > 4 then
                movedIcon = true
            end

            if movedIcon then
                local camera = Workspace.CurrentCamera
                local viewport = camera and camera.ViewportSize or Vector2.new(1920, 1080)
                local iconSize = MinimizedButton.AbsoluteSize
                local x = startPosition.X.Offset + delta.X
                local y = startPosition.Y.Offset + delta.Y
                x = math.clamp(x, 0, math.max(0, viewport.X - iconSize.X))
                y = math.clamp(y, 0, math.max(0, viewport.Y - iconSize.Y))
                MinimizedButton.Position = UDim2.fromOffset(x, y)
            end
        end
    end))

    keepConnection(UserInputService.InputEnded:Connect(function(input)
        if draggingIcon and (
            input.UserInputType == Enum.UserInputType.MouseButton1
            or (dragInput ~= nil and input == dragInput)
        ) then
            draggingIcon = false
            if movedIcon then
                task.delay(0.15, function()
                    movedIcon = false
                end)
            end
            dragInput = nil
        end
    end))

    keepConnection(MinimizedButton.Activated:Connect(function()
        if movedIcon then
            movedIcon = false
            return
        end
        setMinimized(false)
    end))
end

-- Drag the compact panel by its header (mouse and touch).
do
    local dragging = false
    local dragInput
    local dragStart
    local startPosition

    keepConnection(Header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = Main.Position

            local endedConnection
            endedConnection = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    if endedConnection then
                        endedConnection:Disconnect()
                    end
                end
            end)
        end
    end))

    keepConnection(Header.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        if dragging and dragInput and input == dragInput then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end))
end

-- Global cleanup used when the script is executed again.
ENV.ALEMANHA_HUB_CLEANUP = function()
    Settings.Enabled = false
    EnableToken = EnableToken + 1
    CounterToken = CounterToken + 1

    for _, hook in ipairs(HookedMethods) do
        if hook.module[hook.key] == hook.wrapper then
            hook.module[hook.key] = hook.original
        end
    end
    table.clear(HookedMethods)

    if AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        pcall(Block.Unblock)
    end

    for _, connection in ipairs(Connections) do
        safeDisconnect(connection)
    end

    for _, connections in pairs(CharacterConnections) do
        for _, connection in ipairs(connections) do
            safeDisconnect(connection)
        end
    end

    pcall(function()
        ScreenGui:Destroy()
    end)
end

log("Loaded. Auto Parry starts OFF. Incoming direction filter, server-timed M1/M2 parry, and confirmed-hit Auto Counter (+1s retry window) are ready.")
