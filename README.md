--[[
    Nexus V5 | Pro — TPS Street Soccer
    Neymar Hub (Reach, Auto Goal, Silent Aim, Auto Follow, FlyToBall,
    BallShape, FieldTexture, Avatar Stealer, Xbox D-pad)
    + TouchSens + Shift Lock + FFlags + Old Textures + FOV
]]

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Players            = game:GetService("Players")
local Workspace          = game:GetService("Workspace")
local Lighting           = game:GetService("Lighting")
local RunService         = game:GetService("RunService")
local UserInputService   = game:GetService("UserInputService")
local ContextActionService = game:GetService("ContextActionService")

local player = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- ============================================================
-- STATE (unificado)
-- ============================================================
local S = {
    -- TouchSens
    sens       = 1.5,
    maxSens    = 1000,
    camEnabled = false,
    yaw        = 0,
    pitch      = 0,
    distance   = 12,
    activeTouch= nil,
    lastPos    = nil,
    shiftLock  = false,

    -- Neymar Reach
    FLeg = false, RLeg = false, FHead = false, FTorso = false,
    ReachSize = 3,
    OffsetX = 0, OffsetY = 0, OffsetZ = 0,
    Visual = false,
    AutoDisableReach = true,
    ReachSafe = true,
    ReachSafeDist = 70,
    Disfarce = false,

    -- Helpers
    AutoFollow = false,
    WalkSpeed = 23,
    FollowPercent = 100,
    FlyToBall = false,
    FlySpeed = 50,

    -- Chute
    AutoGoal = false,
    AutoGoalRadius = 65,
    SilentAim = false,

    -- Visual
    BallShape = "Ball",
    FieldTexture = false,

    -- Avatar
    AvatarTarget = "",

    -- FOV
    FOVEnabled = false,
    FOVBoost = 70,

    -- Old Textures / FFlags
    Massinha = false,
}

local Config = {
    BASE_DEG_PER_PIXEL   = 0.25,
    BASE_PAD_DEG_PER_SEC = 120,
    PAD_DEADZONE         = 0.15,
    INVERT_PAD_Y         = false,
    PAD_TOGGLE_KEY       = Enum.KeyCode.ButtonSelect,
    PAD_SENS_UP          = Enum.KeyCode.DPadUp,
    PAD_SENS_DOWN        = Enum.KeyCode.DPadDown,
    PAD_SENS_FACTOR      = 1.1,
    MIN_SENS             = 0.2,
    MIN_PITCH            = -80,
    MAX_PITCH            = 80,
    MIN_DIST             = 2,
    MAX_DIST             = 40,
    FOCUS_OFFSET         = Vector3.new(0, 1.5, 0),
    LEFT_DEAD_ZONE       = 0.35,
    INVERT_Y             = false,
    COLLISION_PADDING    = 0.3,
    MIN_CAM_DIST         = 0.8,
    FADE_DIST            = 1.5,
    SHIFT_LOCK_RADIUS    = 18,
}

-- ============================================================
-- HELPERS GERAIS
-- ============================================================
local function getHRP()
    local char = player.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end
local function getHum()
    local char = player.Character
    return char and char:FindFirstChildOfClass("Humanoid")
end
local function getBall()
    local vf = Workspace:FindFirstChild("ViewportFrame")
    if vf then
        local tps = vf:FindFirstChild("TPS")
        if tps and tps:IsA("BasePart") then return tps end
    end
    local sys = Workspace:FindFirstChild("TPSSystem")
    if sys then
        local t = sys:FindFirstChild("TPS")
        if t and t:IsA("BasePart") then return t end
    end
    return Workspace:FindFirstChild("Ball")
end

-- ============================================================
-- VISUAL REACH (Neymar method)
-- ============================================================
local visualFolder = Workspace:FindFirstChild("NeymarHubVisuals")
if not visualFolder then
    visualFolder = Instance.new("Folder")
    visualFolder.Name = "NeymarHubVisuals"
    visualFolder.Parent = Workspace
end

local function mkBox(color)
    local pt = Instance.new("Part")
    pt.Shape = Enum.PartType.Ball
    pt.Color = color
    pt.Material = Enum.Material.ForceField
    pt.Transparency = 0.85
    pt.CanCollide = false
    pt.Anchored = true
    pt.CastShadow = false
    pt.Parent = visualFolder
    return pt
end

local vLegL  = mkBox(Color3.fromRGB(0, 255, 0))
local vLegR  = mkBox(Color3.fromRGB(0, 150, 255))
local vHead  = mkBox(Color3.fromRGB(255, 0, 255))
local vTorso = mkBox(Color3.fromRGB(255, 150, 0))

-- ============================================================
-- GOAL
-- ============================================================
local cachedGoal = nil
local spawnPos = nil

local function getOpponentGoal()
    if cachedGoal and cachedGoal.Parent then return cachedGoal end
    local goals = {}
    for _, name in ipairs({"LGoals", "RGoals", "Goal", "GoalPart"}) do
        local c = Workspace:FindFirstChild(name)
        if c and c:IsA("BasePart") then table.insert(goals, c) end
    end
    if #goals == 0 then return nil end
    if #goals == 1 then cachedGoal = goals[1] ; return cachedGoal end

    if not spawnPos then
        local hrp = getHRP()
        if hrp then spawnPos = hrp.Position end
    end
    if spawnPos then
        table.sort(goals, function(a, b)
            return (a.Position - spawnPos).Magnitude > (b.Position - spawnPos).Magnitude
        end)
        cachedGoal = goals[1]
        return cachedGoal
    end
    return goals[1]
end

-- ============================================================
-- SILENT AIM — hook no Kick
-- ============================================================
pcall(function()
    local oldNamecall
    oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
        local method = getnamecallmethod()
        if S.Disfarce then return oldNamecall(self, ...) end
        if not checkcaller() and method == "FireServer" and self.Name == "Kick" then
            local args = {...}
            if S.SilentAim and #args >= 4 and typeof(args[4]) == "Vector3" then
                local goal = getOpponentGoal()
                if goal then args[4] = goal.Position end
            end
            return oldNamecall(self, table.unpack(args))
        end
        return oldNamecall(self, ...)
    end))
end)

-- ============================================================
-- AUTO GOAL
-- ============================================================
local lastAutoKick = 0
local isEquipping = false

RunService.Heartbeat:Connect(function()
    if not S.AutoGoal or isEquipping or S.Disfarce then return end
    local ball = getBall()
    local goal = getOpponentGoal()
    local char = player.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if ball and goal and hum and hrp then
        local dPlayer = (hrp.Position - ball.Position).Magnitude
        local dGoal = (ball.Position - goal.Position).Magnitude
        if dPlayer <= 15 and dGoal <= S.AutoGoalRadius then
            if tick() - lastAutoKick > 2 then
                lastAutoKick = tick()
                isEquipping = true
                task.spawn(function()
                    local tool = char:FindFirstChild("Kick") or player.Backpack:FindFirstChild("Kick")
                    if tool then
                        if tool.Parent ~= char then
                            pcall(function() hum:EquipTool(tool) end)
                            task.wait(0.1)
                        end
                        if tool.Parent == char then
                            pcall(function() tool:Activate() end)
                        end
                    end
                    task.wait(0.5)
                    isEquipping = false
                end)
            end
        end
    end
end)

-- ============================================================
-- XBOX CONTROLS
-- ============================================================
local function handleController(action, state)
    if state ~= Enum.UserInputState.Begin then return Enum.ContextActionResult.Sink end
    if action == "Neymar_Left" then
        local newState = not (S.FLeg or S.RLeg or S.FHead or S.FTorso)
        S.FLeg = newState ; S.RLeg = newState ; S.FHead = newState ; S.FTorso = newState
        Rayfield:Notify({Title = "Reach " .. (newState and "ON" or "OFF"), Content = "D-pad Left", Duration = 2})
    elseif action == "Neymar_Right" then
        S.AutoFollow = not S.AutoFollow
        Rayfield:Notify({Title = "Follow " .. (S.AutoFollow and "ON" or "OFF"), Content = "D-pad Right", Duration = 2})
    elseif action == "Neymar_Up" then
        if S.ReachSize < 35 then
            S.ReachSize = S.ReachSize + 1
            Rayfield:Notify({Title = "Reach +1", Content = S.ReachSize .. " studs", Duration = 1.5})
        end
    elseif action == "Neymar_Down" then
        if S.ReachSize > 1 then
            S.ReachSize = S.ReachSize - 1
            Rayfield:Notify({Title = "Reach -1", Content = S.ReachSize .. " studs", Duration = 1.5})
        end
    end
    return Enum.ContextActionResult.Sink
end

ContextActionService:BindActionAtPriority("Neymar_Left",  handleController, false, 3000, Enum.KeyCode.DPadLeft)
ContextActionService:BindActionAtPriority("Neymar_Right", handleController, false, 3000, Enum.KeyCode.DPadRight)
ContextActionService:BindActionAtPriority("Neymar_Up",    handleController, false, 3000, Enum.KeyCode.DPadUp)
ContextActionService:BindActionAtPriority("Neymar_Down",  handleController, false, 3000, Enum.KeyCode.DPadDown)

-- ============================================================
-- REACH LOOP
-- ============================================================
local isMoving = true
local stoppedTime = 0

RunService.PreSimulation:Connect(function()
    local char = player.Character
    if not char then return end
    local ball = getBall()
    if not ball then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    local speed = hum.MoveDirection.Magnitude
    if speed > 0.1 then isMoving = true ; stoppedTime = 0
    else isMoving = false ; stoppedTime = stoppedTime + 0.1 end

    if S.Disfarce then
        vLegL.Transparency = 1 ; vLegR.Transparency = 1
        vHead.Transparency = 1 ; vTorso.Transparency = 1
        return
    end

    local base = S.ReachSize
    local ll = char:FindFirstChild("Left Leg") or char:FindFirstChild("LeftLowerLeg")
    local rl = char:FindFirstChild("Right Leg") or char:FindFirstChild("RightLowerLeg")
    local hd = char:FindFirstChild("Head")
    local tor = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")

    local function applyOffset(cf)
        return cf * CFrame.new(S.OffsetX, S.OffsetY, S.OffsetZ)
    end

    if ll then vLegL.Size = Vector3.new(base, base, base) ; vLegL.CFrame = applyOffset(ll.CFrame) end
    if rl then vLegR.Size = Vector3.new(base, base, base) ; vLegR.CFrame = applyOffset(rl.CFrame) end
    if hd then vHead.Size = Vector3.new(base, base, base) ; vHead.CFrame = applyOffset(hd.CFrame) end
    if tor then vTorso.Size = Vector3.new(base, base, base) ; vTorso.CFrame = applyOffset(tor.CFrame) end

    local distToBall = (hrp.Position - ball.Position).Magnitude
    local canReach = true
    if S.AutoDisableReach and not isMoving and stoppedTime > 1.5 then canReach = false end
    if S.ReachSafe and distToBall > S.ReachSafeDist then canReach = false end

    local function inBox(box, b)
        local v = box.CFrame:PointToObjectSpace(b.Position)
        local s = box.Size * 0.5
        return math.abs(v.X) <= s.X and math.abs(v.Y) <= s.Y and math.abs(v.Z) <= s.Z
    end

    if canReach and firetouchinterest then
        if S.FLeg and inBox(vLegL, ball) and ll then
            pcall(firetouchinterest, ll, ball, 0) ; pcall(firetouchinterest, ll, ball, 1)
        end
        if S.RLeg and inBox(vLegR, ball) and rl then
            pcall(firetouchinterest, rl, ball, 0) ; pcall(firetouchinterest, rl, ball, 1)
        end
        if S.FHead and inBox(vHead, ball) and hd then
            pcall(firetouchinterest, hd, ball, 0) ; pcall(firetouchinterest, hd, ball, 1)
        end
        if S.FTorso and inBox(vTorso, ball) and tor then
            pcall(firetouchinterest, tor, ball, 0) ; pcall(firetouchinterest, tor, ball, 1)
        end
    end
end)

-- ============================================================
-- MOVEMENT & VISUAL LOOP
-- ============================================================
RunService.Heartbeat:Connect(function()
    local char = player.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local ball = getBall()
    local hrp = char:FindFirstChild("HumanoidRootPart")

    if S.Disfarce then hum.WalkSpeed = 16 ; return end

    if ball and ball:IsA("Part") then
        if S.BallShape == "Ball" then ball.Shape = Enum.PartType.Ball
        elseif S.BallShape == "Block" then ball.Shape = Enum.PartType.Block
        elseif S.BallShape == "Cylinder" then ball.Shape = Enum.PartType.Cylinder
        elseif S.BallShape == "Wedge" then ball.Shape = Enum.PartType.Wedge end
    end

    if S.FlyToBall and ball and hrp and ball.Position.Y > hrp.Position.Y + 5 then
        local dir = (ball.Position - hrp.Position).Unit
        hrp.Velocity = Vector3.new(dir.X * S.FlySpeed, (dir.Y * S.FlySpeed) + 10, dir.Z * S.FlySpeed)
        hum:ChangeState(Enum.HumanoidStateType.Physics)
    end

    if S.AutoFollow and ball then
        hum:MoveTo(ball.Position)
        hum.WalkSpeed = 23 * (S.FollowPercent / 100)
    elseif not S.AutoFollow and not S.Disfarce then
        hum.WalkSpeed = S.WalkSpeed
    end

    if S.Visual and not S.Disfarce then
        vLegL.Transparency = S.FLeg and 0.85 or 1
        vLegR.Transparency = S.RLeg and 0.85 or 1
        vHead.Transparency = S.FHead and 0.85 or 1
        vTorso.Transparency = S.FTorso and 0.85 or 1
    else
        vLegL.Transparency = 1 ; vLegR.Transparency = 1
        vHead.Transparency = 1 ; vTorso.Transparency = 1
    end
end)

-- ============================================================
-- AVATAR STEALER
-- ============================================================
local function stealAvatar(username)
    task.spawn(function()
        local char = player.Character or player.CharacterAdded:Wait()
        local ok, userId = pcall(function() return Players:GetUserIdFromNameAsync(username) end)
        if not ok or not userId then return end

        for _, child in ipairs(char:GetChildren()) do
            if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants")
                or child:IsA("BodyColors") or child:IsA("CharacterMesh") then
                child:Destroy()
            end
        end

        local ok2, appearance = pcall(function() return Players:GetCharacterAppearanceAsync(userId) end)
        if ok2 and appearance then
            for _, child in ipairs(appearance:GetChildren()) do
                if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("BodyColors") then
                    child:Clone().Parent = char
                end
            end
            appearance:Destroy()
            Rayfield:Notify({Title = "Avatar", Content = "Avatar de " .. username .. " aplicado!", Duration = 4})
        end
    end)
end

-- ============================================================
-- FIELD TEXTURE
-- ============================================================
local grassTex = "rbxassetid://9120386436"
local function toggleFieldTexture(enable)
    if enable then
        for _, v in ipairs(Workspace:GetDescendants()) do
            if v:IsA("BasePart") and (v.Name:lower():find("baseplate") or v.Name:lower():find("ground")
                or v.Name:lower():find("field") or v.Name:lower():find("pitch")) then
                if not v:FindFirstChild("NeymarFieldTex") then
                    local tex = Instance.new("Texture")
                    tex.Name = "NeymarFieldTex"
                    tex.Texture = grassTex
                    tex.Face = Enum.NormalId.Top
                    tex.StudsPerTileU = 20
                    tex.StudsPerTileV = 20
                    tex.Parent = v
                end
            end
        end
    else
        for _, v in ipairs(Workspace:GetDescendants()) do
            local tex = v:FindFirstChild("NeymarFieldTex")
            if tex then tex:Destroy() end
        end
    end
end

-- ============================================================
-- TOUCHSENS (camera)
-- ============================================================
local camParams = RaycastParams.new()
camParams.FilterType = Enum.RaycastFilterType.Exclude
camParams.RespectCanCollide = true
local fadedChar, fadedState = nil, false

local function getFocus()
    local char = player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return nil, char end
    return root.Position + Config.FOCUS_OFFSET, char
end
local function applyFade(char, hidden)
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BasePart") then d.LocalTransparencyModifier = hidden and 1 or 0 end
    end
end
local function setFade(char, hidden)
    if char == fadedChar and hidden == fadedState then return end
    if fadedChar and fadedChar ~= char and fadedState then applyFade(fadedChar, false) end
    if char then applyFade(char, hidden) end
    fadedChar, fadedState = char, hidden
end
local function syncFromCamera()
    local focus = getFocus()
    if not Camera or not focus then return end
    local look = Camera.CFrame.LookVector
    S.yaw = math.deg(math.atan2(-look.X, -look.Z))
    S.pitch = math.clamp(math.deg(math.asin(look.Y)), Config.MIN_PITCH, Config.MAX_PITCH)
    S.distance = math.clamp((Camera.CFrame.Position - focus).Magnitude, Config.MIN_DIST, Config.MAX_DIST)
end
local function setCamEnabled(value)
    S.camEnabled = value
    S.activeTouch, S.lastPos = nil, nil
    if Camera then
        if value then
            syncFromCamera()
            Camera.CameraType = Enum.CameraType.Scriptable
            local hum = getHum()
            if hum then hum.AutoRotate = false end
        else
            Camera.CameraType = Enum.CameraType.Custom
            setFade(fadedChar, false)
            local hum = getHum()
            if hum then hum.AutoRotate = true end
        end
    end
end
local function padVector()
    for _, pad in ipairs(UserInputService:GetConnectedGamepads()) do
        for _, st in ipairs(UserInputService:GetGamepadState(pad)) do
            if st.KeyCode == Enum.KeyCode.Thumbstick2 then
                local p = Vector2.new(st.Position.X, st.Position.Y)
                local mag = p.Magnitude
                if mag > Config.PAD_DEADZONE then
                    local scaled = math.min((mag - Config.PAD_DEADZONE) / (1 - Config.PAD_DEADZONE), 1)
                    return p.Unit * scaled
                end
            end
        end
    end
    return Vector2.zero
end

UserInputService.InputBegan:Connect(function(input, gp)
    if not S.camEnabled or gp or S.activeTouch then return end
    if input.UserInputType ~= Enum.UserInputType.Touch then return end
    local width = Camera and Camera.ViewportSize.X or 0
    if input.Position.X < width * Config.LEFT_DEAD_ZONE then return end
    S.activeTouch = input
    S.lastPos = input.Position
end)
UserInputService.InputChanged:Connect(function(input)
    if not S.camEnabled or input ~= S.activeTouch or not S.lastPos then return end
    local delta = input.Position - S.lastPos
    S.lastPos = input.Position
    local k = Config.BASE_DEG_PER_PIXEL * S.sens
    S.yaw = S.yaw - delta.X * k
    local dy = Config.INVERT_Y and delta.Y or -delta.Y
    S.pitch = math.clamp(S.pitch + dy * k, Config.MIN_PITCH, Config.MAX_PITCH)
end)
UserInputService.InputEnded:Connect(function(input)
    if input == S.activeTouch then S.activeTouch, S.lastPos = nil, nil end
end)

-- Shift Lock
local function applyShiftLock()
    if not S.shiftLock then return end
    local hrp = getHRP()
    if not hrp then return end
    local camLook = Camera.CFrame.LookVector    local flat = Vector3.new(camLook.X, 0, camLook.Z)
    if flat.Magnitude > 0.01 then
        local cf = CFrame.new(hrp.Position, hrp.Position + flat.Unit)
        hrp.CFrame = hrp.CFrame:Lerp(cf, 0.4)
    end
end

-- ============================================================
-- SHIFT LOCK VISUAL (círculo vazado)
-- ============================================================
local function createShiftLockCircle()
    local old = player:WaitForChild("PlayerGui"):FindFirstChild("NexusShiftLock")
    if old then old:Destroy() end
    local sg = Instance.new("ScreenGui")
    sg.Name = "NexusShiftLock" ; sg.ResetOnSpawn = false
    sg.IgnoreGuiInset = true ; sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = player:WaitForChild("PlayerGui")

    local container = Instance.new("Frame")
    container.Name = "Container"
    container.Size = UDim2.new(0, Config.SHIFT_LOCK_RADIUS * 2, 0, Config.SHIFT_LOCK_RADIUS * 2)
    container.AnchorPoint = Vector2.new(0.5, 0.5)
    container.Position = UDim2.new(0.5, 0, 0.5, 0)
    container.BackgroundTransparency = 1
    container.BorderSizePixel = 0
    container.ZIndex = 999
    container.Parent = sg

    local circle = Instance.new("Frame")
    circle.Size = UDim2.new(1, 0, 1, 0)
    circle.BackgroundTransparency = 1
    circle.BorderSizePixel = 0
    circle.ZIndex = 999
    circle.Parent = container
    Instance.new("UICorner", circle).CornerRadius = UDim.new(1, 0)
    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(255, 255, 255)
    stroke.Thickness = 2
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    stroke.Parent = circle

    local dot = Instance.new("Frame")
    dot.Size = UDim2.new(0, 4, 0, 4)
    dot.AnchorPoint = Vector2.new(0.5, 0.5)
    dot.Position = UDim2.new(0.5, 0, 0.5, 0)
    dot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    dot.BorderSizePixel = 0
    dot.ZIndex = 1000
    dot.Parent = container
    Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

    return sg, container
end

local shiftGui, shiftContainer = createShiftLockCircle()
shiftGui.Enabled = false

local function updateShiftVisual()
    shiftGui.Enabled = S.shiftLock
    if S.shiftLock then
        local size = Config.SHIFT_LOCK_RADIUS * 2
        shiftContainer.Size = UDim2.new(0, size, 0, size)
    end
end

-- ============================================================
-- CAMERA UPDATE LOOP
-- ============================================================
RunService:BindToRenderStep("NexusCam", Enum.RenderPriority.Camera.Value + 100, function(dt)
    if not S.camEnabled then return end
    local focus, char = getFocus()
    if not Camera or not focus then return end
    if Camera.CameraType ~= Enum.CameraType.Scriptable then
        Camera.CameraType = Enum.CameraType.Scriptable
    end
    local pad = padVector()
    if pad.Magnitude > 0 then
        local rate = Config.BASE_PAD_DEG_PER_SEC * S.sens * dt
        S.yaw = S.yaw - pad.X * rate
        local py = Config.INVERT_PAD_Y and -pad.Y or pad.Y
        S.pitch = math.clamp(S.pitch + py * rate, Config.MIN_PITCH, Config.MAX_PITCH)
    end
    local rot = CFrame.Angles(0, math.rad(S.yaw), 0) * CFrame.Angles(math.rad(S.pitch), 0, 0)
    local back = rot:VectorToWorldSpace(Vector3.new(0, 0, 1))
    local filter = {}
    for _, pl in ipairs(Players:GetPlayers()) do
        if pl.Character then filter[#filter + 1] = pl.Character end
    end
    camParams.FilterDescendantsInstances = filter
    local d = S.distance
    local hit = Workspace:Raycast(focus, back * S.distance, camParams)
    if hit then
        d = math.max((hit.Position - focus).Magnitude - Config.COLLISION_PADDING, Config.MIN_CAM_DIST)
    end
    setFade(char, d < Config.FADE_DIST)
    applyShiftLock()
    Camera.CFrame = CFrame.lookAt(focus + back * d, focus)
    if S.FOVEnabled then Camera.FieldOfView = S.FOVBoost end
end)

-- ============================================================
-- FFLAGS
-- ============================================================
local FFlags = {
    "DFIntTextureQualityOverride=0",
    "DFIntTextureCompositorActiveJobs=1",
    "DFFlagTextureQualityOverrideEnabled=TRUE",
    "DFIntNumberOfCoresToUseForTextureUpload=1",
    "DFIntMaxFrameBufferSize=4",
    "DFFlagDynamicTextureAtlasSize=0",
    "DFBoolTerrainMaterialTexturesEnabled=FALSE",
    "FIntRenderShadowIntensity=0",
    "FIntSkyboxResolution=32",
    "FIntViewportSkyboxResolution=32",
    "FIntTerrainArraySliceSize=1",
    "FIntRenderLocalLightUpdatesMax=1",
    "DFIntTaskSchedulerTargetFps=240",
    "FFlagDisablePostFx=TRUE",
    "FFlagDisableRealtimeShadows=TRUE",
    "FFlagDisableShadows=TRUE",
    "FFlagDisableFog=TRUE",
    "FFlagDisableSky=TRUE",
    "FFlagDisableAtmosphere=TRUE",
    "FFlagDisableBloom=TRUE",
    "FFlagDisableDepthOfField=TRUE",
    "FFlagDisableSunRays=TRUE",
    "FFlagDisableColorCorrection=TRUE",
    "FFlagDisablePostProcess=TRUE",
    "FFlagDisableDecals=TRUE",
    "FFlagDisableTextures=TRUE",
}

local function applyFFlags()
    if typeof(setfflag) ~= "function" then return 0 end
    local n = 0
    for _, f in ipairs(FFlags) do
        local ok = pcall(function()
            local k, v = f:match("^(.-)=(.*)$")
            if k and v then setfflag(k, v) end
        end)
        if ok then n = n + 1 end
    end
    return n
end

-- ============================================================
-- OLD TEXTURES / LIMPEZA
-- ============================================================
local BALL_NAMES = {
    ball=true, soccerball=true, football=true, bola=true,
    futbol=true, futebol=true, matchball=true, beachball=true, tps=true,
}
local function isBall(obj)
    if not obj then return false end
    return BALL_NAMES[(obj.Name or ""):lower()] == true
end
local function isUnderBall(obj)
    local p = obj.Parent
    while p do
        if isBall(p) then return true end
        p = p.Parent
    end
    return false
end

local FLOOR_COLOR = Color3.fromRGB(35, 130, 45)

local function applySceneCleanup()
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("Texture") or obj:IsA("Decal") or obj:IsA("SurfaceAppearance") then
            if not isUnderBall(obj) and obj.Name ~= "NeymarFieldTex" then
                pcall(function() obj:Destroy() end)
            end
        end
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ParticleEmitter") or obj:IsA("Smoke") or obj:IsA("Fire")
            or obj:IsA("Sparkles") or obj:IsA("Trail") or obj:IsA("Beam")
            or obj:IsA("Explosion") then
            if not isUnderBall(obj) then pcall(function() obj:Destroy() end) end
        end
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart") and not isUnderBall(obj) then
            local n = (obj.Name or ""):lower()
            if n:find("floor") or n:find("ground") or n:find("chao")
                or n:find("piso") or n:find("base") or n:find("tile")
                or n:find("arena") or n:find("field") or n:find("grass")
                or n:find("pitch") then
                pcall(function()
                    obj.Color = FLOOR_COLOR
                    obj.Material = Enum.Material.Grass
                    obj.Reflectance = 0
                    obj.CastShadow = false
                end)
            end
        end
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart") then pcall(function() obj.CastShadow = false end) end
    end
    Lighting.GlobalShadows = false
    Lighting.FogEnd = 1e6 ; Lighting.FogStart = 1e6
    Lighting.ShadowSoftness = 0 ; Lighting.Brightness = 2
    Lighting.EnvironmentDiffuseScale = 0
    Lighting.EnvironmentSpecularScale = 0
    Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
    Lighting.Ambient = Color3.fromRGB(255, 255, 255)
    for _, obj in ipairs(Lighting:GetChildren()) do
        if obj:IsA("Sky") or obj:IsA("Atmosphere") or obj:IsA("BlurEffect")
            or obj:IsA("SunRaysEffect") or obj:IsA("ColorCorrectionEffect")
            or obj:IsA("BloomEffect") or obj:IsA("DepthOfFieldEffect") then
            pcall(function() obj:Destroy() end)
        end
    end
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
end

-- ============================================================
-- RAYFIELD UI
-- ============================================================
local Window = Rayfield:CreateWindow({
    Name = "Nexus V5 | Pro",
    LoadingTitle = "Nexus V5 | Pro",
    LoadingSubtitle = "TPS Street Soccer + Neymar functions",
    ConfigurationSaving = { Enabled = false },
    KeySystem = false,
})

local HomeTab   = Window:CreateTab("Home", nil)
local CamTab    = Window:CreateTab("Sensi & Cam", nil)
local ReachTab  = Window:CreateTab("Reach", nil)
local ChuteTab  = Window:CreateTab("Chute", nil)
local HelpTab   = Window:CreateTab("Helpers", nil)
local VisualTab = Window:CreateTab("Visual", nil)
local AvatarTab = Window:CreateTab("Avatar", nil)
local FOVTab    = Window:CreateTab("FOV", nil)

-- ============================================================
-- HOME
-- ============================================================
HomeTab:CreateSection("Info")
HomeTab:CreateParagraph({
    Title = "Nexus V5 | Pro",
    Content = "TPS Street Soccer\n\nXbox D-pad:\n• Left = Reach ON/OFF\n• Right = Auto Follow ON/OFF\n• Up/Down = Reach Size (1-35)\n\nGamepad Select = Camera Toggle\nD-pad Up/Down (in-game) = Sensi"
})

-- ============================================================
-- SENSI & CAM
-- ============================================================
CamTab:CreateSection("Sensibilidade (toque/controle)")
CamTab:CreateToggle({
    Name = "Câmera customizada",
    CurrentValue = false,
    Callback = function(v)
        setCamEnabled(v)
        Rayfield:Notify({
            Title = v and "Câmera ON" or "Câmera OFF",
            Content = v and "Sensibilidade ativa" or "Câmera voltou ao normal",
            Duration = 2,
        })
    end,
})
CamTab:CreateSlider({
    Name = "Sensibilidade",
    Range = {0.2, 100}, Increment = 0.1, Suffix = "x",
    CurrentValue = 1.5,
    Callback = function(v) S.sens = v end,
})
CamTab:CreateSlider({
    Name = "Limite máximo",
    Range = {1, 1000}, Increment = 1, Suffix = "x",
    CurrentValue = 1000,
    Callback = function(v)
        S.maxSens = v
        S.sens = math.clamp(S.sens, 0.2, v)
    end,
})

CamTab:CreateSection("Shift Lock")
CamTab:CreateToggle({
    Name = "Shift Lock (círculo vazado)",
    CurrentValue = false,
    Callback = function(v)
        S.shiftLock = v
        updateShiftVisual()
    end,
})
CamTab:CreateSlider({
    Name = "Raio do círculo",
    Range = {8, 40}, Increment = 1, Suffix = "px",
    CurrentValue = 18,
    Callback = function(v)
        Config.SHIFT_LOCK_RADIUS = v
        updateShiftVisual()
    end,
})

-- ============================================================
-- REACH
-- ============================================================
ReachTab:CreateSection("Reach")
ReachTab:CreateToggle({
    Name = "Mostrar Visual (Transparente)",
    CurrentValue = false,
    Callback = function(v) S.Visual = v end,
})
ReachTab:CreateSlider({
    Name = "Tamanho do Reach",
    Range = {1, 35}, Increment = 1, CurrentValue = 3,
    Callback = function(v) S.ReachSize = v end,
})

ReachTab:CreateSection("Offset (Posição da caixa)")
ReachTab:CreateSlider({ Name = "Frente / Trás (Z)", Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetZ = v end })
ReachTab:CreateSlider({ Name = "Cima / Baixo (Y)",  Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetY = v end })
ReachTab:CreateSlider({ Name = "Lados (X)",          Range = {-35, 35}, Increment = 1, CurrentValue = 0, Callback = function(v) S.OffsetX = v end })

ReachTab:CreateSection("Anti-Ban")
ReachTab:CreateToggle({ Name = "Auto Desligar Reach (Parado)", CurrentValue = true, Callback = function(v) S.AutoDisableReach = v end })
ReachTab:CreateToggle({ Name = "Reach Safe (Distância)", CurrentValue = true, Callback = function(v) S.ReachSafe = v end })
ReachTab:CreateSlider({ Name = "Reach Safe Distância", Range = {10, 70}, Increment = 5, CurrentValue = 70, Callback = function(v) S.ReachSafeDist = v end })

ReachTab:CreateSection("Partes do Corpo")
ReachTab:CreateToggle({ Name = "Pé Esquerdo", Callback = function(v) S.FLeg = v end })
ReachTab:CreateToggle({ Name = "Pé Direito",  Callback = function(v) S.RLeg = v end })
ReachTab:CreateToggle({ Name = "Cabeça",      Callback = function(v) S.FHead = v end })
ReachTab:CreateToggle({ Name = "Peito",       Callback = function(v) S.FTorso = v end })

-- ============================================================
-- CHUTE
-- ============================================================
ChuteTab:CreateSection("Silent Aim")
ChuteTab:CreateToggle({
    Name = "Hook de Chute (Kick)",
    CurrentValue = false,
    Callback = function(v) S.SilentAim = v end,
})

ChuteTab:CreateSection("Auto Gol")
ChuteTab:CreateToggle({
    Name = "Auto Gol (Na Área)",
    CurrentValue = false,
    Callback = function(v) S.AutoGoal = v end,
})
ChuteTab:CreateSlider({
    Name = "Raio da Área",
    Range = {20, 200}, Increment = 5, CurrentValue = 65,
    Callback = function(v) S.AutoGoalRadius = v end,
})

-- ============================================================
-- HELPERS
-- ============================================================
HelpTab:CreateSection("Auto Follow")
HelpTab:CreateToggle({
    Name = "Seguir a bola",
    CurrentValue = false,
    Callback = function(v) S.AutoFollow = v end,
})
HelpTab:CreateDropdown({
    Name = "Porcentagem de Seguimento",
    Options = {"15%","25%","35%","45%","55%","65%","75%","85%","95%","100%"},
    CurrentOption = {"100%"},
    MultipleOptions = false,
    Callback = function(opt)
        local val = tonumber(opt[1]:gsub("%%", ""))
        if val then S.FollowPercent = val end
    end,
})
HelpTab:CreateSlider({
    Name = "WalkSpeed (manual)",
    Range = {16, 60}, Increment = 1, CurrentValue = 23,
    Callback = function(v) S.WalkSpeed = v end,
})

HelpTab:CreateSection("FlyToBall")
HelpTab:CreateToggle({
    Name = "Personagem voa pra bola",
    CurrentValue = false,
    Callback = function(v) S.FlyToBall = v end,
})
HelpTab:CreateSlider({
    Name = "FlySpeed",
    Range = {10, 200}, Increment = 5, CurrentValue = 50,
    Callback = function(v) S.FlySpeed = v end,
})

HelpTab:CreateSection("Disfarce / Panic")
HelpTab:CreateToggle({
    Name = "Modo Disfarce (desliga tudo)",
    CurrentValue = false,
    Callback = function(v)
        S.Disfarce = v
        if v then
            vLegL.Transparency = 1 ; vLegR.Transparency = 1
            vHead.Transparency = 1 ; vTorso.Transparency = 1
        end
    end,
})

-- ============================================================
-- VISUAL
-- ============================================================
VisualTab:CreateSection("Campo")
VisualTab:CreateToggle({
    Name = "Textura no Chão (Grama)",
    CurrentValue = false,
    Callback = function(v) toggleFieldTexture(v) end,
})

VisualTab:CreateSection("Old Textures / FFlags")
VisualTab:CreateToggle({
    Name = "Old Textures (Massinha)",
    CurrentValue = false,
    Callback = function(v)
        S.Massinha = v
        if v then
            local n = applyFFlags()
            applySceneCleanup()
            Rayfield:Notify({
                Title = "Massinha ON",
                Content = string.format("FFlags aplicadas: %d", n),
                Duration = 3,
            })
        else
            Rayfield:Notify({
                Title = "Massinha OFF",
                Content = "Texturas originais voltam ao reentrar",
                Duration = 3,
            })
        end
    end,
})

VisualTab:CreateSection("Bola")
VisualTab:CreateDropdown({
    Name = "Mudar Forma da Bola",
    Options = {"Ball", "Block", "Cylinder", "Wedge"},
    CurrentOption = {"Ball"},
    MultipleOptions = false,
    Callback = function(opt) S.BallShape = opt[1] end,
})

-- ============================================================
-- AVATAR
-- ============================================================
AvatarTab:CreateSection("Steal Avatar")
AvatarTab:CreateInput({
    Name = "Username",
    PlaceholderText = "Digite o username",
    RemoveTextAfterFocusLost = false,
    Callback = function(txt) S.AvatarTarget = txt end,
})
AvatarTab:CreateButton({
    Name = "Steal Avatar",
    Callback = function()
        if S.AvatarTarget ~= "" then stealAvatar(S.AvatarTarget) end
    end,
})

-- ============================================================
-- FOV
-- ============================================================
FOVTab:CreateToggle({
    Name = "FOV Boost",
    CurrentValue = false,
    Callback = function(v)
        S.FOVEnabled = v
        if not v then Camera.FieldOfView = 70 end
    end,
})
FOVTab:CreateSlider({
    Name = "FOV",
    Range = {40, 120}, Increment = 1, CurrentValue = 70,
    Callback = function(v)
        S.FOVBoost = v
        if S.FOVEnabled then Camera.FieldOfView = v end
    end,
})

-- ============================================================
-- GAMEPAD: Select toggle cam
-- ============================================================
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Config.PAD_TOGGLE_KEY then
        setCamEnabled(not S.camEnabled)
        Rayfield:Notify({
            Title = S.camEnabled and "Câmera ON" or "Câmera OFF",
            Content = "Toggle via controle",
            Duration = 2,
        })
    end
end)

print("[Nexus V5 | Pro] carregado — Neymar Hub + TouchSens + FFlags + Shift Lock.")
    
