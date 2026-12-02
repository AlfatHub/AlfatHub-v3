--[[ ALFAT HUB v3 | Smooth Fly, Noclip, Inf Jump, Auto Aim, ESP, X-Ray | Rayfield | Mobile ]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local function getCam() return Workspace.CurrentCamera end

local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

local Window = Rayfield:CreateWindow({
    Name = "Alfat Hub",
    LoadingTitle = "Alfat Hub",
    LoadingSubtitle = "v3",
    ConfigurationSaving = { Enabled = false },
    KeySystem = false,
})

local MoveTab = Window:CreateTab("Movement", 4483362458)
local CombatTab = Window:CreateTab("Combat", 4483362458)
local VisualTab = Window:CreateTab("Visuals", 4483362458)

-- ===== HELPER =====
local function safeParent(obj)
    local ok = pcall(function()
        obj.Parent = (gethui and gethui()) or game:GetService("CoreGui")
    end)
    if not ok or not obj.Parent then
        obj.Parent = player:WaitForChild("PlayerGui")
    end
end

local function getChar()
    local char = player.Character
    if not char then return end
    return char, char:FindFirstChild("HumanoidRootPart"), char:FindFirstChildOfClass("Humanoid")
end

-- ===== STATE =====
local flyEnabled = false
local flySpeed = 60
local flySmooth = 6
local upHeld, downHeld = false, false
local flyVel = Vector3.new(0, 0, 0)
local bv, bg, flyConn, noclipConn, jumpConn

local aimEnabled = false
local aimFov = 150
local aimSmooth = 0.25
local aimPart = "Head"
local aimTeamCheck = true
local aimWallCheck = true

local espEnabled = false
local espTeamCheck = false
local xrayEnabled = false

-- ===== GUI TOMBOL FLY =====
local flyGui = Instance.new("ScreenGui")
flyGui.Name = "AlfatHubFly"
flyGui.ResetOnSpawn = false
flyGui.Enabled = false
safeParent(flyGui)

local function makeButton(text, pos, onState)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 70, 0, 70)
    b.Position = pos
    b.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    b.BackgroundTransparency = 0.25
    b.Text = text
    b.TextScaled = true
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.Parent = flyGui
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(1, 0)
    c.Parent = b
    b.MouseButton1Down:Connect(function() onState(true) end)
    b.MouseButton1Up:Connect(function() onState(false) end)
    b.MouseLeave:Connect(function() onState(false) end)
    return b
end

makeButton("UP", UDim2.new(1, -90, 0.5, -80), function(s) upHeld = s end)
makeButton("DOWN", UDim2.new(1, -90, 0.5, 5), function(s) downHeld = s end)

-- ===== GUI FOV CIRCLE =====
local fovGui = Instance.new("ScreenGui")
fovGui.Name = "AlfatHubFov"
fovGui.ResetOnSpawn = false
fovGui.IgnoreGuiInset = true
fovGui.Enabled = false
safeParent(fovGui)

local fovCircle = Instance.new("Frame")
fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
fovCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
fovCircle.Size = UDim2.new(0, aimFov * 2, 0, aimFov * 2)
fovCircle.BackgroundTransparency = 1
fovCircle.Parent = fovGui
local fovCorner = Instance.new("UICorner")
fovCorner.CornerRadius = UDim.new(1, 0)
fovCorner.Parent = fovCircle
local fovStroke = Instance.new("UIStroke")
fovStroke.Color = Color3.fromRGB(255, 255, 255)
fovStroke.Thickness = 1.5
fovStroke.Parent = fovCircle

-- ===== FLY (SMOOTH) =====
local function stopFly()
    flyEnabled = false
    upHeld, downHeld = false, false
    flyVel = Vector3.new(0, 0, 0)
    flyGui.Enabled = false
    if flyConn then flyConn:Disconnect() flyConn = nil end
    if bv then bv:Destroy() bv = nil end
    if bg then bg:Destroy() bg = nil end
    local _, _, hum = getChar()
    if hum then hum.PlatformStand = false end
end

local function startFly()
    local _, hrp, hum = getChar()
    if not hrp or not hum then return end
    if flyConn then stopFly() end

    flyEnabled = true
    flyGui.Enabled = true
    flyVel = Vector3.new(0, 0, 0)
    hum.PlatformStand = true

    bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
    bv.Velocity = Vector3.new(0, 0, 0)
    bv.Parent = hrp

    bg = Instance.new("BodyGyro")
    bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    bg.P = 9e4
    bg.CFrame = hrp.CFrame
    bg.Parent = hrp

    flyConn = RunService.RenderStepped:Connect(function(dt)
        local _, root, humanoid = getChar()
        if not root or not humanoid or not bv or not bg then return end

        local cam = getCam().CFrame
        local move = cam:VectorToObjectSpace(humanoid.MoveDirection)
        local dir = (cam.LookVector * -move.Z) + (cam.RightVector * move.X)

        if upHeld then dir = dir + Vector3.new(0, 1, 0) end
        if downHeld then dir = dir - Vector3.new(0, 1, 0) end

        local target = Vector3.new(0, 0, 0)
        if dir.Magnitude > 0 then
            target = dir.Unit * flySpeed
        end

        -- gerakan halus (akselerasi & deselerasi)
        flyVel = flyVel:Lerp(target, math.clamp(dt * flySmooth, 0, 1))
        bv.Velocity = flyVel

        -- rotasi badan halus ngikutin kamera
        bg.CFrame = bg.CFrame:Lerp(cam, math.clamp(dt * 10, 0, 1))
    end)
end

-- ===== NOCLIP =====
local function setNoclip(state)
    if noclipConn then noclipConn:Disconnect() noclipConn = nil end
    if state then
        noclipConn = RunService.Stepped:Connect(function()
            local char = player.Character
            if not char then return end
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end)
    end
end

-- ===== INFINITE JUMP =====
local function setInfJump(state)
    if jumpConn then jumpConn:Disconnect() jumpConn = nil end
    if state then
        jumpConn = UserInputService.JumpRequest:Connect(function()
            local _, _, hum = getChar()
            if hum then
                hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    end
end

-- ===== AUTO AIM =====
local function getAimTarget()
    local cam = getCam()
    local center = cam.ViewportSize / 2
    local best, bestDist = nil, aimFov

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { player.Character }

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= player and p.Character then
            local skip = false
            if aimTeamCheck and p.Team ~= nil and p.Team == player.Team then skip = true end

            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            local part = p.Character:FindFirstChild(aimPart) or p.Character:FindFirstChild("HumanoidRootPart")

            if not skip and hum and hum.Health > 0 and part then
                local pos, onScreen = cam:WorldToViewportPoint(part.Position)
                if onScreen then
                    local d = (Vector2.new(pos.X, pos.Y) - center).Magnitude
                    if d < bestDist then
                        local visible = true
                        if aimWallCheck then
                            local hit = Workspace:Raycast(cam.CFrame.Position, part.Position - cam.CFrame.Position, params)
                            if hit and not hit.Instance:IsDescendantOf(p.Character) then
                                visible = false
                            end
                        end
                        if visible then
                            best, bestDist = part, d
                        end
                    end
                end
            end
        end
    end
    return best
end

RunService.RenderStepped:Connect(function()
    if not aimEnabled then return end
    local target = getAimTarget()
    if target then
        local cam = getCam()
        local goal = CFrame.new(cam.CFrame.Position, target.Position)
        cam.CFrame = cam.CFrame:Lerp(goal, aimSmooth)
    end
end)

-- ===== ESP (WALLHACK) =====
local espFolder = Instance.new("Folder")
espFolder.Name = "AlfatESP"
safeParent(espFolder)

local espObjs = {}

local function removeESP(p)
    if espObjs[p] then
        if espObjs[p].hl then espObjs[p].hl:Destroy() end
        if espObjs[p].bb then espObjs[p].bb:Destroy() end
        espObjs[p] = nil
    end
end

local function addESP(p)
    removeESP(p)
    if p == player then return end
    local char = p.Character
    if not char then return end
    local head = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
    if not head then return end

    local isTeam = espTeamCheck and p.Team ~= nil and p.Team == player.Team
    if isTeam then return end

    local hl = Instance.new("Highlight")
    hl.Adornee = char
    hl.FillColor = Color3.fromRGB(255, 60, 60)
    hl.FillTransparency = 0.5
    hl.OutlineColor = Color3.fromRGB(255, 255, 255)
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    hl.Parent = espFolder

    local bb = Instance.new("BillboardGui")
    bb.Adornee = head
    bb.Size = UDim2.new(0, 140, 0, 30)
    bb.StudsOffset = Vector3.new(0, 2.5, 0)
    bb.AlwaysOnTop = true
    bb.Parent = espFolder

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.new(1, 1, 1)
    label.TextStrokeTransparency = 0
    label.Font = Enum.Font.GothamBold
    label.TextScaled = true
    label.Text = p.DisplayName
    label.Parent = bb

    espObjs[p] = { hl = hl, bb = bb, label = label }
end

local function refreshESP()
    for p, _ in pairs(espObjs) do removeESP(p) end
    if not espEnabled then return end
    for _, p in ipairs(Players:GetPlayers()) do
        addESP(p)
    end
end

local function hookPlayer(p)
    p.CharacterAdded:Connect(function()
        if espEnabled then
            task.wait(0.5)
            addESP(p)
        end
    end)
end

for _, p in ipairs(Players:GetPlayers()) do hookPlayer(p) end
Players.PlayerAdded:Connect(hookPlayer)
Players.PlayerRemoving:Connect(removeESP)

-- update teks nama + jarak
task.spawn(function()
    while true do
        task.wait(0.25)
        if espEnabled then
            local _, myRoot = getChar()
            for p, o in pairs(espObjs) do
                local char = p.Character
                local root = char and char:FindFirstChild("HumanoidRootPart")
                if o.label and root and myRoot then
                    local dist = math.floor((root.Position - myRoot.Position).Magnitude)
                    o.label.Text = p.DisplayName .. " [" .. dist .. "m]"
                end
            end
        end
    end
end)

-- ===== X-RAY (MAP TRANSPARAN) =====
local function setXray(state)
    xrayEnabled = state
    for _, part in ipairs(Workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            local inChar = false
            for _, p in ipairs(Players:GetPlayers()) do
                if p.Character and part:IsDescendantOf(p.Character) then
                    inChar = true
                    break
                end
            end
            if not inChar then
                if state and part.Transparency < 1 then
                    part.LocalTransparencyModifier = 0.7
                elseif not state then
                    part.LocalTransparencyModifier = 0
                end
            end
        end
    end
end

-- ===== UI: MOVEMENT =====
MoveTab:CreateToggle({
    Name = "Fly",
    CurrentValue = false,
    Flag = "AlfatFly",
    Callback = function(v)
        if v then startFly() else stopFly() end
    end,
})

MoveTab:CreateSlider({
    Name = "Fly Speed",
    Range = {10, 300},
    Increment = 5,
    Suffix = " speed",
    CurrentValue = 60,
    Flag = "AlfatFlySpeed",
    Callback = function(v) flySpeed = v end,
})

MoveTab:CreateSlider({
    Name = "Fly Smoothness (kecil = licin, besar = responsif)",
    Range = {1, 20},
    Increment = 1,
    Suffix = "",
    CurrentValue = 6,
    Flag = "AlfatFlySmooth",
    Callback = function(v) flySmooth = v end,
})

MoveTab:CreateToggle({
    Name = "Noclip",
    CurrentValue = false,
    Flag = "AlfatNoclip",
    Callback = function(v) setNoclip(v) end,
})

MoveTab:CreateToggle({
    Name = "Infinite Jump",
    CurrentValue = false,
    Flag = "AlfatInfJump",
    Callback = function(v) setInfJump(v) end,
})

-- ===== UI: COMBAT =====
CombatTab:CreateToggle({
    Name = "Auto Aim",
    CurrentValue = false,
    Flag = "AlfatAim",
    Callback = function(v)
        aimEnabled = v
        fovGui.Enabled = v
    end,
})

CombatTab:CreateDropdown({
    Name = "Target Bagian",
    Options = {"Head", "HumanoidRootPart"},
    CurrentOption = {"Head"},
    MultipleOptions = false,
    Flag = "AlfatAimPart",
    Callback = function(opt)
        aimPart = (type(opt) == "table" and opt[1]) or opt
    end,
})

CombatTab:CreateSlider({
    Name = "Aim FOV",
    Range = {50, 400},
    Increment = 10,
    Suffix = " px",
    CurrentValue = 150,
    Flag = "AlfatAimFov",
    Callback = function(v)
        aimFov = v
        fovCircle.Size = UDim2.new(0, v * 2, 0, v * 2)
    end,
})

CombatTab:CreateSlider({
    Name = "Aim Smoothness (kecil = halus)",
    Range = {5, 100},
    Increment = 5,
    Suffix = "%",
    CurrentValue = 25,
    Flag = "AlfatAimSmooth",
    Callback = function(v) aimSmooth = v / 100 end,
})

CombatTab:CreateToggle({
    Name = "Team Check",
    CurrentValue = true,
    Flag = "AlfatAimTeam",
    Callback = function(v) aimTeamCheck = v end,
})

CombatTab:CreateToggle({
    Name = "Wall Check (gak aim tembus tembok)",
    CurrentValue = true,
    Flag = "AlfatAimWall",
    Callback = function(v) aimWallCheck = v end,
})

-- ===== UI: VISUALS =====
VisualTab:CreateToggle({
    Name = "ESP (liat pemain tembus tembok)",
    CurrentValue = false,
    Flag = "AlfatESP",
    Callback = function(v)
        espEnabled = v
        refreshESP()
    end,
})

VisualTab:CreateToggle({
    Name = "ESP Team Check (sembunyiin satu tim)",
    CurrentValue = false,
    Flag = "AlfatESPTeam",
    Callback = function(v)
        espTeamCheck = v
        refreshESP()
    end,
})

VisualTab:CreateToggle({
    Name = "X-Ray Map (tembok transparan)",
    CurrentValue = false,
    Flag = "AlfatXray",
    Callback = function(v) setXray(v) end,
})

-- ===== RESPAWN =====
player.CharacterAdded:Connect(function()
    task.wait(1)
    if flyEnabled then startFly() end
    if xrayEnabled then setXray(true) end
end)

Rayfield:Notify({
    Title = "Alfat Hub v3",
    Content = "Loaded! Fly, Aim, ESP siap",
    Duration = 4,
})
