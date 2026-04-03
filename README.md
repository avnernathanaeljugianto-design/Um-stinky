-- ============================================
--     INFECTION SMILE SCRIPT
--     Compatible: Delta Executor (Mobile)
--     Made for: Avner
-- ============================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LP = Players.LocalPlayer
local Mouse = LP:GetMouse()

-- ============================================
-- GUI SETUP
-- ============================================

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "InfectionSmileHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = LP.PlayerGui

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 320, 0, 420)
MainFrame.Position = UDim2.new(0.5, -160, 0.5, -210)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

-- Corner
local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 12)
Corner.Parent = MainFrame

-- Border Stroke
local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(255, 80, 120)
Stroke.Thickness = 1.5
Stroke.Parent = MainFrame

-- Title Bar
local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 50)
TitleBar.BackgroundColor3 = Color3.fromRGB(255, 60, 100)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 12)
TitleCorner.Parent = TitleBar

-- Fix bottom corners of title
local TitleFix = Instance.new("Frame")
TitleFix.Size = UDim2.new(1, 0, 0.5, 0)
TitleFix.Position = UDim2.new(0, 0, 0.5, 0)
TitleFix.BackgroundColor3 = Color3.fromRGB(255, 60, 100)
TitleFix.BorderSizePixel = 0
TitleFix.Parent = TitleBar

-- Title Label
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Text = "😊 Infection Smile Hub"
TitleLabel.Size = UDim2.new(1, -60, 1, 0)
TitleLabel.Position = UDim2.new(0, 15, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 16
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Parent = TitleBar

-- Close Button
local CloseBtn = Instance.new("TextButton")
CloseBtn.Text = "✕"
CloseBtn.Size = UDim2.new(0, 35, 0, 35)
CloseBtn.Position = UDim2.new(1, -42, 0.5, -17)
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 40, 70)
CloseBtn.BorderSizePixel = 0
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 14
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = TitleBar

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseBtn

-- Minimize Button
local MinBtn = Instance.new("TextButton")
MinBtn.Text = "—"
MinBtn.Size = UDim2.new(0, 35, 0, 35)
MinBtn.Position = UDim2.new(1, -82, 0.5, -17)
MinBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 80)
MinBtn.BorderSizePixel = 0
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.TextSize = 14
MinBtn.Font = Enum.Font.GothamBold
MinBtn.Parent = TitleBar

local MinCorner = Instance.new("UICorner")
MinCorner.CornerRadius = UDim.new(0, 8)
MinCorner.Parent = MinBtn

-- Content Frame
local ContentFrame = Instance.new("ScrollingFrame")
ContentFrame.Name = "Content"
ContentFrame.Size = UDim2.new(1, -20, 1, -65)
ContentFrame.Position = UDim2.new(0, 10, 0, 58)
ContentFrame.BackgroundTransparency = 1
ContentFrame.BorderSizePixel = 0
ContentFrame.ScrollBarThickness = 3
ContentFrame.ScrollBarImageColor3 = Color3.fromRGB(255, 80, 120)
ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 1400)
ContentFrame.Parent = MainFrame

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 8)
ListLayout.Parent = ContentFrame

-- ============================================
-- HELPER FUNCTIONS
-- ============================================

local function CreateToggle(name, parent, callback)
    local Container = Instance.new("Frame")
    Container.Size = UDim2.new(1, 0, 0, 44)
    Container.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    Container.BorderSizePixel = 0
    Container.Parent = parent

    local CCorner = Instance.new("UICorner")
    CCorner.CornerRadius = UDim.new(0, 8)
    CCorner.Parent = Container

    local Label = Instance.new("TextLabel")
    Label.Text = name
    Label.Size = UDim2.new(1, -70, 1, 0)
    Label.Position = UDim2.new(0, 12, 0, 0)
    Label.BackgroundTransparency = 1
    Label.TextColor3 = Color3.fromRGB(220, 220, 230)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Container

    local Toggle = Instance.new("Frame")
    Toggle.Size = UDim2.new(0, 46, 0, 24)
    Toggle.Position = UDim2.new(1, -56, 0.5, -12)
    Toggle.BackgroundColor3 = Color3.fromRGB(60, 60, 75)
    Toggle.BorderSizePixel = 0
    Toggle.Parent = Container

    local TCorner = Instance.new("UICorner")
    TCorner.CornerRadius = UDim.new(1, 0)
    TCorner.Parent = Toggle

    local Ball = Instance.new("Frame")
    Ball.Size = UDim2.new(0, 18, 0, 18)
    Ball.Position = UDim2.new(0, 3, 0.5, -9)
    Ball.BackgroundColor3 = Color3.fromRGB(150, 150, 160)
    Ball.BorderSizePixel = 0
    Ball.Parent = Toggle

    local BCorner = Instance.new("UICorner")
    BCorner.CornerRadius = UDim.new(1, 0)
    BCorner.Parent = Ball

    local State = false

    local function Tween(obj, props, t)
        TweenService:Create(obj, TweenInfo.new(t or 0.2), props):Play()
    end

    local ClickBtn = Instance.new("TextButton")
    ClickBtn.Size = UDim2.new(1, 0, 1, 0)
    ClickBtn.BackgroundTransparency = 1
    ClickBtn.Text = ""
    ClickBtn.Parent = Container

    ClickBtn.MouseButton1Click:Connect(function()
        State = not State
        if State then
            Tween(Toggle, {BackgroundColor3 = Color3.fromRGB(255, 60, 100)})
            Tween(Ball, {Position = UDim2.new(0, 25, 0.5, -9), BackgroundColor3 = Color3.fromRGB(255, 255, 255)})
        else
            Tween(Toggle, {BackgroundColor3 = Color3.fromRGB(60, 60, 75)})
            Tween(Ball, {Position = UDim2.new(0, 3, 0.5, -9), BackgroundColor3 = Color3.fromRGB(150, 150, 160)})
        end
        callback(State)
    end)

    return Container
end

local function CreateSlider(name, parent, min, max, default, callback)
    local Container = Instance.new("Frame")
    Container.Size = UDim2.new(1, 0, 0, 58)
    Container.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    Container.BorderSizePixel = 0
    Container.Parent = parent

    local CCorner = Instance.new("UICorner")
    CCorner.CornerRadius = UDim.new(0, 8)
    CCorner.Parent = Container

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -12, 0, 22)
    Label.Position = UDim2.new(0, 12, 0, 4)
    Label.BackgroundTransparency = 1
    Label.TextColor3 = Color3.fromRGB(220, 220, 230)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Container

    local ValLabel = Instance.new("TextLabel")
    ValLabel.Size = UDim2.new(0, 50, 0, 22)
    ValLabel.Position = UDim2.new(1, -62, 0, 4)
    ValLabel.BackgroundTransparency = 1
    ValLabel.TextColor3 = Color3.fromRGB(255, 80, 120)
    ValLabel.TextSize = 13
    ValLabel.Font = Enum.Font.GothamBold
    ValLabel.TextXAlignment = Enum.TextXAlignment.Right
    ValLabel.Parent = Container

    local Track = Instance.new("Frame")
    Track.Size = UDim2.new(1, -24, 0, 6)
    Track.Position = UDim2.new(0, 12, 0, 34)
    Track.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
    Track.BorderSizePixel = 0
    Track.Parent = Container

    local TCorner = Instance.new("UICorner")
    TCorner.CornerRadius = UDim.new(1, 0)
    TCorner.Parent = Track

    local Fill = Instance.new("Frame")
    Fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    Fill.BackgroundColor3 = Color3.fromRGB(255, 60, 100)
    Fill.BorderSizePixel = 0
    Fill.Parent = Track

    local FCorner = Instance.new("UICorner")
    FCorner.CornerRadius = UDim.new(1, 0)
    FCorner.Parent = Fill

    local Value = default
    Label.Text = name
    ValLabel.Text = tostring(default)

    local Dragging = false
    local DragBtn = Instance.new("TextButton")
    DragBtn.Size = UDim2.new(1, 0, 0, 20)
    DragBtn.Position = UDim2.new(0, 0, 0, 26)
    DragBtn.BackgroundTransparency = 1
    DragBtn.Text = ""
    DragBtn.Parent = Container

    DragBtn.MouseButton1Down:Connect(function()
        Dragging = true
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            Dragging = false
        end
    end)

    RunService.RenderStepped:Connect(function()
        if Dragging then
            local Pos = UserInputService:GetMouseLocation()
            local TrackPos = Track.AbsolutePosition
            local TrackSize = Track.AbsoluteSize
            local Relative = math.clamp((Pos.X - TrackPos.X) / TrackSize.X, 0, 1)
            Value = math.floor(min + (max - min) * Relative)
            Fill.Size = UDim2.new(Relative, 0, 1, 0)
            ValLabel.Text = tostring(Value)
            callback(Value)
        end
    end)

    return Container
end

local function CreateSection(title, parent)
    local Sec = Instance.new("TextLabel")
    Sec.Text = "── " .. title .. " ──"
    Sec.Size = UDim2.new(1, 0, 0, 24)
    Sec.BackgroundTransparency = 1
    Sec.TextColor3 = Color3.fromRGB(255, 80, 120)
    Sec.TextSize = 11
    Sec.Font = Enum.Font.GothamBold
    Sec.Parent = parent
    return Sec
end

local function CreateButton(name, parent, callback)
    local Btn = Instance.new("TextButton")
    Btn.Text = name
    Btn.Size = UDim2.new(1, 0, 0, 38)
    Btn.BackgroundColor3 = Color3.fromRGB(255, 60, 100)
    Btn.BorderSizePixel = 0
    Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    Btn.TextSize = 13
    Btn.Font = Enum.Font.GothamBold
    Btn.Parent = parent

    local BCorner = Instance.new("UICorner")
    BCorner.CornerRadius = UDim.new(0, 8)
    BCorner.Parent = Btn

    Btn.MouseButton1Click:Connect(function()
        TweenService:Create(Btn, TweenInfo.new(0.1), {BackgroundColor3 = Color3.fromRGB(200, 40, 70)}):Play()
        task.delay(0.15, function()
            TweenService:Create(Btn, TweenInfo.new(0.1), {BackgroundColor3 = Color3.fromRGB(255, 60, 100)}):Play()
        end)
        callback()
    end)

    return Btn
end

-- ============================================
-- FEATURE VARIABLES
-- ============================================

local Features = {
    Speed = false,
    JumpPower = false,
    Noclip = false,
    AntiInfect = false,
    ESP = false,
    AutoCollect = false,
    InfMode = false,
    HitboxExpand = false,
    SmileAura = false,
    Fly = false,
    InfiniteJump = false,
    AntiAFK = false,
    GodMode = false,
    SpinBot = false,
    BunnyHop = false,
    Fling = false,
    AutoRespawn = false,
    FullBright = false,
    AntiRagdoll = false,
    SilentAim = false,
}

local SpeedValue = 30
local JumpValue = 60
local HitboxSize = 5
local FlySpeed = 40
local CharSizeVal = 1
local FlingForce = 500
local ESPConnections = {}
local AutoCollectLoop = nil
local FlyConn = nil
local FlyBody = nil

-- ============================================
-- BUILD UI
-- ============================================

CreateSection("⚡ MOVEMENT", ContentFrame)

CreateSlider("Walk Speed", ContentFrame, 16, 150, 30, function(v)
    SpeedValue = v
    if Features.Speed then
        local char = LP.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed = v end
        end
    end
end)

CreateSlider("Jump Power", ContentFrame, 50, 300, 60, function(v)
    JumpValue = v
    if Features.JumpPower then
        local char = LP.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then hum.JumpPower = v end
        end
    end
end)

CreateToggle("Speed Hack", ContentFrame, function(state)
    Features.Speed = state
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = state and SpeedValue or 16
        end
    end
end)

CreateToggle("Jump Hack", ContentFrame, function(state)
    Features.JumpPower = state
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.JumpPower = state and JumpValue or 50
        end
    end
end)

CreateToggle("Noclip", ContentFrame, function(state)
    Features.Noclip = state
end)

CreateSection("🛡️ SURVIVAL", ContentFrame)

CreateToggle("Anti Infect (Invisible)", ContentFrame, function(state)
    Features.AntiInfect = state
    local char = LP.Character
    if char then
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.LocalTransparencyModifier = state and 1 or 0
                if part.Name == "HumanoidRootPart" then
                    part.CanCollide = not state
                end
            end
        end
    end
end)

CreateToggle("Auto Collect Items", ContentFrame, function(state)
    Features.AutoCollect = state
    if state then
        AutoCollectLoop = RunService.Heartbeat:Connect(function()
            local char = LP.Character
            if not char then return end
            local root = char:FindFirstChild("HumanoidRootPart")
            if not root then return end
            for _, obj in pairs(workspace:GetDescendants()) do
                if obj:IsA("BasePart") or obj:IsA("Model") then
                    local name = obj.Name:lower()
                    if name:find("coin") or name:find("item") or name:find("collect") or name:find("gem") or name:find("star") then
                        local pos = obj:IsA("Model") and (obj.PrimaryPart and obj.PrimaryPart.Position) or obj.Position
                        if pos and (root.Position - pos).Magnitude < 40 then
                            local fakePart = Instance.new("Part")
                            fakePart.CFrame = CFrame.new(pos)
                            fakePart.Parent = workspace
                            local tween = TweenService:Create(fakePart, TweenInfo.new(0.1), {CFrame = root.CFrame})
                            tween:Play()
                            task.delay(0.1, function() fakePart:Destroy() end)
                            pcall(function()
                                local args = {obj}
                                game:GetService("ReplicatedStorage").RemoteEvents.CollectItem:FireServer(table.unpack(args))
                            end)
                        end
                    end
                end
            end
        end)
    else
        if AutoCollectLoop then
            AutoCollectLoop:Disconnect()
            AutoCollectLoop = nil
        end
    end
end)

CreateSection("👁️ ESP", ContentFrame)

CreateToggle("Player ESP", ContentFrame, function(state)
    Features.ESP = state
    if not state then
        for _, conn in pairs(ESPConnections) do
            pcall(function() conn:Disconnect() end)
        end
        ESPConnections = {}
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                for _, obj in pairs(plr.Character:GetDescendants()) do
                    if obj.Name == "ESP_BillBoard" then
                        obj:Destroy()
                    end
                end
            end
        end
        return
    end

    local function AddESP(plr)
        if plr == LP then return end
        RunService.RenderStepped:Connect(function()
            if not Features.ESP then return end
            local char = plr.Character
            if not char then return end
            local root = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChildOfClass("Humanoid")
            if not root or not hum then return end
            local bb = root:FindFirstChild("ESP_BillBoard")
            if not bb then
                bb = Instance.new("BillboardGui")
                bb.Name = "ESP_BillBoard"
                bb.Size = UDim2.new(0, 120, 0, 50)
                bb.StudsOffset = Vector3.new(0, 3, 0)
                bb.AlwaysOnTop = true
                bb.Parent = root
                local lbl = Instance.new("TextLabel")
                lbl.Name = "ESP_Label"
                lbl.Size = UDim2.new(1, 0, 1, 0)
                lbl.BackgroundTransparency = 1
                lbl.Font = Enum.Font.GothamBold
                lbl.TextSize = 13
                lbl.TextStrokeTransparency = 0
                lbl.TextStrokeColor3 = Color3.fromRGB(0,0,0)
                lbl.Parent = bb
            end
            local lbl = bb:FindFirstChild("ESP_Label")
            if lbl then
                local dist = math.floor((LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") and (LP.Character.HumanoidRootPart.Position - root.Position).Magnitude) or 0)
                lbl.Text = "😊 " .. plr.Name .. "\n" .. math.floor(hum.Health) .. "❤ | " .. dist .. "m"
                lbl.TextColor3 = hum.Health > 50 and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 80, 80)
            end
        end)
    end

    for _, plr in pairs(Players:GetPlayers()) do AddESP(plr) end
    Players.PlayerAdded:Connect(AddESP)
end)

CreateSection("🗡️ WEAPON HITBOX / SMILE AURA", ContentFrame)

CreateSlider("Hitbox Size (Studs)", ContentFrame, 1, 20, 5, function(v)
    HitboxSize = v
end)

CreateToggle("Weapon Hitbox Expander", ContentFrame, function(state)
    Features.HitboxExpand = state
end)

CreateToggle("Smile Aura (Semua Arah)", ContentFrame, function(state)
    Features.SmileAura = state
end)

CreateButton("Preview Hitbox (Visualize)", ContentFrame, function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local vis = Instance.new("Part")
    vis.Name = "HitboxPreview"
    vis.Size = Vector3.new(HitboxSize * 2, HitboxSize * 2, HitboxSize * 2)
    vis.CFrame = root.CFrame
    vis.Anchored = false
    vis.CanCollide = false
    vis.Transparency = 0.7
    vis.BrickColor = BrickColor.new("Bright red")
    vis.Shape = Enum.PartType.Ball
    vis.Parent = workspace
    local weld = Instance.new("WeldConstraint")
    weld.Part0 = root
    weld.Part1 = vis
    weld.Parent = vis
    game:GetService("Debris"):AddItem(vis, 3)
end)

CreateSection("🦅 FLY", ContentFrame)

CreateSlider("Fly Speed", ContentFrame, 10, 200, 40, function(v)
    FlySpeed = v
end)

CreateToggle("Fly", ContentFrame, function(state)
    Features.Fly = state
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not root or not hum then return end

    if state then
        hum.PlatformStand = true
        FlyBody = Instance.new("BodyVelocity")
        FlyBody.Velocity = Vector3.new(0, 0, 0)
        FlyBody.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        FlyBody.Parent = root

        local BodyGyro = Instance.new("BodyGyro")
        BodyGyro.Name = "FlyGyro"
        BodyGyro.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
        BodyGyro.P = 1e4
        BodyGyro.Parent = root

        FlyConn = RunService.RenderStepped:Connect(function()
            if not Features.Fly then return end
            local cam = workspace.CurrentCamera
            local dir = Vector3.new(0, 0, 0)
            local cf = cam.CFrame
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + cf.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - cf.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - cf.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + cf.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then dir = dir - Vector3.new(0,1,0) end
            -- Touch support
            if FlyBody then
                FlyBody.Velocity = dir.Magnitude > 0 and (dir.Unit * FlySpeed) or Vector3.new(0, 0, 0)
            end
            if root:FindFirstChild("FlyGyro") then
                root.FlyGyro.CFrame = cf
            end
        end)
    else
        if FlyConn then FlyConn:Disconnect() FlyConn = nil end
        if FlyBody then FlyBody:Destroy() FlyBody = nil end
        local gyro = root:FindFirstChild("FlyGyro")
        if gyro then gyro:Destroy() end
        hum.PlatformStand = false
    end
end)

CreateSection("♾️ MISC / UTILITY", ContentFrame)

CreateToggle("Infinite Jump", ContentFrame, function(state)
    Features.InfiniteJump = state
end)

CreateToggle("Bunny Hop (Auto Jump)", ContentFrame, function(state)
    Features.BunnyHop = state
end)

CreateToggle("Anti AFK (Auto Walk)", ContentFrame, function(state)
    Features.AntiAFK = state
    if state then
        task.spawn(function()
            while Features.AntiAFK do
                task.wait(60)
                if Features.AntiAFK then
                    local v = Instance.new("VirtualUser")
                    v.Parent = game
                    v:CaptureController()
                    v:ClickButton2(Vector2.new())
                    v:Destroy()
                end
            end
        end)
    end
end)

CreateToggle("God Mode (Max HP Loop)", ContentFrame, function(state)
    Features.GodMode = state
    if state then
        task.spawn(function()
            while Features.GodMode do
                task.wait(0.1)
                local char = LP.Character
                if char then
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    if hum then
                        hum.Health = hum.MaxHealth
                    end
                end
            end
        end)
    end
end)

CreateToggle("Auto Respawn", ContentFrame, function(state)
    Features.AutoRespawn = state
    if state then
        task.spawn(function()
            while Features.AutoRespawn do
                task.wait(0.5)
                local char = LP.Character
                if char then
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    if hum and hum.Health <= 0 then
                        task.wait(1)
                        LP:LoadCharacter()
                    end
                end
            end
        end)
    end
end)

CreateToggle("Anti Ragdoll", ContentFrame, function(state)
    Features.AntiRagdoll = state
end)

CreateSlider("Character Size", ContentFrame, 1, 5, 1, function(v)
    CharSizeVal = v
    local char = LP.Character
    if not char then return end
    for _, part in pairs(char:GetChildren()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            pcall(function()
                part.Size = part.Size * (v / CharSizeVal)
            end)
        end
    end
end)

CreateButton("Reset Character Size", ContentFrame, function()
    LP:LoadCharacter()
end)

CreateSection("👁️‍🗨️ VISUAL", ContentFrame)

CreateToggle("Fullbright (Terang Max)", ContentFrame, function(state)
    Features.FullBright = state
    local lighting = game:GetService("Lighting")
    if state then
        lighting.Brightness = 10
        lighting.ClockTime = 14
        lighting.FogEnd = 1e6
        lighting.GlobalShadows = false
        lighting.Ambient = Color3.fromRGB(255, 255, 255)
    else
        lighting.Brightness = 2
        lighting.ClockTime = 14
        lighting.FogEnd = 1e4
        lighting.GlobalShadows = true
        lighting.Ambient = Color3.fromRGB(127, 127, 127)
    end
end)

CreateToggle("Chams (Warna Player)", ContentFrame, function(state)
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            for _, part in pairs(plr.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    if state then
                        local sel = Instance.new("SelectionBox")
                        sel.Name = "ChamsSel"
                        sel.Adornee = part
                        sel.Color3 = Color3.fromRGB(255, 60, 100)
                        sel.LineThickness = 0.05
                        sel.SurfaceTransparency = 0.6
                        sel.SurfaceColor3 = Color3.fromRGB(255, 100, 150)
                        sel.Parent = part
                    else
                        local s = part:FindFirstChild("ChamsSel")
                        if s then s:Destroy() end
                    end
                end
            end
        end
    end
end)

CreateToggle("Remove Fog", ContentFrame, function(state)
    local lighting = game:GetService("Lighting")
    if state then
        lighting.FogEnd = 1e9
        lighting.FogStart = 1e9
    else
        lighting.FogEnd = 1e4
        lighting.FogStart = 0
    end
end)

CreateButton("Rainbow Character", ContentFrame, function()
    task.spawn(function()
        local char = LP.Character
        if not char then return end
        local hue = 0
        for i = 1, 100 do
            hue = (hue + 0.01) % 1
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.BrickColor = BrickColor.new(Color3.fromHSV(hue, 1, 1))
                end
            end
            task.wait(0.05)
        end
    end)
end)

CreateSection("💥 TROLL / COMBAT", ContentFrame)

CreateToggle("Spin Bot (Muter Terus)", ContentFrame, function(state)
    Features.SpinBot = state
    if state then
        task.spawn(function()
            while Features.SpinBot do
                task.wait()
                local char = LP.Character
                if char then
                    local root = char:FindFirstChild("HumanoidRootPart")
                    if root then
                        root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(15), 0)
                    end
                end
            end
        end)
    end
end)

CreateToggle("Fling Nearby Players", ContentFrame, function(state)
    Features.Fling = state
    if state then
        task.spawn(function()
            while Features.Fling do
                task.wait(0.2)
                local char = LP.Character
                if not char then continue end
                local root = char:FindFirstChild("HumanoidRootPart")
                if not root then continue end
                for _, plr in pairs(Players:GetPlayers()) do
                    if plr ~= LP and plr.Character then
                        local proot = plr.Character:FindFirstChild("HumanoidRootPart")
                        if proot and (root.Position - proot.Position).Magnitude < HitboxSize + 5 then
                            local bv = Instance.new("BodyVelocity")
                            bv.Velocity = Vector3.new(
                                math.random(-FlingForce, FlingForce),
                                FlingForce,
                                math.random(-FlingForce, FlingForce)
                            )
                            bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
                            bv.Parent = proot
                            game:GetService("Debris"):AddItem(bv, 0.15)
                        end
                    end
                end
            end
        end)
    end
end)

CreateSlider("Fling Force", ContentFrame, 100, 2000, 500, function(v)
    FlingForce = v
end)

CreateButton("Teleport to Random Player", ContentFrame, function()
    local plrList = {}
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            table.insert(plrList, plr)
        end
    end
    if #plrList == 0 then return end
    local target = plrList[math.random(1, #plrList)]
    local char = LP.Character
    if char and target.Character then
        local root = char:FindFirstChild("HumanoidRootPart")
        local troot = target.Character:FindFirstChild("HumanoidRootPart")
        if root and troot then
            root.CFrame = troot.CFrame + Vector3.new(0, 3, 0)
        end
    end
end)

CreateButton("Teleport Behind Target", ContentFrame, function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local closest, closestDist = nil, math.huge
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local proot = plr.Character:FindFirstChild("HumanoidRootPart")
            if proot then
                local d = (root.Position - proot.Position).Magnitude
                if d < closestDist then
                    closestDist = d
                    closest = proot
                end
            end
        end
    end
    if closest then
        root.CFrame = closest.CFrame * CFrame.new(0, 0, 2.5)
    end
end)

CreateButton("Explode Fling All", ContentFrame, function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local proot = plr.Character:FindFirstChild("HumanoidRootPart")
            if proot then
                local bv = Instance.new("BodyVelocity")
                bv.Velocity = (proot.Position - root.Position).Unit * 3000 + Vector3.new(0, 500, 0)
                bv.MaxForce = Vector3.new(1e6, 1e6, 1e6)
                bv.Parent = proot
                game:GetService("Debris"):AddItem(bv, 0.2)
            end
        end
    end
end)

CreateSection("🌐 NETWORK / EXTRA", ContentFrame)

CreateToggle("Lag Switch (Fake Lag)", ContentFrame, function(state)
    -- Simulate lag by flooding VirtualInputManager or stalling
    if state then
        task.spawn(function()
            while Features and state do
                task.wait(0.01)
                pcall(function()
                    for i = 1, 50 do
                        game:GetService("ReplicatedStorage"):FindFirstChildOfClass("RemoteEvent")
                    end
                end)
            end
        end)
    end
end)

CreateButton("Chat Bypass: GG", ContentFrame, function()
    local sc = game:GetService("StarterGui")
    sc:SetCore("ChatMakeSystemMessage", {
        Text = "😊 [InfectionSmileHub] GG EZ - by Avner",
        Color = Color3.fromRGB(255, 80, 120),
        Font = Enum.Font.GothamBold,
        TextSize = 18,
    })
    pcall(function()
        game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(
            "😊 GG EZ - Infection Smile Hub", "All"
        )
    end)
end)

CreateButton("Print All Remotes", ContentFrame, function()
    print("=== REMOTE LIST ===")
    for _, v in pairs(game:GetDescendants()) do
        if v:IsA("RemoteEvent") or v:IsA("RemoteFunction") then
            print(v.ClassName .. " | " .. v:GetFullName())
        end
    end
    print("=== END ===")
    game:GetService("StarterGui"):SetCore("ChatMakeSystemMessage", {
        Text = "😊 Remote list printed to console!",
        Color = Color3.fromRGB(100, 255, 150),
        Font = Enum.Font.GothamBold,
        TextSize = 16,
    })
end)

CreateSection("😈 INFECTION MODE", ContentFrame)

CreateToggle("Infection Speed Boost", ContentFrame, function(state)
    Features.InfMode = state
    local char = LP.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = state and 80 or (Features.Speed and SpeedValue or 16)
        end
    end
end)

CreateButton("Teleport to Center", ContentFrame, function()
    local char = LP.Character
    if char then
        local root = char:FindFirstChild("HumanoidRootPart")
        if root then
            root.CFrame = CFrame.new(0, 10, 0)
        end
    end
end)

CreateButton("Kill Aura (Tag Survivors)", ContentFrame, function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local proot = plr.Character:FindFirstChild("HumanoidRootPart")
            if proot and (root.Position - proot.Position).Magnitude < 15 then
                pcall(function()
                    game:GetService("ReplicatedStorage").RemoteEvents.TagPlayer:FireServer(plr)
                end)
            end
        end
    end
end)

-- ============================================
-- HITBOX EXPANDER + SMILE AURA LOOP
-- ============================================

-- Fungsi expand hitbox tool (bat, katana, dll)
local function ExpandToolHitbox(tool)
    if not tool then return end
    for _, part in pairs(tool:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "Handle" then
            pcall(function()
                part.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
            end)
        end
        -- Expand handle juga
        if part:IsA("BasePart") and part.Name == "Handle" then
            pcall(function()
                part.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
            end)
        end
    end
end

-- Smile Aura: bikin hitbox sphere di sekitar player, damage siapa yg masuk
RunService.Heartbeat:Connect(function()
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end

    -- Weapon Hitbox Expander
    if Features.HitboxExpand then
        local tool = char:FindFirstChildOfClass("Tool")
        if tool then
            ExpandToolHitbox(tool)
        end
        -- Expand hitbox karakter yang lagi kena attack (perluas HRP musuh juga biar gampang kena)
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                local enemyRoot = plr.Character:FindFirstChild("HumanoidRootPart")
                if enemyRoot then
                    pcall(function()
                        enemyRoot.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
                        enemyRoot.Transparency = 1
                        enemyRoot.CanCollide = false
                    end)
                end
            end
        end
    end

    -- Smile Aura: semua player dalam radius kena remote tag/damage
    if Features.SmileAura then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                local enemyRoot = plr.Character:FindFirstChild("HumanoidRootPart")
                if enemyRoot then
                    local dist = (root.Position - enemyRoot.Position).Magnitude
                    if dist <= HitboxSize then
                        -- Fire berbagai kemungkinan remote buat tag/damage
                        pcall(function()
                            game:GetService("ReplicatedStorage").RemoteEvents.TagPlayer:FireServer(plr)
                        end)
                        pcall(function()
                            game:GetService("ReplicatedStorage").RemoteEvents.HitPlayer:FireServer(plr, HitboxSize)
                        end)
                        pcall(function()
                            game:GetService("ReplicatedStorage").RemoteEvents.InfectPlayer:FireServer(plr)
                        end)
                        pcall(function()
                            game:GetService("ReplicatedStorage").Remotes.TagPlayer:FireServer(plr)
                        end)
                    end
                end
            end
        end
    end
end)

-- ============================================
-- NOCLIP LOOP
-- ============================================

RunService.Stepped:Connect(function()
    if Features.Noclip then
        local char = LP.Character
        if char then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                    part.CanCollide = false
                end
            end
        end
    end
end)

-- ============================================
-- RESPAWN FIX
-- ============================================

LP.CharacterAdded:Connect(function(char)
    task.wait(0.5)
    if Features.Speed then
        local hum = char:WaitForChild("Humanoid")
        hum.WalkSpeed = SpeedValue
    end
    if Features.JumpPower then
        local hum = char:WaitForChild("Humanoid")
        hum.JumpPower = JumpValue
    end
    if Features.InfMode then
        local hum = char:WaitForChild("Humanoid")
        hum.WalkSpeed = 80
    end
end)

-- ============================================
-- INFINITE JUMP
-- ============================================

UserInputService.JumpRequest:Connect(function()
    if Features.InfiniteJump then
        local char = LP.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
        end
    end
end)

-- ============================================
-- BUNNY HOP
-- ============================================

RunService.Heartbeat:Connect(function()
    if Features.BunnyHop then
        local char = LP.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum and hum.FloorMaterial ~= Enum.Material.Air then
                hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end
    end
end)

-- ============================================
-- ANTI RAGDOLL
-- ============================================

LP.CharacterAdded:Connect(function(char)
    char.DescendantAdded:Connect(function(d)
        if Features.AntiRagdoll then
            if d:IsA("BallSocketConstraint") or d:IsA("HingeConstraint") then
                d.Enabled = false
            end
            if d.Name == "Ragdoll" or d.Name == "RagdollConstraint" then
                pcall(function() d:Destroy() end)
            end
        end
    end)
end)

local Dragging = false
local DragStart = nil
local StartPos = nil

TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        Dragging = true
        DragStart = input.Position
        StartPos = MainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                Dragging = false
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if Dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - DragStart
        MainFrame.Position = UDim2.new(
            StartPos.X.Scale, StartPos.X.Offset + delta.X,
            StartPos.Y.Scale, StartPos.Y.Offset + delta.Y
        )
    end
end)

-- ============================================
-- MINIMIZE & CLOSE
-- ============================================

local Minimized = false
MinBtn.MouseButton1Click:Connect(function()
    Minimized = not Minimized
    ContentFrame.Visible = not Minimized
    MainFrame.Size = Minimized and UDim2.new(0, 320, 0, 55) or UDim2.new(0, 320, 0, 420)
    MinBtn.Text = Minimized and "□" or "—"
end)

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- ============================================
-- NOTIFICATION
-- ============================================

local Notif = Instance.new("Frame")
Notif.Size = UDim2.new(0, 280, 0, 50)
Notif.Position = UDim2.new(0.5, -140, 0, -60)
Notif.BackgroundColor3 = Color3.fromRGB(255, 60, 100)
Notif.BorderSizePixel = 0
Notif.Parent = ScreenGui

local NCorner = Instance.new("UICorner")
NCorner.CornerRadius = UDim.new(0, 10)
NCorner.Parent = Notif

local NLabel = Instance.new("TextLabel")
NLabel.Text = "😊 Infection Smile Hub Loaded!"
NLabel.Size = UDim2.new(1, -20, 1, 0)
NLabel.Position = UDim2.new(0, 10, 0, 0)
NLabel.BackgroundTransparency = 1
NLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
NLabel.TextSize = 14
NLabel.Font = Enum.Font.GothamBold
NLabel.Parent = Notif

TweenService:Create(Notif, TweenInfo.new(0.5, Enum.EasingStyle.Back), {Position = UDim2.new(0.5, -140, 0, 15)}):Play()
task.delay(3, function()
    TweenService:Create(Notif, TweenInfo.new(0.4), {Position = UDim2.new(0.5, -140, 0, -60)}):Play()
    task.delay(0.5, function() Notif:Destroy() end)
end)

print("😊 Infection Smile Hub - Loaded by Avner")
