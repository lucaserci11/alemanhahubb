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
    ParryDistance = 18, -- Increased detection reach; adjustable up to 20 studs in the UI.
    ParryRotation = 180,
    CounterEnabled = false,
    CounterTrigger = "M1", -- Opponent attack that triggers our M2.
    CounterDelay = 2.0, -- Allow the incoming parry to resolve before requesting our M2.
    CounterAttemptGap = 0.40,
    Cooldown = 0.10, -- Short local guard; the game's BlockCooldown remains authoritative.
    PerfectBlockWindow = 0.125,
    ParryLead = 0.0625, -- Start the block near the center of the 125 ms perfect-block window.
    BlockHold = 0.13,
    Debug = true,
}

local Connections = {}
local CharacterConnections = {}
local LastParry = 0
local LastCounterAttempt = 0
local CounterQueueSerial = 0
local CounterSessionToken = 0
local CounterFacingToken = 0
local ParryConfirmToken = 0
local ParryConfirmConnection = nil
local PendingCounterByAttacker = setmetatable({}, { __mode = "k" })
local WatchingM1Tracks = setmetatable({}, { __mode = "k" })
local WatchingM2Tracks = setmetatable({}, { __mode = "k" })
local isAttackThreatening
local getLocalM2FacingHold
local CachedM2Controller = nil
local CachedM2CombatType = nil
local CounterControllerWarned = false
local AutoBlockOwned = false
local BlockToken = 0
local EnableToken = 0

local LastPrimarySignal = setmetatable({}, { __mode = "k" })
local LastFallbackSignal = setmetatable({}, { __mode = "k" })
local LastQueuedImpact = setmetatable({}, { __mode = "k" })
local SeenTracks = setmetatable({}, { __mode = "k" })
local SeenM1Tracks = setmetatable({}, { __mode = "k" })
local AttachedCharacters = setmetatable({}, { __mode = "k" })
local SeenReplicatedHitboxSwings = {}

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
local Balance1219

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
    Balance1219 = safeRequire(configFolder and configFolder:FindFirstChild("Balance1219"))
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
-- 90 = front cone, 180 = front half, 360 = all directions.
local function isInsideParryRotation(attacker)
    local rotation = Settings.ParryRotation
    if rotation >= 360 then
        return true
    end

    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    local offset = attackerRoot.Position - localRoot.Position
    local horizontalOffset = Vector3.new(offset.X, 0, offset.Z)
    if horizontalOffset.Magnitude < 0.001 then
        return true
    end

    local look = localRoot.CFrame.LookVector
    local horizontalLook = Vector3.new(look.X, 0, look.Z)
    if horizontalLook.Magnitude < 0.001 then
        return true
    end

    local dot = math.clamp(horizontalLook.Unit:Dot(horizontalOffset.Unit), -1, 1)
    local angle = math.deg(math.acos(dot))
    return angle <= (rotation * 0.5)
end

local function isValidCombatant(attacker, maxDistance)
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

    return getDistance(attacker) <= (maxDistance or Settings.ParryDistance)
end

local function isValidTarget(attacker)
    return isValidCombatant(attacker, Settings.ParryDistance)
        and isInsideParryRotation(attacker)
end

-- A counter can still be aimed at the same opponent after they move slightly
-- during the two-second counter delay. It does not reuse the parry cone.
local function isValidCounterTarget(attacker)
    return isValidCombatant(attacker, math.max(Settings.ParryDistance + 4, 18))
end

-- Resolve the same local M2 controller used by Gakuran's native input handler:
-- CombatSystemClient.Combat[PlayerData.CombatType].M2.OnM2Activated().
-- The game module performs its own cooldown, stun, equip and combat-state checks.
local function canRequestNativeM2(character)
    if not character or not character.Parent then
        return false
    end

    if character:GetAttribute("SpecTimeSlowed") == true
        or character:GetAttribute("M2Cooldown") == true
        or character:GetAttribute("CombatAttacking") == true
        or character:GetAttribute("GuardBroken") == true
        or character:GetAttribute("Stunned") == true
        or character:GetAttribute("Ragdoll") == true
        or character:GetAttribute("Blocking") == true
        or character:GetAttribute("ParryAttackLockout") == true
        or character:GetAttribute("BlockAttackLockout") == true
        or character:GetAttribute("GrappleWinnerStun") == true
        or character:GetAttribute("Grappling") == true
        or character:GetAttribute("Equip") == false then
        return false
    end

    if character:GetAttribute("CantAnything") == true
        and character:GetAttribute("CombatRecovery") ~= true then
        return false
    end

    if character:GetAttribute("Greenzone") == true
        or character:GetAttribute("RpCombatLocked") == true then
        return false
    end

    return true
end

local function getLocalM2Controller()
    local character = getCharacter()
    if not character then
        return nil
    end

    local playerData = character:FindFirstChild("PlayerData")
    local combatType = playerData and playerData:GetAttribute("CombatType")
    if type(combatType) ~= "string" or combatType == "" then
        combatType = "Base"
    end

    if CachedM2Controller and CachedM2CombatType == combatType then
        return CachedM2Controller
    end

    local combatClient = ReplicatedStorage:FindFirstChild("CombatSystemClient")
    local combatFolder = combatClient and combatClient:FindFirstChild("Combat")
    local styleFolder = combatFolder and combatFolder:FindFirstChild(combatType)

    -- The native client input router defaults to Base when no style folder exists.
    if not styleFolder then
        styleFolder = combatFolder and combatFolder:FindFirstChild("Base")
    end

    local m2Script = styleFolder and styleFolder:FindFirstChild("M2")
    if not m2Script or not m2Script:IsA("ModuleScript") then
        local baseFolder = combatFolder and combatFolder:FindFirstChild("Base")
        m2Script = baseFolder and baseFolder:FindFirstChild("M2")
    end

    local controller = safeRequire(m2Script)
    if type(controller) == "table" and type(controller.OnM2Activated) == "function" then
        CachedM2Controller = controller
        CachedM2CombatType = combatType
        CounterControllerWarned = false
        return controller
    end

    return nil
end

local function performAutoCounter(attacker, incomingType, pendingCounter)
    if not Settings.CounterEnabled
        or Settings.CounterTrigger ~= incomingType
        or not pendingCounter
        or pendingCounter.parried ~= true
        or not isValidCounterTarget(attacker) then
        return
    end

    local now = os.clock()
    if now - LastCounterAttempt < Settings.CounterAttemptGap then
        return
    end

    local character = getCharacter()
    local root = getRoot(character)
    local targetRoot = getRoot(attacker)
    if not character or not character.Parent or not root or not targetRoot
        or not canRequestNativeM2(character) then
        return
    end

    local controller = getLocalM2Controller()
    if not controller then
        if not CounterControllerWarned then
            CounterControllerWarned = true
            warn("[ALEMANHA HUB] Native M2 controller was not found for the current CombatType.")
        end
        return
    end

    -- The game's native M2 uses the character's current facing when its server
    -- check is sent. Turn toward the attacker briefly, then restore AutoRotate.
    local offset = targetRoot.Position - root.Position
    local flatOffset = Vector3.new(offset.X, 0, offset.Z)
    if flatOffset.Magnitude < 0.001 then
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local previousAutoRotate = humanoid and humanoid.AutoRotate
    if humanoid then
        humanoid.AutoRotate = false
    end

    root.CFrame = CFrame.lookAt(root.Position, root.Position + flatOffset.Unit)
    CounterFacingToken = CounterFacingToken + 1
    local facingToken = CounterFacingToken

    local holdFor = 0.65
    if type(getLocalM2FacingHold) == "function" then
        local ok, result = pcall(getLocalM2FacingHold, character)
        if ok and type(result) == "number" then
            holdFor = math.clamp(result, 0.25, 1.25)
        end
    end

    local ok, err = pcall(function()
        controller.OnM2Activated()
    end)

    if ok then
        LastCounterAttempt = now
        log("Auto Counter requested native M2 toward", attacker.Name, "after a confirmed local parry.")
    else
        warn("[ALEMANHA HUB] Native M2 counter call failed: " .. tostring(err))
    end

    task.delay(holdFor, function()
        if facingToken == CounterFacingToken and humanoid and humanoid.Parent then
            pcall(function()
                humanoid.AutoRotate = previousAutoRotate
            end)
        end
    end)
end

-- Queue only one counter per attacker. The request is discarded unless this
-- incoming attack actually produced a local block/parry before the timer expires.
local function queueAutoCounter(attacker, incomingType, remainingSeconds, comboStep, replicatedHitbox)
    if not Settings.CounterEnabled
        or Settings.CounterTrigger ~= incomingType
        or type(isAttackThreatening) ~= "function"
        or not isAttackThreatening(attacker, incomingType, remainingSeconds, comboStep, replicatedHitbox) then
        return
    end

    if PendingCounterByAttacker[attacker] ~= nil then
        return
    end

    CounterQueueSerial = CounterQueueSerial + 1
    local pending = {
        id = CounterQueueSerial,
        incomingType = incomingType,
        queuedAt = os.clock(),
        parried = false,
        parryAttempted = false,
        parryAt = nil,
        comboStep = comboStep,
    }
    local sessionToken = CounterSessionToken
    PendingCounterByAttacker[attacker] = pending

    log("Auto Counter queued:", incomingType, "from", attacker.Name,
        "| delay:", Settings.CounterDelay, "s | waiting for confirmed parry")

    task.delay(Settings.CounterDelay, function()
        if PendingCounterByAttacker[attacker] ~= pending then
            return
        end
        PendingCounterByAttacker[attacker] = nil

        if CounterSessionToken ~= sessionToken
            or not Settings.CounterEnabled
            or Settings.CounterTrigger ~= incomingType then
            return
        end

        if pending.parried ~= true then
            log("Auto Counter cancelled: no confirmed parry for", attacker.Name)
            return
        end

        if not isValidCounterTarget(attacker) then
            log("Auto Counter cancelled: attacker left counter range", attacker.Name)
            return
        end

        performAutoCounter(attacker, incomingType, pending)
    end)
end

local function canStartParry()
    if not (Settings.Enabled or Settings.CounterEnabled) or type(Block) ~= "table" then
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
        or character:GetAttribute("Stunned") == true
        or character:GetAttribute("ParryWindowDisabled") == true
        or character:GetAttribute("SpecTimeSlowed") == true
        or character:GetAttribute("Grappling") == true
        or character:GetAttribute("M1") == true
        or character:GetAttribute("Greenzone") == true
        or character:GetAttribute("RpCombatLocked") == true
        or character:GetAttribute("StaffModPeaceMode") == true
        or character:GetAttribute("CantAnything") == true then
        return false
    end

    local states = character:FindFirstChild("States")
    if character:GetAttribute("Downed") == true then
        return false
    end
    if states then
        local carried = states:FindFirstChild("BeingCarried")
        local gripped = states:FindFirstChild("BeingGripped")
        if (carried and carried:IsA("ObjectValue") and carried.Value ~= nil)
            or (gripped and gripped:IsA("ObjectValue") and gripped.Value ~= nil) then
            return false
        end
    end

    -- Never cancel a block being held manually by the player.
    if character:GetAttribute("Blocking") == true and not AutoBlockOwned then
        return false
    end

    return true
end

local function performParry(attacker, attackType, comboStep, replicatedHitbox, remainingSeconds)
    local incomingType = string.find(tostring(attackType), "M2", 1, true) and "M2" or "M1"
    -- Re-check at the predicted impact time, not at time zero. Scheduled parries
    -- are deliberately sent slightly before impact, so a zero-time overlap test
    -- can incorrectly discard a hitbox that is still approaching the character.
    local forecast = math.clamp(type(remainingSeconds) == "number" and remainingSeconds or 0, 0, 0.5)
    if not canStartParry()
        or type(isAttackThreatening) ~= "function"
        or not isAttackThreatening(attacker, incomingType, forecast, comboStep, replicatedHitbox) then
        return false
    end

    local now = os.clock()
    if now - LastParry < Settings.Cooldown then
        return false
    end

    local character = getCharacter()
    if not character then
        return false
    end

    if AutoBlockOwned then
        pcall(Block.Unblock)
        AutoBlockOwned = false
    end

    local wasPerfectBlocking = character:GetAttribute("PerfectBlocking") == true
    local ok, err = pcall(function()
        Block.Block()
    end)

    if not ok then
        warn("[ALEMANHA HUB] Block.Block failed: " .. tostring(err))
        return false
    end

    if character:GetAttribute("Blocking") ~= true then
        log("Parry request rejected by the native Block controller:", attackType)
        return false
    end

    LastParry = now
    log("Parry input accepted by native Block controller:", attackType, "from", attacker.Name)

    AutoBlockOwned = true
    BlockToken = BlockToken + 1
    local thisToken = BlockToken

    local pendingCounter = PendingCounterByAttacker[attacker]
    if pendingCounter and pendingCounter.incomingType == incomingType then
        pendingCounter.parryAttempted = true
        ParryConfirmToken = ParryConfirmToken + 1
        local thisConfirmToken = ParryConfirmToken

        if ParryConfirmConnection then
            safeDisconnect(ParryConfirmConnection)
            ParryConfirmConnection = nil
        end

        local function confirmPerfectBlock()
            if thisConfirmToken ~= ParryConfirmToken
                or PendingCounterByAttacker[attacker] ~= pendingCounter then
                return
            end
            pendingCounter.parried = true
            pendingCounter.parryAt = os.clock()
            log("Auto Counter confirmed by PerfectBlocking from", attacker.Name)
            if ParryConfirmConnection then
                safeDisconnect(ParryConfirmConnection)
                ParryConfirmConnection = nil
            end
        end

        if not wasPerfectBlocking and character:GetAttribute("PerfectBlocking") == true then
            confirmPerfectBlock()
        else
            ParryConfirmConnection = character:GetAttributeChangedSignal("PerfectBlocking"):Connect(function()
                if character:GetAttribute("PerfectBlocking") == true then
                    confirmPerfectBlock()
                end
            end)
            task.delay(0.60, function()
                if thisConfirmToken == ParryConfirmToken and ParryConfirmConnection then
                    safeDisconnect(ParryConfirmConnection)
                    ParryConfirmConnection = nil
                end
            end)
        end
    end

    task.delay(Settings.BlockHold, function()
        if thisToken ~= BlockToken or not AutoBlockOwned then
            return
        end

        AutoBlockOwned = false
        if getCharacter() == character then
            pcall(Block.Unblock)
        end
    end)

    return true
end

local function queueParryAfter(attacker, remainingSeconds, attackType, primary, comboStep)
    if not (Settings.Enabled or Settings.CounterEnabled) or type(remainingSeconds) ~= "number" then
        return
    end

    local incomingType = string.find(tostring(attackType), "M2", 1, true) and "M2" or "M1"
    if type(isAttackThreatening) ~= "function"
        or not isAttackThreatening(attacker, incomingType, remainingSeconds, comboStep) then
        return
    end

    if primary then
        LastPrimarySignal[attacker] = os.clock()
    end

    -- remainingSeconds is already measured against the synchronized server clock
    -- (M1Windup) or the live animation clock (track fallback). Subtracting
    -- GetNetworkPing here double-compensates network travel and makes the parry early.
    local delay = math.clamp(remainingSeconds - Settings.ParryLead, 0, 1.25)
    local queuedAt = os.clock()
    local scheduledEnableToken = EnableToken
    local retryUntil = queuedAt + math.min(math.max(delay, remainingSeconds), 1.35)
        + Settings.PerfectBlockWindow

    local function attemptParry()
        if not (Settings.Enabled or Settings.CounterEnabled) or scheduledEnableToken ~= EnableToken then
            return
        end

        local elapsed = os.clock() - queuedAt
        local remainingAtAttempt = math.max(0, remainingSeconds - elapsed)
        if performParry(attacker, attackType, comboStep, nil, remainingAtAttempt) then
            return
        end

        -- A short retry window covers frame jitter and a just-expired local guard
        -- cooldown. Native game state (BlockCooldown/stun/etc.) is still respected.
        if os.clock() < retryUntil then
            task.delay(0.02, attemptParry)
        end
    end

    task.delay(delay, attemptParry)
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
        local ok, variants = pcall(CombatConfig.GetStyleM2Variants, style)
        if not ok or type(variants) ~= "table" then
            ok, variants = pcall(CombatConfig.GetStyleM2Variants, configKey)
        end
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
        local ok, result = pcall(CombatStepUtils.ResolveM2VariantId, style, character)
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
            if left >= -0.06 then
                table.insert(remaining, math.max(0, left))
            end
        end
    end

    return remaining
end

local function horizontalVector(vector)
    return Vector3.new(vector.X, 0, vector.Z)
end

local function getAttackHitbox(character, attackKind, comboStep)
    local style, configKey = getStyleInfo(character)
    local styleConfig = getStyleConfig(configKey, style) or {}
    local height
    if CombatUtils and type(CombatUtils.GetCharacterHeight) == "function" then
        local ok, result = pcall(CombatUtils.GetCharacterHeight, character)
        if ok then
            height = result
        end
    end

    local sizeMultiplier = 1
    local offsetMultiplier = 1
    if CombatUtils and height ~= nil then
        if type(CombatUtils.GetHitboxSizeMultiplier) == "function" then
            local ok, result = pcall(CombatUtils.GetHitboxSizeMultiplier, height)
            if ok and type(result) == "number" and result > 0 then
                sizeMultiplier = result
            end
        end
        if type(CombatUtils.GetHitboxOffsetMultiplier) == "function" then
            local ok, result = pcall(CombatUtils.GetHitboxOffsetMultiplier, height)
            if ok and type(result) == "number" and result > 0 then
                offsetMultiplier = result
            end
        end
    end

    local defaultSize = Vector3.new(4, 4, 4)
    local hitboxSize = defaultSize * sizeMultiplier
    local forwardOffset = 0
    local stepVelocityLead = 0

    if attackKind == "M1" then
        local reachMultiplier = 1
        if Balance1219 and type(Balance1219.M1Reach) == "function" then
            local ok, result = pcall(Balance1219.M1Reach, style, comboStep or 1)
            if ok and type(result) == "number" and result > 0 then
                reachMultiplier = result
            end
        end
        hitboxSize = Vector3.new(4, 4, 4) * sizeMultiplier
        hitboxSize = hitboxSize * Vector3.new(1, 1, reachMultiplier)

        if CombatConfig and type(CombatConfig.GetStyleHitboxForwardOffset) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, style, "M1")
            if (not ok or type(result) ~= "number") then
                ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, configKey, "M1")
            end
            if ok and type(result) == "number" then
                forwardOffset = result * offsetMultiplier * reachMultiplier
            end
        else
            forwardOffset = 4 * offsetMultiplier * reachMultiplier
        end

        -- Mirror the game's exact helper: it extends both depth and forward offset
        -- using SpecMeleeReachMultiplier, after the per-combo M1 reach is applied.
        if CombatUtils and type(CombatUtils.ExtendMeleeHitbox) == "function" then
            local ok, extendedSize, extendedOffset = pcall(
                CombatUtils.ExtendMeleeHitbox,
                character,
                hitboxSize,
                forwardOffset
            )
            if ok and typeof(extendedSize) == "Vector3" and type(extendedOffset) == "number" then
                hitboxSize = extendedSize
                forwardOffset = extendedOffset
            end
        else
            local specReach = character:GetAttribute("SpecMeleeReachMultiplier")
            if type(specReach) == "number" and specReach > 1 and specReach <= 3 then
                local extraLength = math.max(0, forwardOffset + hitboxSize.Z * 0.5) * (specReach - 1)
                hitboxSize = hitboxSize + Vector3.new(0, 0, extraLength)
                forwardOffset = forwardOffset + extraLength * 0.5
            end
        end

        -- The current M1 sweep recenters long forward-offset hitboxes this way.
        local forwardAdjustment = forwardOffset - hitboxSize.Z * 0.5 - 1
        if forwardAdjustment > 0 then
            hitboxSize = hitboxSize + Vector3.new(0, 0, forwardAdjustment)
            forwardOffset = forwardOffset - forwardAdjustment * 0.5
        end

        local stepStuds = 0
        if CombatConfig and type(CombatConfig.GetStyleM1StepForwardStuds) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleM1StepForwardStuds, style, comboStep or 1)
            if ok and type(result) == "number" then
                stepStuds = result
            end
        end
        -- M1 sweep samples root velocity for 0.1s only when no dedicated step is configured.
        if stepStuds <= 0 then
            stepVelocityLead = 0.1
        end
    else
        if styleConfig.M2NoHitbox == true then
            return nil
        end

        if typeof(styleConfig.M2HitboxSize) == "Vector3" then
            hitboxSize = styleConfig.M2HitboxSize * sizeMultiplier
        end

        if CombatConfig and type(CombatConfig.GetStyleHitboxForwardOffset) == "function" then
            local ok, result = pcall(CombatConfig.GetStyleHitboxForwardOffset, configKey, "M2")
            if ok and type(result) == "number" then
                forwardOffset = result * offsetMultiplier
            else
                forwardOffset = 3 * offsetMultiplier
            end
        else
            forwardOffset = 3 * offsetMultiplier
        end

        -- Some current styles replace the normal M2 box while sprinting.
        if character:GetAttribute("Sprinting") == true
            and typeof(styleConfig.M2SprintHitboxSize) == "Vector3" then
            hitboxSize = styleConfig.M2SprintHitboxSize * sizeMultiplier
            if type(styleConfig.M2SprintHitboxForwardOffset) == "number" then
                forwardOffset = styleConfig.M2SprintHitboxForwardOffset * offsetMultiplier
            end
        else
            -- Directional M2 variants can override hitbox geometry in newer style configs.
            if CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function"
                and CombatConfig and type(CombatConfig.GetStyleM2Variant) == "function" then
                local okVariant, variantId = pcall(CombatStepUtils.ResolveM2VariantId, style, character)
                if okVariant and variantId then
                    local okConfig, variantConfig = pcall(CombatConfig.GetStyleM2Variant, style, variantId)
                    if not okConfig or type(variantConfig) ~= "table" then
                        okConfig, variantConfig = pcall(CombatConfig.GetStyleM2Variant, configKey, variantId)
                    end
                    if okConfig and type(variantConfig) == "table" then
                        if typeof(variantConfig.HitboxSize) == "Vector3" then
                            hitboxSize = variantConfig.HitboxSize * sizeMultiplier
                        end
                        if type(variantConfig.HitboxForwardOffset) == "number" then
                            forwardOffset = variantConfig.HitboxForwardOffset * offsetMultiplier
                        end
                    end
                end
            end
        end
    end

    return hitboxSize, forwardOffset, stepVelocityLead
end

-- The 23-Dec build also replicates the server's live melee hitbox parts under
-- workspace.Hitboxes, tagged with Owner / AttackName / VictimSwingId. This exact
-- geometry is preferred when available; animation/config prediction remains fallback.
local function isReplicatedHitboxThreatening(attacker, hitboxPart)
    if not hitboxPart or not hitboxPart:IsA("BasePart")
        or not hitboxPart:IsDescendantOf(Workspace)
        or not isValidTarget(attacker) then
        return false
    end

    local localCharacter = getCharacter()
    local localRoot = getRoot(localCharacter)
    if not localCharacter or not localRoot then
        return false
    end

    local overlapOK, touchingParts = pcall(function()
        local overlap = OverlapParams.new()
        overlap.FilterType = Enum.RaycastFilterType.Include
        overlap.FilterDescendantsInstances = { localCharacter }
        overlap.MaxParts = 100

        -- Predict relative motion slightly ahead. This is a small lead, not an
        -- enlarged proximity radius, so swings passing beside the player stay ignored.
        local horizon = 0.06
        local hitboxVelocity = hitboxPart.AssemblyLinearVelocity
        local localVelocity = localRoot.AssemblyLinearVelocity
        local relativeVelocity = hitboxVelocity - localVelocity
        local projectedCFrame = hitboxPart.CFrame + relativeVelocity * horizon
        local projectedSize = hitboxPart.Size + Vector3.new(0.60, 0.60, 1.00)
        return Workspace:GetPartBoundsInBox(projectedCFrame, projectedSize, overlap)
    end)

    if overlapOK and type(touchingParts) == "table" then
        for _, part in ipairs(touchingParts) do
            if part:IsA("BasePart") and part:IsDescendantOf(localCharacter) then
                return true
            end
        end
        return false
    end

    -- Fallback to the local root when the executor does not expose query results.
    local relative = hitboxPart.CFrame:PointToObjectSpace(
        localRoot.Position + (localRoot.AssemblyLinearVelocity - hitboxPart.AssemblyLinearVelocity) * 0.06
    )
    local half = hitboxPart.Size * 0.5 + localRoot.Size * 0.5 + Vector3.new(0.60, 1.55, 0.60)
    return math.abs(relative.X) <= half.X
        and math.abs(relative.Y) <= half.Y
        and math.abs(relative.Z) <= half.Z
end

-- Test either the game's real replicated M1/M2 box or the style-configured
-- prediction. The rotation cone is applied in both paths before the hitbox test.
isAttackThreatening = function(attacker, attackKind, remainingSeconds, comboStep, replicatedHitbox)
    if not isValidTarget(attacker) then
        return false
    end

    if replicatedHitbox then
        local ownerName = replicatedHitbox:GetAttribute("Owner")
        local hitboxAttack = replicatedHitbox:GetAttribute("AttackName")
        if ownerName ~= attacker.Name or hitboxAttack ~= attackKind then
            return false
        end
        return isReplicatedHitboxThreatening(attacker, replicatedHitbox)
    end

    local localCharacter = getCharacter()
    local localRoot = getRoot(localCharacter)
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    local hitboxSize, forwardOffset, stepVelocityLead = getAttackHitbox(attacker, attackKind, comboStep)
    if not hitboxSize or typeof(hitboxSize) ~= "Vector3" then
        return false
    end

    local horizon = math.clamp(type(remainingSeconds) == "number" and remainingSeconds or 0.12, 0, 0.5)
    local attackerVelocity = horizontalVector(attackerRoot.AssemblyLinearVelocity)
    local localVelocity = horizontalVector(localRoot.AssemblyLinearVelocity)
    local attackerPosition = attackerRoot.Position
        + attackerVelocity * (horizon + stepVelocityLead)

    -- Shift the predicted attack box opposite the local character's movement so
    -- the overlap query tests where our body will be when the hitbox arrives.
    local boxCFrame = CFrame.new(attackerPosition - localVelocity * horizon)
        * attackerRoot.CFrame.Rotation
        * CFrame.new(0, 0, -(forwardOffset + 0.35))

    -- Use the same oriented-box query as Gakuran's M1 sweep rather than relying
    -- only on HumanoidRootPart distance. This catches body-part overlap correctly.
    local queryOK, touchingParts = pcall(function()
        local overlap = OverlapParams.new()
        overlap.FilterType = Enum.RaycastFilterType.Exclude
        overlap.FilterDescendantsInstances = { attacker }
        overlap.MaxParts = 100
        -- Small collision tolerance compensates for replication/physics sampling
        -- without turning the prediction into a proximity-only check.
        local querySize = hitboxSize + Vector3.new(0.60, 0.60, 1.00)
        return Workspace:GetPartBoundsInBox(boxCFrame, querySize, overlap)
    end)

    if queryOK and type(touchingParts) == "table" then
        for _, part in ipairs(touchingParts) do
            if part:IsA("BasePart") and part:IsDescendantOf(localCharacter) then
                return true
            end
        end
        return false
    end

    -- Fallback for executors that do not expose the overlap query correctly.
    local localPosition = localRoot.Position + localVelocity * horizon
    local localInBox = boxCFrame:PointToObjectSpace(localPosition)
    local bodyMargin = localRoot.Size * 0.5 + Vector3.new(0.60, 1.55, 0.60)
    local halfSize = hitboxSize * 0.5 + bodyMargin
    return math.abs(localInBox.X) <= halfSize.X
        and math.abs(localInBox.Y) <= halfSize.Y
        and math.abs(localInBox.Z) <= halfSize.Z
end

getLocalM2FacingHold = function(character)
    local style, configKey = getStyleInfo(character)
    local attackSpeed = 1
    if CombatUtils and type(CombatUtils.GetCharacterAttackSpeedMultiplier) == "function" then
        local ok, result = pcall(CombatUtils.GetCharacterAttackSpeedMultiplier, character)
        if ok and type(result) == "number" and result > 0 then
            attackSpeed = result
        end
    end

    if CombatConfig and type(CombatConfig.CapStyleM2HeightSpeed) == "function" then
        local ok, result = pcall(CombatConfig.CapStyleM2HeightSpeed, configKey, attackSpeed)
        if ok and type(result) == "number" and result > 0 then
            attackSpeed = result
        end
    end
    if CombatConfig and type(CombatConfig.GetStyleNumber) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleNumber, configKey, "M2SwingSpeed", 1)
        if ok and type(result) == "number" and result > 0 then
            attackSpeed = attackSpeed * result
        end
    end

    local variantId
    if CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function" then
        local ok, result = pcall(CombatStepUtils.ResolveM2VariantId, style, character)
        if ok then
            variantId = result
        end
    end

    local delay = 0.3
    local duration = 0.15
    if CombatConfig and type(CombatConfig.GetStyleM2HitboxDelay) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM2HitboxDelay, configKey, false, variantId)
        if ok and type(result) == "number" then
            delay = result
        end
    end
    if CombatConfig and type(CombatConfig.GetStyleM2HitboxDuration) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM2HitboxDuration, configKey)
        if ok and type(result) == "number" then
            duration = result
        end
    end

    local scaledDelay = delay / math.max(attackSpeed, 0.05)
    if CombatConfig and type(CombatConfig.GetScaledHitboxDelay) == "function" then
        local ok, result = pcall(CombatConfig.GetScaledHitboxDelay, delay, attackSpeed)
        if ok and type(result) == "number" then
            scaledDelay = result
        end
    end

    local multiDelays
    if CombatConfig and type(CombatConfig.GetStyleM2MultiHitDelays) == "function" then
        local ok, result = pcall(CombatConfig.GetStyleM2MultiHitDelays, configKey)
        if ok and type(result) == "table" and #result > 0 then
            multiDelays = result
        end
    end
    if multiDelays then
        local finalHit = multiDelays[#multiDelays]
        if type(finalHit) == "number" then
            local ok, result = pcall(function()
                return CombatConfig.GetScaledHitboxDelay(finalHit, attackSpeed)
            end)
            if ok and type(result) == "number" then
                scaledDelay = result
            end
        end
    end

    return scaledDelay + duration / math.max(attackSpeed, 0.05) + 0.12
end

local function retryTrackDetection(character, track, attackKind, watchingTable, handler, comboStep)
    if watchingTable[track] then
        return
    end
    watchingTable[track] = true

    task.spawn(function()
        -- Some styles use longer M1/M2 windups or delayed step-forwards. Keep
        -- observing the same live track instead of permanently discarding it.
        local deadline = os.clock() + 1.25
        while track and track.IsPlaying and os.clock() < deadline do
            local forecast = 0.2
            if attackKind == "M1" then
                forecast = getM1RemainingDelay(character, track, comboStep or 1)
            elseif attackKind == "M2" then
                local remaining = getM2RemainingDelays(character, track)
                forecast = remaining[1] or 0.2
            end

            if isAttackThreatening(character, attackKind, forecast, comboStep) then
                watchingTable[track] = nil
                if attackKind == "M1" then
                    SeenM1Tracks[track] = nil
                else
                    SeenTracks[track] = nil
                end
                handler(character, track)
                return
            end
            task.wait(0.025)
        end
        watchingTable[track] = nil
    end)
end

local function handleM1Track(character, track)
    if not (Settings.Enabled or Settings.CounterEnabled) or not track or SeenM1Tracks[track] then
        return
    end

    local comboStep = getM1Step(character, track)
    if not comboStep then
        return
    end

    local remaining = getM1RemainingDelay(character, track, comboStep)
    if not isAttackThreatening(character, "M1", remaining, comboStep) then
        retryTrackDetection(character, track, "M1", WatchingM1Tracks, handleM1Track, comboStep)
        return
    end

    SeenM1Tracks[track] = true
    -- Give the authoritative M1Windup broadcast time to arrive first.
    task.delay(0.075, function()
        if not (Settings.Enabled or Settings.CounterEnabled) or not track.IsPlaying then
            return
        end

        local lastPrimary = LastPrimarySignal[character] or -math.huge
        if os.clock() - lastPrimary < 0.24 then
            return
        end

        local remainingNow = getM1RemainingDelay(character, track, comboStep)
        if not isAttackThreatening(character, "M1", remainingNow, comboStep) then
            SeenM1Tracks[track] = nil
            retryTrackDetection(character, track, "M1", WatchingM1Tracks, handleM1Track, comboStep)
            return
        end

        if Settings.CounterEnabled then
            queueAutoCounter(character, "M1", remainingNow, comboStep)
        end

        if Settings.Enabled or Settings.CounterEnabled then
            LastFallbackSignal[character] = os.clock()
            queueParryAfter(character, remainingNow, "M1 style timing fallback", false, comboStep)
        end
    end)
end

local function handleM2Track(character, track)
    if not (Settings.Enabled or Settings.CounterEnabled) or not track or SeenTracks[track] then
        return
    end

    if not isM2Track(character, track) then
        return
    end

    local remainingDelays = getM2RemainingDelays(character, track)
    local firstRemaining = remainingDelays[1] or 0.2
    if not isAttackThreatening(character, "M2", firstRemaining) then
        retryTrackDetection(character, track, "M2", WatchingM2Tracks, handleM2Track)
        return
    end

    SeenTracks[track] = true

    if Settings.CounterEnabled then
        queueAutoCounter(character, "M2", firstRemaining)
    end

    if Settings.Enabled or Settings.CounterEnabled then
        for index, remaining in ipairs(remainingDelays) do
            queueParryAfter(character, remaining, "M2 hit " .. tostring(index), index == 1)
        end
    end
end

-- Attribute changes are only a hint: inspect the active replicated tracks and
-- use each style's actual config timing instead of generic 0.3/0.4 second guesses.
local function scanActiveAttackTracks(character)
    if not (Settings.Enabled or Settings.CounterEnabled) or not isValidTarget(character) then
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
        if eventName ~= "M1Windup" or not (Settings.Enabled or Settings.CounterEnabled) then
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

        local secondsUntilImpact = serverHitTime - Workspace:GetServerTimeNow()
        local m1AnimationIds = getAttackAnimationIndex(attacker)
        local comboStep = m1AnimationIds[normalizedAnimationId(animationId)] or 1
        if not isAttackThreatening(attacker, "M1", secondsUntilImpact, comboStep) then
            return
        end

        LastQueuedImpact[attacker] = serverHitTime
        LastPrimarySignal[attacker] = os.clock()

        if Settings.CounterEnabled then
            queueAutoCounter(attacker, "M1", secondsUntilImpact, comboStep)
        end

        if Settings.Enabled or Settings.CounterEnabled then
            queueParryAfter(attacker, secondsUntilImpact, "M1", false, comboStep)
        end
    end))

    log("M1Windup listener connected; CombatConfig-driven M1 timing is active.")
end

-- Prefer the server-created hitbox parts exposed by the current game build.
-- This watcher is a fallback for styles/variants whose animation metadata differs
-- from the local config prediction above.
local function findAttackerByCharacterName(characterName)
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            if character and (character.Name == characterName or player.Name == characterName) then
                return character
            end
        end
    end

    local model = Workspace:FindFirstChild(characterName)
    if model and model:IsA("Model") and model ~= getCharacter() then
        return model
    end
    return nil
end

local function connectReplicatedHitboxScanner()
    local hitboxesFolder = Workspace:WaitForChild("Hitboxes", 15)
    if not hitboxesFolder then
        warn("[ALEMANHA HUB] workspace.Hitboxes not found; using animation/config prediction only.")
        return
    end

    local accumulator = 0
    keepConnection(RunService.Heartbeat:Connect(function(deltaTime)
        if not (Settings.Enabled or Settings.CounterEnabled) then
            return
        end

        accumulator = accumulator + deltaTime
        if accumulator < 0.016 then -- Scan roughly once per rendered physics frame.
            return
        end
        accumulator = 0

        local now = os.clock()
        for swingKey, seenAt in pairs(SeenReplicatedHitboxSwings) do
            if now - seenAt > 5 then
                SeenReplicatedHitboxSwings[swingKey] = nil
            end
        end

        for _, hitboxPart in ipairs(hitboxesFolder:GetChildren()) do
            if hitboxPart:IsA("BasePart") then
                local ownerName = hitboxPart:GetAttribute("Owner")
                local attackName = hitboxPart:GetAttribute("AttackName")
                local swingId = hitboxPart:GetAttribute("VictimSwingId")

                if type(ownerName) == "string"
                    and (attackName == "M1" or attackName == "M2")
                    and type(swingId) == "string"
                    and swingId ~= "" then
                    local swingKey = ownerName .. "\001" .. attackName .. "\001" .. swingId
                    if not SeenReplicatedHitboxSwings[swingKey] then
                        local attacker = findAttackerByCharacterName(ownerName)
                        if attacker and isValidTarget(attacker)
                            and isReplicatedHitboxThreatening(attacker, hitboxPart) then
                            if Settings.CounterEnabled then
                                queueAutoCounter(attacker, attackName, 0.06, nil, hitboxPart)
                            end

                            -- Each replicated swing already has its own VictimSwingId.
                            -- Do not suppress a new swing for 300 ms just because the
                            -- same opponent attacked recently; that dropped fast combos.
                            local previousParry = LastParry
                            performParry(attacker, attackName .. " replicated hitbox", nil, hitboxPart)
                            if LastParry ~= previousParry then
                                SeenReplicatedHitboxSwings[swingKey] = now
                            end
                        end
                    end
                end
            end
        end
    end))

    log("Replicated Hitboxes watcher connected (Owner / AttackName / VictimSwingId).")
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
connectReplicatedHitboxScanner()

local styleCount = 0
if CombatConfig and type(CombatConfig.Styles) == "table" then
    for _ in pairs(CombatConfig.Styles) do
        styleCount = styleCount + 1
    end
end
log("Live CombatConfig loaded. Registered style configs:", styleCount)
log("M1: server M1Windup + style/combo-specific track fallback.")
log("M2: style/variant hitbox delays + multi-hit timings from CombatConfig.")

-- ALEMANHA HUB 1.0 | Combat-only interface
-- UI rebuilt to match the supplied dark/gold/red reference.
-- Combat logic above this section is intentionally preserved.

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

local function addCorner(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius)
    corner.Parent = parent
    return corner
end

local function addStroke(parent, color, thickness, transparency)
    local stroke = Instance.new("UIStroke")
    stroke.Color = color
    stroke.Thickness = thickness or 1
    stroke.Transparency = transparency or 0
    stroke.Parent = parent
    return stroke
end

local function addText(parent, name, text, position, size, font, color, textSize, xAlign)
    local label = Instance.new("TextLabel")
    label.Name = name
    label.BackgroundTransparency = 1
    label.Position = position
    label.Size = size
    label.Font = font or Enum.Font.Gotham
    label.Text = text
    label.TextColor3 = color or Color3.fromRGB(235, 235, 235)
    label.TextSize = textSize or 14
    label.TextXAlignment = xAlign or Enum.TextXAlignment.Left
    label.TextYAlignment = Enum.TextYAlignment.Center
    label.Parent = parent
    return label
end

local function addGermanFlag(parent, name, position, size, radius)
    local flag = Instance.new("Frame")
    flag.Name = name
    flag.Position = position
    flag.Size = size
    flag.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    flag.BorderSizePixel = 0
    flag.ClipsDescendants = true
    flag.ZIndex = (parent.ZIndex or 1) + 1
    flag.Parent = parent
    addCorner(flag, radius or 3)

    local stripeHeight = 1 / 3
    local stripes = {
        { "Black", Color3.fromRGB(0, 0, 0), 0 },
        { "Red", Color3.fromRGB(190, 0, 0), stripeHeight },
        { "Gold", Color3.fromRGB(255, 190, 0), stripeHeight * 2 },
    }

    for _, item in ipairs(stripes) do
        local stripe = Instance.new("Frame")
        stripe.Name = item[1]
        stripe.Position = UDim2.new(0, 0, item[3], 0)
        stripe.Size = UDim2.new(1, 0, stripeHeight, 1)
        stripe.BackgroundColor3 = item[2]
        stripe.BorderSizePixel = 0
        stripe.ZIndex = flag.ZIndex + 1
        stripe.Parent = flag
    end
    return flag
end

local function getViewport()
    local camera = Workspace.CurrentCamera
    return camera and camera.ViewportSize or Vector2.new(1280, 720)
end

-- Main window: scales down on smaller displays while keeping the same layout.
local Main = Instance.new("Frame")
Main.Name = "Main"
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.Position = UDim2.fromScale(0.5, 0.5)
Main.Size = UDim2.fromOffset(900, 635)
Main.BackgroundColor3 = Color3.fromRGB(7, 7, 8)
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Parent = ScreenGui
addCorner(Main, 18)
addStroke(Main, Color3.fromRGB(43, 43, 43), 1.5, 0.05)

local MainGradient = Instance.new("UIGradient")
MainGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(12, 12, 13)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(5, 5, 6)),
})
MainGradient.Rotation = 90
MainGradient.Parent = Main

local MainScale = Instance.new("UIScale")
MainScale.Name = "ResponsiveScale"
MainScale.Parent = Main

local function updateResponsiveScale()
    local viewport = getViewport()
    -- Keep every control/layout dimension intact, but scale the whole panel
    -- down by 10% on normal displays. Smaller viewports still get responsive fit.
    local scale = math.min(0.90, (viewport.X - 20) / 900, (viewport.Y - 20) / 635)
    MainScale.Scale = math.clamp(scale, 0.30, 0.90)
end
updateResponsiveScale()

local cameraForScale = Workspace.CurrentCamera
if cameraForScale then
    keepConnection(cameraForScale:GetPropertyChangedSignal("ViewportSize"):Connect(updateResponsiveScale))
end

-- Header -----------------------------------------------------------------------
local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Position = UDim2.fromOffset(0, 0)
Header.Size = UDim2.new(1, 0, 0, 100)
Header.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Header.BorderSizePixel = 0
Header.Parent = Main

local HeaderBottom = Instance.new("Frame")
HeaderBottom.Name = "HeaderBottomLine"
HeaderBottom.Position = UDim2.new(0, 0, 1, -1)
HeaderBottom.Size = UDim2.new(1, 0, 0, 1)
HeaderBottom.BackgroundColor3 = Color3.fromRGB(39, 39, 40)
HeaderBottom.BorderSizePixel = 0
HeaderBottom.Parent = Header

-- This transparent region is the only draggable part of the header.
local HeaderDragArea = Instance.new("Frame")
HeaderDragArea.Name = "HeaderDragArea"
HeaderDragArea.Position = UDim2.fromOffset(20, 8)
HeaderDragArea.Size = UDim2.new(1, -150, 1, -16)
HeaderDragArea.BackgroundTransparency = 1
HeaderDragArea.Active = true
HeaderDragArea.Parent = Header

local HeaderTitle = Instance.new("TextLabel")
HeaderTitle.Name = "HubTitle"
HeaderTitle.Position = UDim2.fromOffset(0, 8)
HeaderTitle.Size = UDim2.new(1, 0, 0, 45)
HeaderTitle.BackgroundTransparency = 1
HeaderTitle.Font = Enum.Font.GothamBold
HeaderTitle.RichText = true
HeaderTitle.Text = '<font color="#F0F0F0">ALEMANHA </font><font color="#B51D27">HUB</font><font color="#E2B93B"> 1.0</font>'
HeaderTitle.TextColor3 = Color3.fromRGB(240, 240, 240)
HeaderTitle.TextSize = 34
HeaderTitle.TextXAlignment = Enum.TextXAlignment.Left
HeaderTitle.Parent = HeaderDragArea

addText(
    HeaderDragArea,
    "Subtitle",
    "Gakuran  |  By unlockedz",
    UDim2.fromOffset(1, 53),
    UDim2.new(1, 0, 0, 25),
    Enum.Font.GothamMedium,
    Color3.fromRGB(175, 175, 175),
    17,
    Enum.TextXAlignment.Left
)

local function createHeaderButton(name, text, xOffset, textColor)
    local button = Instance.new("TextButton")
    button.Name = name
    button.AnchorPoint = Vector2.new(1, 0)
    button.Position = UDim2.new(1, xOffset, 0, 17)
    button.Size = UDim2.fromOffset(38, 38)
    button.BackgroundColor3 = Color3.fromRGB(18, 18, 20)
    button.BorderSizePixel = 0
    button.AutoButtonColor = true
    button.Font = Enum.Font.GothamMedium
    button.Text = text
    button.TextColor3 = textColor
    button.TextSize = 21
    button.Parent = Header
    addCorner(button, 10)
    addStroke(button, Color3.fromRGB(45, 45, 47), 1, 0.15)
    return button
end

local CloseButton = createHeaderButton("CloseButton", "×", -18, Color3.fromRGB(195, 45, 48))
local MinimizeButton = createHeaderButton("MinimizeButton", "—", -64, Color3.fromRGB(225, 190, 55))

-- Left sidebar: Combat is the only category. -----------------------------------
local Sidebar = Instance.new("Frame")
Sidebar.Name = "Sidebar"
Sidebar.Position = UDim2.fromOffset(0, 100)
Sidebar.Size = UDim2.new(0, 205, 1, -150)
Sidebar.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

local SidebarDivider = Instance.new("Frame")
SidebarDivider.Name = "SidebarDivider"
SidebarDivider.Position = UDim2.new(1, -1, 0, 0)
SidebarDivider.Size = UDim2.new(0, 1, 1, 0)
SidebarDivider.BackgroundColor3 = Color3.fromRGB(42, 42, 43)
SidebarDivider.BorderSizePixel = 0
SidebarDivider.Parent = Sidebar

local CombatNav = Instance.new("Frame")
CombatNav.Name = "CombatNavigationItem"
CombatNav.Position = UDim2.fromOffset(14, 24)
CombatNav.Size = UDim2.new(1, -28, 0, 60)
CombatNav.BackgroundColor3 = Color3.fromRGB(18, 18, 19)
CombatNav.BorderSizePixel = 0
CombatNav.Parent = Sidebar
addCorner(CombatNav, 8)

local NavAccent = Instance.new("Frame")
NavAccent.Name = "SelectedAccent"
NavAccent.Size = UDim2.new(0, 5, 1, -8)
NavAccent.Position = UDim2.fromOffset(0, 4)
NavAccent.BackgroundColor3 = Color3.fromRGB(222, 185, 45)
NavAccent.BorderSizePixel = 0
NavAccent.Parent = CombatNav
addCorner(NavAccent, 3)

local NavIcon = Instance.new("Frame")
NavIcon.Name = "CombatIcon"
NavIcon.Position = UDim2.fromOffset(22, 15)
NavIcon.Size = UDim2.fromOffset(30, 30)
NavIcon.BackgroundColor3 = Color3.fromRGB(54, 18, 20)
NavIcon.BorderSizePixel = 0
NavIcon.Parent = CombatNav
addCorner(NavIcon, 8)
addText(NavIcon, "IconLetter", "C", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBold, Color3.fromRGB(229, 190, 53), 17, Enum.TextXAlignment.Center)
addText(CombatNav, "CombatNavText", "COMBAT", UDim2.fromOffset(64, 0), UDim2.new(1, -72, 1, 0), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 58), 17)

local CombatNavButton = Instance.new("TextButton")
CombatNavButton.Name = "CombatNavButton"
CombatNavButton.Size = UDim2.fromScale(1, 1)
CombatNavButton.BackgroundTransparency = 1
CombatNavButton.Text = ""
CombatNavButton.AutoButtonColor = false
CombatNavButton.ZIndex = 10
CombatNavButton.Parent = CombatNav

local CounterNav = Instance.new("Frame")
CounterNav.Name = "CounterNavigationItem"
CounterNav.Position = UDim2.fromOffset(14, 96)
CounterNav.Size = UDim2.new(1, -28, 0, 60)
CounterNav.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
CounterNav.BorderSizePixel = 0
CounterNav.Parent = Sidebar
addCorner(CounterNav, 8)

local CounterNavAccent = Instance.new("Frame")
CounterNavAccent.Name = "SelectedAccent"
CounterNavAccent.Size = UDim2.new(0, 5, 1, -8)
CounterNavAccent.Position = UDim2.fromOffset(0, 4)
CounterNavAccent.BackgroundColor3 = Color3.fromRGB(190, 35, 40)
CounterNavAccent.BorderSizePixel = 0
CounterNavAccent.Visible = false
CounterNavAccent.Parent = CounterNav
addCorner(CounterNavAccent, 3)

local CounterIcon = Instance.new("Frame")
CounterIcon.Name = "CounterIcon"
CounterIcon.Position = UDim2.fromOffset(22, 15)
CounterIcon.Size = UDim2.fromOffset(30, 30)
CounterIcon.BackgroundColor3 = Color3.fromRGB(25, 18, 19)
CounterIcon.BorderSizePixel = 0
CounterIcon.Parent = CounterNav
addCorner(CounterIcon, 8)
addText(CounterIcon, "IconLetter", "M2", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBold, Color3.fromRGB(188, 65, 70), 12, Enum.TextXAlignment.Center)
addText(CounterNav, "CounterNavText", "COUNTER", UDim2.fromOffset(64, 0), UDim2.new(1, -72, 1, 0), Enum.Font.GothamBold, Color3.fromRGB(165, 165, 169), 16)

local CounterNavButton = Instance.new("TextButton")
CounterNavButton.Name = "CounterNavButton"
CounterNavButton.Size = UDim2.fromScale(1, 1)
CounterNavButton.BackgroundTransparency = 1
CounterNavButton.Text = ""
CounterNavButton.AutoButtonColor = false
CounterNavButton.ZIndex = 10
CounterNavButton.Parent = CounterNav

-- German flag banner and the requested status block.
local FlagBanner = Instance.new("Frame")
FlagBanner.Name = "GermanFlagBanner"
FlagBanner.Position = UDim2.new(0, 12, 1, -178)
FlagBanner.Size = UDim2.new(1, -24, 0, 82)
FlagBanner.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
FlagBanner.BorderSizePixel = 0
FlagBanner.ClipsDescendants = true
FlagBanner.Parent = Sidebar
addCorner(FlagBanner, 5)

local flagBlack = Instance.new("Frame")
flagBlack.Size = UDim2.new(1, 0, 1 / 3, 1)
flagBlack.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
flagBlack.BorderSizePixel = 0
flagBlack.Parent = FlagBanner
local flagRed = Instance.new("Frame")
flagRed.Position = UDim2.new(0, 0, 1 / 3, 0)
flagRed.Size = UDim2.new(1, 0, 1 / 3, 1)
flagRed.BackgroundColor3 = Color3.fromRGB(190, 0, 0)
flagRed.BorderSizePixel = 0
flagRed.Parent = FlagBanner
local flagGold = Instance.new("Frame")
flagGold.Position = UDim2.new(0, 0, 2 / 3, 0)
flagGold.Size = UDim2.new(1, 0, 1 / 3, 1)
flagGold.BackgroundColor3 = Color3.fromRGB(255, 190, 0)
flagGold.BorderSizePixel = 0
flagGold.Parent = FlagBanner

local Crest = Instance.new("Frame")
Crest.Name = "GermanCrest"
Crest.AnchorPoint = Vector2.new(0.5, 0.5)
Crest.Position = UDim2.fromScale(0.5, 0.5)
Crest.Size = UDim2.fromOffset(54, 66)
Crest.BackgroundColor3 = Color3.fromRGB(17, 17, 17)
Crest.BorderSizePixel = 0
Crest.ZIndex = 3
Crest.Parent = FlagBanner
addCorner(Crest, 8)
addStroke(Crest, Color3.fromRGB(226, 190, 53), 2, 0)
local CrestText = addText(Crest, "CrestText", "DE", UDim2.fromScale(0, 0), UDim2.fromScale(1, 1), Enum.Font.GothamBlack, Color3.fromRGB(235, 196, 58), 22, Enum.TextXAlignment.Center)
CrestText.ZIndex = 4

local StatusText = Instance.new("TextLabel")
StatusText.Name = "StatusText"
StatusText.Position = UDim2.new(0, 18, 1, -87)
StatusText.Size = UDim2.new(1, -34, 0, 22)
StatusText.BackgroundTransparency = 1
StatusText.RichText = true
StatusText.Font = Enum.Font.Gotham
StatusText.Text = 'Status: <font color="#43B66B">Injetado</font>'
StatusText.TextColor3 = Color3.fromRGB(220, 220, 220)
StatusText.TextSize = 14
StatusText.TextXAlignment = Enum.TextXAlignment.Left
StatusText.Parent = Sidebar

addText(Sidebar, "GameText", "Game: Gakuran", UDim2.new(0, 18, 1, -62), UDim2.new(1, -34, 0, 22), Enum.Font.Gotham, Color3.fromRGB(220, 220, 220), 14)
addText(Sidebar, "VersionText", "Version: 1.0", UDim2.new(0, 18, 1, -38), UDim2.new(1, -34, 0, 22), Enum.Font.Gotham, Color3.fromRGB(220, 220, 220), 14)

-- Main content: Combat opens immediately and contains only the three existing settings.
local Content = Instance.new("Frame")
Content.Name = "CombatContent"
Content.Position = UDim2.fromOffset(205, 100)
Content.Size = UDim2.new(1, -205, 1, -150)
Content.BackgroundTransparency = 1
Content.Parent = Main

local ContentInset = Instance.new("Frame")
ContentInset.Name = "ContentInset"
ContentInset.Position = UDim2.fromOffset(35, 18)
ContentInset.Size = UDim2.new(1, -70, 1, -35)
ContentInset.BackgroundTransparency = 1
ContentInset.Parent = Content

addText(ContentInset, "PageTitle", "COMBAT", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 48), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 52), 30)

local TitleUnderline = Instance.new("Frame")
TitleUnderline.Name = "TitleUnderline"
TitleUnderline.Position = UDim2.fromOffset(0, 58)
TitleUnderline.Size = UDim2.new(1, 0, 0, 4)
TitleUnderline.BackgroundColor3 = Color3.fromRGB(153, 24, 29)
TitleUnderline.BorderSizePixel = 0
TitleUnderline.Parent = ContentInset
local UnderlineGradient = Instance.new("UIGradient")
UnderlineGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(165, 28, 34)),
    ColorSequenceKeypoint.new(0.52, Color3.fromRGB(203, 159, 44)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(231, 196, 62)),
})
UnderlineGradient.Parent = TitleUnderline

addText(ContentInset, "CombatSectionLabel", "COMBAT", UDim2.fromOffset(0, 78), UDim2.new(1, 0, 0, 35), Enum.Font.GothamBold, Color3.fromRGB(172, 42, 47), 19)

local function createSettingCard(name, title, description, y, pageParent)
    local card = Instance.new("Frame")
    card.Name = name
    card.Position = UDim2.fromOffset(0, y)
    card.Size = UDim2.new(1, 0, 0, 82)
    card.BackgroundColor3 = Color3.fromRGB(19, 19, 21)
    card.BorderSizePixel = 0
    card.Parent = pageParent or ContentInset
    addCorner(card, 10)
    addStroke(card, Color3.fromRGB(42, 42, 44), 1, 0.25)

    addText(card, "Title", title, UDim2.fromOffset(20, 12), UDim2.new(1, -210, 0, 28), Enum.Font.GothamBold, Color3.fromRGB(238, 238, 238), 17)
    addText(card, "Description", description, UDim2.fromOffset(20, 42), UDim2.new(1, -210, 0, 25), Enum.Font.Gotham, Color3.fromRGB(158, 158, 162), 13)
    return card
end

-- Auto Parry toggle row --------------------------------------------------------
local AutoParryCard = createSettingCard(
    "AutoParryCard",
    "Auto Parry",
    "Automatically parry incoming attacks",
    125
)

local Toggle = Instance.new("TextButton")
Toggle.Name = "AutoParryToggle"
Toggle.AnchorPoint = Vector2.new(1, 0.5)
Toggle.Position = UDim2.new(1, -18, 0.5, 0)
Toggle.Size = UDim2.fromOffset(104, 42)
Toggle.BackgroundColor3 = Color3.fromRGB(40, 40, 42)
Toggle.BorderSizePixel = 0
Toggle.AutoButtonColor = false
Toggle.Text = ""
Toggle.Parent = AutoParryCard
addCorner(Toggle, 21)
addStroke(Toggle, Color3.fromRGB(65, 65, 67), 1, 0.2)

local ToggleText = addText(Toggle, "ToggleText", "OFF", UDim2.fromOffset(42, 0), UDim2.fromOffset(46, 42), Enum.Font.GothamBold, Color3.fromRGB(220, 220, 220), 13, Enum.TextXAlignment.Center)
local ToggleKnob = Instance.new("Frame")
ToggleKnob.Name = "ToggleKnob"
ToggleKnob.Position = UDim2.fromOffset(6, 6)
ToggleKnob.Size = UDim2.fromOffset(30, 30)
ToggleKnob.BackgroundColor3 = Color3.fromRGB(245, 245, 245)
ToggleKnob.BorderSizePixel = 0
ToggleKnob.Parent = Toggle
addCorner(ToggleKnob, 15)

-- Reusable compact selector card. ------------------------------------------------
local function createSelectorCard(name, title, description, y, displayText)
    local card = createSettingCard(name, title, description, y)

    local controls = Instance.new("Frame")
    controls.Name = "ValueControls"
    controls.AnchorPoint = Vector2.new(1, 0.5)
    controls.Position = UDim2.new(1, -18, 0.5, 0)
    controls.Size = UDim2.fromOffset(174, 42)
    controls.BackgroundTransparency = 1
    controls.Parent = card

    local function makeStepButton(buttonName, buttonText, x)
        local button = Instance.new("TextButton")
        button.Name = buttonName
        button.Position = UDim2.fromOffset(x, 5)
        button.Size = UDim2.fromOffset(32, 32)
        button.BackgroundColor3 = Color3.fromRGB(37, 37, 40)
        button.BorderSizePixel = 0
        button.AutoButtonColor = true
        button.Font = Enum.Font.GothamBold
        button.Text = buttonText
        button.TextColor3 = Color3.fromRGB(235, 235, 235)
        button.TextSize = 18
        button.Parent = controls
        addCorner(button, 7)
        return button
    end

    local minus = makeStepButton("Decrease", "−", 0)
    local value = Instance.new("TextLabel")
    value.Name = "Value"
    value.Position = UDim2.fromOffset(38, 5)
    value.Size = UDim2.fromOffset(98, 32)
    value.BackgroundColor3 = Color3.fromRGB(12, 12, 14)
    value.BorderSizePixel = 0
    value.Font = Enum.Font.GothamMedium
    value.Text = displayText
    value.TextColor3 = Color3.fromRGB(221, 221, 221)
    value.TextSize = 13
    value.Parent = controls
    addCorner(value, 7)

    local plus = makeStepButton("Increase", "+", 142)
    return card, minus, plus, value
end

local RotationCard, rotationMinus, rotationPlus, rotationValue = createSelectorCard(
    "ParryRotationCard",
    "Parry Rotation",
    "Choose the angle from which attacks can be parried",
    220,
    tostring(Settings.ParryRotation) .. "°"
)

local DistanceCard, distanceMinus, distancePlus, distanceValue = createSelectorCard(
    "ParryDistanceCard",
    "Parry Distance",
    "Set how far away incoming attacks are detected",
    315,
    tostring(Settings.ParryDistance) .. " studs"
)

local rotationOptions = { 90, 180, 360 }
local updateFooter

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
    updateFooter()
    log("Parry Rotation:", Settings.ParryRotation)
end

local function changeDistance(step)
    Settings.ParryDistance = math.clamp(Settings.ParryDistance + step, 1, 20)
    distanceValue.Text = tostring(Settings.ParryDistance) .. " studs"
    updateFooter()
    log("Parry Distance:", Settings.ParryDistance)
end

keepConnection(rotationMinus.Activated:Connect(function() changeRotation(-1) end))
keepConnection(rotationPlus.Activated:Connect(function() changeRotation(1) end))
keepConnection(distanceMinus.Activated:Connect(function() changeDistance(-1) end))
keepConnection(distancePlus.Activated:Connect(function() changeDistance(1) end))

-- Counter page ------------------------------------------------------------------
local CounterContent = Instance.new("Frame")
CounterContent.Name = "CounterContent"
CounterContent.Position = UDim2.fromOffset(205, 100)
CounterContent.Size = UDim2.new(1, -205, 1, -150)
CounterContent.BackgroundTransparency = 1
CounterContent.Visible = false
CounterContent.Parent = Main

local CounterInset = Instance.new("Frame")
CounterInset.Name = "CounterInset"
CounterInset.Position = UDim2.fromOffset(35, 18)
CounterInset.Size = UDim2.new(1, -70, 1, -35)
CounterInset.BackgroundTransparency = 1
CounterInset.Parent = CounterContent

addText(CounterInset, "PageTitle", "COUNTER", UDim2.fromOffset(0, 0), UDim2.new(1, 0, 0, 48), Enum.Font.GothamBold, Color3.fromRGB(225, 190, 52), 30)

local CounterTitleUnderline = Instance.new("Frame")
CounterTitleUnderline.Name = "TitleUnderline"
CounterTitleUnderline.Position = UDim2.fromOffset(0, 58)
CounterTitleUnderline.Size = UDim2.new(1, 0, 0, 4)
CounterTitleUnderline.BackgroundColor3 = Color3.fromRGB(153, 24, 29)
CounterTitleUnderline.BorderSizePixel = 0
CounterTitleUnderline.Parent = CounterInset

local CounterUnderlineGradient = Instance.new("UIGradient")
CounterUnderlineGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(165, 28, 34)),
    ColorSequenceKeypoint.new(0.52, Color3.fromRGB(203, 159, 44)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(231, 196, 62)),
})
CounterUnderlineGradient.Parent = CounterTitleUnderline

addText(CounterInset, "CounterSectionLabel", "AUTO COUNTER", UDim2.fromOffset(0, 78), UDim2.new(1, 0, 0, 35), Enum.Font.GothamBold, Color3.fromRGB(172, 42, 47), 19)

local AutoCounterCard = createSettingCard(
    "AutoCounterCard",
    "Auto Counter",
    "Automatically use your M2 against the selected enemy attack",
    125,
    CounterInset
)

local CounterToggle = Instance.new("TextButton")
CounterToggle.Name = "AutoCounterToggle"
CounterToggle.AnchorPoint = Vector2.new(1, 0.5)
CounterToggle.Position = UDim2.new(1, -18, 0.5, 0)
CounterToggle.Size = UDim2.fromOffset(104, 42)
CounterToggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
CounterToggle.BorderSizePixel = 0
CounterToggle.AutoButtonColor = false
CounterToggle.Text = ""
CounterToggle.Parent = AutoCounterCard
addCorner(CounterToggle, 21)
addStroke(CounterToggle, Color3.fromRGB(65, 65, 67), 1, 0.2)

local CounterToggleText = addText(CounterToggle, "ToggleText", "OFF", UDim2.fromOffset(46, 0), UDim2.fromOffset(46, 42), Enum.Font.GothamBold, Color3.fromRGB(220, 220, 220), 13, Enum.TextXAlignment.Center)
local CounterToggleKnob = Instance.new("Frame")
CounterToggleKnob.Name = "ToggleKnob"
CounterToggleKnob.Position = UDim2.fromOffset(6, 6)
CounterToggleKnob.Size = UDim2.fromOffset(30, 30)
CounterToggleKnob.BackgroundColor3 = Color3.fromRGB(245, 245, 245)
CounterToggleKnob.BorderSizePixel = 0
CounterToggleKnob.Parent = CounterToggle
addCorner(CounterToggleKnob, 15)

local CounterTriggerCard = createSettingCard(
    "CounterTriggerCard",
    "Counter Trigger",
    "Choose which enemy attack activates your M2",
    220,
    CounterInset
)

local CounterModeControls = Instance.new("Frame")
CounterModeControls.Name = "CounterModeControls"
CounterModeControls.AnchorPoint = Vector2.new(1, 0.5)
CounterModeControls.Position = UDim2.new(1, -18, 0.5, 0)
CounterModeControls.Size = UDim2.fromOffset(154, 42)
CounterModeControls.BackgroundTransparency = 1
CounterModeControls.Parent = CounterTriggerCard

local function createCounterModeButton(name, text, x)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Position = UDim2.fromOffset(x, 5)
    button.Size = UDim2.fromOffset(73, 32)
    button.BackgroundColor3 = Color3.fromRGB(37, 37, 40)
    button.BorderSizePixel = 0
    button.AutoButtonColor = true
    button.Font = Enum.Font.GothamBold
    button.Text = text
    button.TextColor3 = Color3.fromRGB(220, 220, 220)
    button.TextSize = 13
    button.Parent = CounterModeControls
    addCorner(button, 7)
    return button
end

local CounterM1Button = createCounterModeButton("CounterM1Button", "M1", 0)
local CounterM2Button = createCounterModeButton("CounterM2Button", "M2", 81)

local function updateCounterModeButtons()
    local m1Selected = Settings.CounterTrigger == "M1"
    CounterM1Button.BackgroundColor3 = m1Selected and Color3.fromRGB(160, 27, 34) or Color3.fromRGB(37, 37, 40)
    CounterM2Button.BackgroundColor3 = not m1Selected and Color3.fromRGB(160, 27, 34) or Color3.fromRGB(37, 37, 40)
    CounterM1Button.TextColor3 = m1Selected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(205, 205, 208)
    CounterM2Button.TextColor3 = not m1Selected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(205, 205, 208)
end

local function updateCounterToggle()
    if Settings.CounterEnabled then
        CounterToggle.BackgroundColor3 = Color3.fromRGB(178, 27, 34)
        CounterToggleText.Text = "ON"
        CounterToggleText.Position = UDim2.fromOffset(10, 0)
        CounterToggleText.TextColor3 = Color3.fromRGB(255, 255, 255)
        CounterToggleKnob.Position = UDim2.fromOffset(68, 6)
    else
        CounterToggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
        CounterToggleText.Text = "OFF"
        CounterToggleText.Position = UDim2.fromOffset(46, 0)
        CounterToggleText.TextColor3 = Color3.fromRGB(215, 215, 215)
        CounterToggleKnob.Position = UDim2.fromOffset(6, 6)
    end
end

local function setCounterEnabled(enabled)
    local nextEnabled = enabled == true
    if Settings.CounterEnabled and not nextEnabled then
        CounterSessionToken = CounterSessionToken + 1
        table.clear(PendingCounterByAttacker)
        if not Settings.Enabled then
            EnableToken = EnableToken + 1
            ParryConfirmToken = ParryConfirmToken + 1
            if ParryConfirmConnection then
                safeDisconnect(ParryConfirmConnection)
                ParryConfirmConnection = nil
            end
        end
    end
    Settings.CounterEnabled = nextEnabled
    if not Settings.CounterEnabled and not Settings.Enabled
        and AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
        pcall(Block.Unblock)
    end
    updateCounterToggle()
    log("Auto Counter:", Settings.CounterEnabled and "ON" or "OFF", "| trigger:", Settings.CounterTrigger)
end

local function setCounterTrigger(trigger)
    if trigger ~= "M1" and trigger ~= "M2" then
        return
    end
    if Settings.CounterTrigger ~= trigger then
        CounterSessionToken = CounterSessionToken + 1
        table.clear(PendingCounterByAttacker)
    end
    Settings.CounterTrigger = trigger
    updateCounterModeButtons()
    log("Auto Counter trigger:", trigger)
end

keepConnection(CounterToggle.Activated:Connect(function()
    setCounterEnabled(not Settings.CounterEnabled)
end))
keepConnection(CounterM1Button.Activated:Connect(function()
    setCounterTrigger("M1")
end))
keepConnection(CounterM2Button.Activated:Connect(function()
    setCounterTrigger("M2")
end))

updateCounterToggle()
updateCounterModeButtons()

local function setPage(page)
    local showCombat = page == "Combat"
    Content.Visible = showCombat
    CounterContent.Visible = not showCombat

    CombatNav.BackgroundColor3 = showCombat and Color3.fromRGB(18, 18, 19) or Color3.fromRGB(8, 8, 9)
    NavAccent.Visible = showCombat
    NavIcon.BackgroundColor3 = showCombat and Color3.fromRGB(54, 18, 20) or Color3.fromRGB(20, 20, 21)
    local combatLabel = CombatNav:FindFirstChild("CombatNavText")
    if combatLabel then
        combatLabel.TextColor3 = showCombat and Color3.fromRGB(225, 190, 58) or Color3.fromRGB(165, 165, 169)
    end

    CounterNav.BackgroundColor3 = showCombat and Color3.fromRGB(8, 8, 9) or Color3.fromRGB(18, 18, 19)
    CounterNavAccent.Visible = not showCombat
    CounterIcon.BackgroundColor3 = showCombat and Color3.fromRGB(20, 20, 21) or Color3.fromRGB(54, 18, 20)
    local counterLabel = CounterNav:FindFirstChild("CounterNavText")
    if counterLabel then
        counterLabel.TextColor3 = showCombat and Color3.fromRGB(165, 165, 169) or Color3.fromRGB(225, 190, 58)
    end
end

keepConnection(CombatNavButton.Activated:Connect(function()
    setPage("Combat")
end))
keepConnection(CounterNavButton.Activated:Connect(function()
    setPage("Counter")
end))
setPage("Combat")

-- Footer lists only the current combat settings.
local Footer = Instance.new("Frame")
Footer.Name = "Footer"
Footer.Position = UDim2.new(0, 205, 1, -50)
Footer.Size = UDim2.new(1, -205, 0, 42)
Footer.BackgroundColor3 = Color3.fromRGB(8, 8, 9)
Footer.BorderSizePixel = 0
Footer.Parent = Main

local FooterTopLine = Instance.new("Frame")
FooterTopLine.Size = UDim2.new(1, 0, 0, 1)
FooterTopLine.BackgroundColor3 = Color3.fromRGB(42, 42, 43)
FooterTopLine.BorderSizePixel = 0
FooterTopLine.Parent = Footer

local FooterParryText = addText(Footer, "FooterParryText", "Auto Parry: OFF", UDim2.fromOffset(30, 4), UDim2.new(0.34, -30, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13)
local FooterRotationText = addText(Footer, "FooterRotationText", "Parry Rotation: 180°", UDim2.new(0.36, 0, 0, 4), UDim2.new(0.32, 0, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13, Enum.TextXAlignment.Center)
local FooterDistanceText = addText(Footer, "FooterDistanceText", "Parry Distance: 15 studs", UDim2.new(0.68, 0, 0, 4), UDim2.new(0.30, -20, 1, -7), Enum.Font.GothamMedium, Color3.fromRGB(210, 210, 210), 13, Enum.TextXAlignment.Right)

local BottomFlagAccent = Instance.new("Frame")
BottomFlagAccent.Name = "BottomGermanAccent"
BottomFlagAccent.Position = UDim2.new(0, 0, 1, -7)
BottomFlagAccent.Size = UDim2.new(1, 0, 0, 7)
BottomFlagAccent.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
BottomFlagAccent.BorderSizePixel = 0
BottomFlagAccent.Parent = Main

local BottomRed = Instance.new("Frame")
BottomRed.Position = UDim2.new(0, 0, 0, 2)
BottomRed.Size = UDim2.new(1, 0, 0, 3)
BottomRed.BackgroundColor3 = Color3.fromRGB(190, 0, 0)
BottomRed.BorderSizePixel = 0
BottomRed.Parent = BottomFlagAccent
local BottomGold = Instance.new("Frame")
BottomGold.Position = UDim2.new(0, 0, 0, 5)
BottomGold.Size = UDim2.new(1, 0, 0, 2)
BottomGold.BackgroundColor3 = Color3.fromRGB(255, 190, 0)
BottomGold.BorderSizePixel = 0
BottomGold.Parent = BottomFlagAccent

updateFooter = function()
    FooterParryText.Text = "Auto Parry: " .. (Settings.Enabled and "ON" or "OFF")
    FooterParryText.TextColor3 = Settings.Enabled and Color3.fromRGB(221, 65, 69) or Color3.fromRGB(190, 190, 190)
    FooterRotationText.Text = "Parry Rotation: " .. tostring(Settings.ParryRotation) .. "°"
    FooterDistanceText.Text = "Parry Distance: " .. tostring(Settings.ParryDistance) .. " studs"
end

local function updateToggle()
    if Settings.Enabled then
        Toggle.BackgroundColor3 = Color3.fromRGB(178, 27, 34)
        ToggleText.Text = "ON"
        ToggleText.Position = UDim2.fromOffset(10, 0)
        ToggleText.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleKnob.Position = UDim2.fromOffset(68, 6)
    else
        Toggle.BackgroundColor3 = Color3.fromRGB(38, 38, 40)
        ToggleText.Text = "OFF"
        ToggleText.Position = UDim2.fromOffset(46, 0)
        ToggleText.TextColor3 = Color3.fromRGB(215, 215, 215)
        ToggleKnob.Position = UDim2.fromOffset(6, 6)
    end
    updateFooter()
end

local function setEnabled(enabled)
    local nextEnabled = enabled == true
    if Settings.Enabled and not nextEnabled and not Settings.CounterEnabled then
        EnableToken = EnableToken + 1
    end

    Settings.Enabled = nextEnabled
    updateToggle()

    if not Settings.Enabled and not Settings.CounterEnabled and AutoBlockOwned and type(Block) == "table" then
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

-- Draggable header and draggable minimized flag. --------------------------------
local function bindDraggable(handle, target, clampTarget)
    local state = {
        dragging = false,
        dragInput = nil,
        dragStart = nil,
        startPosition = nil,
        moved = false,
    }

    keepConnection(handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            state.dragging = true
            state.moved = false
            state.dragStart = input.Position
            state.startPosition = target.Position
            state.dragInput = nil
        end
    end))

    keepConnection(handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            state.dragInput = input
        end
    end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        local isMouseMove = input.UserInputType == Enum.UserInputType.MouseMovement
        local isTouchMove = state.dragInput ~= nil and input == state.dragInput

        if state.dragging and (isMouseMove or isTouchMove) then
            local delta = input.Position - state.dragStart
            if delta.Magnitude > 4 then
                state.moved = true
            end

            if state.moved then
                local newPosition = UDim2.new(
                    state.startPosition.X.Scale,
                    state.startPosition.X.Offset + delta.X,
                    state.startPosition.Y.Scale,
                    state.startPosition.Y.Offset + delta.Y
                )

                if clampTarget then
                    local viewport = getViewport()
                    local absSize = target.AbsoluteSize
                    local x = math.clamp(newPosition.X.Offset, 0, math.max(0, viewport.X - absSize.X))
                    local y = math.clamp(newPosition.Y.Offset, 0, math.max(0, viewport.Y - absSize.Y))
                    newPosition = UDim2.fromOffset(x, y)
                end

                target.Position = newPosition
            end
        end
    end))

    keepConnection(UserInputService.InputEnded:Connect(function(input)
        if state.dragging and (
            input.UserInputType == Enum.UserInputType.MouseButton1
            or (input.UserInputType == Enum.UserInputType.Touch and state.dragInput == input)
        ) then
            state.dragging = false
            state.dragInput = nil
            if state.moved then
                task.delay(0.18, function()
                    state.moved = false
                end)
            end
        end
    end))

    return function()
        return state.moved
    end
end

local wasHeaderDragged = bindDraggable(HeaderDragArea, Main, false)

-- Minimized restore button: flag-only square, movable around the screen.
local MinimizedButton = Instance.new("TextButton")
MinimizedButton.Name = "ALEMANHA_HUB_RestoreButton"
MinimizedButton.AnchorPoint = Vector2.new(0, 0)
MinimizedButton.Position = UDim2.fromOffset(24, 180)
MinimizedButton.Size = UDim2.fromOffset(54, 54)
MinimizedButton.BackgroundColor3 = Color3.fromRGB(7, 7, 8)
MinimizedButton.BorderSizePixel = 0
MinimizedButton.AutoButtonColor = false
MinimizedButton.Text = ""
MinimizedButton.Visible = false
MinimizedButton.ZIndex = 30
MinimizedButton.Parent = ScreenGui
addCorner(MinimizedButton, 11)
addStroke(MinimizedButton, Color3.fromRGB(194, 31, 39), 1.5, 0)
addGermanFlag(MinimizedButton, "GermanFlag", UDim2.fromOffset(9, 13), UDim2.fromOffset(36, 28), 3)

local wasIconDragged = bindDraggable(MinimizedButton, MinimizedButton, true)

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
        local viewport = getViewport()
        local iconPosition = MinimizedButton.AbsolutePosition
        local iconSize = MinimizedButton.AbsoluteSize
        local panelSize = Main.AbsoluteSize
        local centerX = iconPosition.X + iconSize.X * 0.5
        local centerY = iconPosition.Y + iconSize.Y * 0.5

        centerX = math.clamp(centerX, panelSize.X * 0.5, math.max(panelSize.X * 0.5, viewport.X - panelSize.X * 0.5))
        centerY = math.clamp(centerY, panelSize.Y * 0.5, math.max(panelSize.Y * 0.5, viewport.Y - panelSize.Y * 0.5))

        Main.Position = UDim2.fromOffset(centerX, centerY)
        MinimizedButton.Visible = false
        Main.Visible = true
        log("Panel restored.")
    end
end

keepConnection(MinimizeButton.Activated:Connect(function()
    setMinimized(true)
end))

keepConnection(MinimizedButton.Activated:Connect(function()
    if wasIconDragged() then
        return
    end
    setMinimized(false)
end))

keepConnection(CloseButton.Activated:Connect(function()
    setEnabled(false)
    if type(ENV.ALEMANHA_HUB_CLEANUP) == "function" then
        ENV.ALEMANHA_HUB_CLEANUP()
    else
        ScreenGui:Destroy()
    end
end))

-- Cleanup preserves the original combat logic's shutdown behavior.
ENV.ALEMANHA_HUB_CLEANUP = function()
    Settings.Enabled = false
    Settings.CounterEnabled = false
    CounterSessionToken = CounterSessionToken + 1
    ParryConfirmToken = ParryConfirmToken + 1
    if ParryConfirmConnection then
        safeDisconnect(ParryConfirmConnection)
        ParryConfirmConnection = nil
    end
    table.clear(PendingCounterByAttacker)
    table.clear(WatchingM1Tracks)
    table.clear(WatchingM2Tracks)
    EnableToken = EnableToken + 1

    if AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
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

updateFooter()
log("Loaded. Combat page active. Auto Parry, Parry Rotation and Parry Distance are available.")
