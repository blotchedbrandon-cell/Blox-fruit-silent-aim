# Blox-fruit-silent-aim
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local BLOX_FRUITS_GAME_ID = 994732206 -- from the Hermanos loader table
local KEY, KEY_FILE = "Brandon", "silentaim_key.txt"
local lp = Players.LocalPlayer

local function mountGui(gui)
    local ok = pcall(function()
        gui.Parent = (typeof(gethui) == "function" and gethui()) or game:GetService("CoreGui")
    end)
    if not ok or not gui.Parent then gui.Parent = lp:WaitForChild("PlayerGui") end
end

local function savedKeyValid()
    if typeof(isfile) ~= "function" or typeof(readfile) ~= "function" then return false end
    local ok, data = pcall(function() return isfile(KEY_FILE) and readfile(KEY_FILE) or nil end)
    return ok and data == KEY
end

local function start()
    if game.GameId ~= BLOX_FRUITS_GAME_ID then
        warn("[Aim] This script is for Blox Fruits (GameId " .. BLOX_FRUITS_GAME_ID .. "). Current: " .. tostring(game.GameId))
        return
    end

    local CFG = {
        FovPixels = 180, FovStep = 20, FovMin = 60, FovMax = 500,
        MaxDistance = 800,
        AimPart = "HumanoidRootPart",
        EnemiesFolder = "Enemies",  -- UNVERIFIED mob folder name in workspace
        TeamCheck = false,
        Prediction = 0,             -- seconds of velocity lead; uncalibrated
        LockSmoothing = 0.35,       -- Lock mode, 0-1
        RemoteMatchStuds = 15,      -- Silent: remote-arg rewrite radius (heuristic)
        ToggleKey = Enum.KeyCode.T,
    }

    for _, name in ipairs({ "hookmetamethod", "checkcaller", "newcclosure", "getnamecallmethod" }) do
        if typeof(getgenv()[name]) ~= "function" then
            warn("[Aim] Missing executor function: " .. name)
            return
        end
    end

    local mouse = lp:GetMouse()
    local cam = workspace.CurrentCamera
    local enabled, mode, targets, current = false, "Silent", "Players", nil
    local touchOnly = UIS.TouchEnabled and not UIS.KeyboardEnabled

    local function aimOrigin()
        if touchOnly then return cam.ViewportSize / 2 end
        return UIS:GetMouseLocation()
    end

    local function pickTarget()
        local origin = aimOrigin()
        local myRoot = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
        local best, bestDist = nil, CFG.FovPixels

        local function consider(model)
            local hum = model:FindFirstChildOfClass("Humanoid")
            local part = model:FindFirstChild(CFG.AimPart)
            if not (hum and part and hum.Health > 0) then return end
            if myRoot and (part.Position - myRoot.Position).Magnitude > CFG.MaxDistance then return end
            local sp, onScreen = cam:WorldToViewportPoint(part.Position)
            if not onScreen then return end
            local d = (Vector2.new(sp.X, sp.Y) - origin).Magnitude
            if d < bestDist then best, bestDist = part, d end
        end

        if targets ~= "NPCs" then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= lp and plr.Character and not (CFG.TeamCheck and plr.Team == lp.Team) then
                    consider(plr.Character)
                end
            end
        end
        if targets ~= "Players" then
            local folder = workspace:FindFirstChild(CFG.EnemiesFolder)
            if folder then
                for _, mob in ipairs(folder:GetChildren()) do consider(mob) end
            end
        end
        return best
    end

    local function targetPos()
        return current.Position + current.AssemblyLinearVelocity * CFG.Prediction
    end

    -- UI ----------------------------------------------------------------
    local gui = Instance.new("ScreenGui")
    gui.Name, gui.ResetOnSpawn, gui.IgnoreGuiInset = "AimUI", false, true

    local circle = Instance.new("Frame")
    circle.AnchorPoint = Vector2.new(0.5, 0.5)
    circle.BackgroundTransparency = 1
    circle.Visible = false
    circle.Parent = gui
    Instance.new("UICorner", circle).CornerRadius = UDim.new(1, 0)
    local stroke = Instance.new("UIStroke", circle)
    stroke.Thickness, stroke.Transparency = 2, 0.4
    stroke.Color = Color3.new(1, 1, 1)

    local holder = Instance.new("Frame")
    holder.Size = UDim2.fromOffset(130, 172)
    holder.Position = UDim2.new(1, -150, 0.5, -86)
    holder.BackgroundTransparency = 1
    holder.Parent = gui

    local function makeButton(text, size, pos)
        local b = Instance.new("TextButton")
        b.Size, b.Position, b.Text = size, pos, text
        b.TextScaled = true
        b.TextColor3 = Color3.new(1, 1, 1)
        b.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
        b.Parent = holder
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
        return b
    end

    local toggle = makeButton("Aim: OFF", UDim2.fromOffset(130, 54), UDim2.fromOffset(0, 0))
    local modeBtn = makeButton("Mode: Silent", UDim2.fromOffset(130, 36), UDim2.fromOffset(0, 58))
    local targetBtn = makeButton("Targets: Players", UDim2.fromOffset(130, 36), UDim2.fromOffset(0, 98))
    local minus = makeButton("-", UDim2.fromOffset(62, 32), UDim2.fromOffset(0, 140))
    local plus = makeButton("+", UDim2.fromOffset(62, 32), UDim2.fromOffset(68, 140))
    toggle.BackgroundColor3 = Color3.fromRGB(170, 40, 40)

    local function refreshCircle()
        local d = CFG.FovPixels * 2
        circle.Size = UDim2.fromOffset(d, d)
        circle.Position = UDim2.fromOffset(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    end
    local function setEnabled(v)
        enabled = v
        toggle.Text = v and "Aim: ON" or "Aim: OFF"
        toggle.BackgroundColor3 = v and Color3.fromRGB(40, 150, 60) or Color3.fromRGB(170, 40, 40)
        circle.Visible = v and touchOnly
        refreshCircle()
    end
    local function setFov(v)
        CFG.FovPixels = math.clamp(v, CFG.FovMin, CFG.FovMax)
        refreshCircle()
    end
    minus.Activated:Connect(function() setFov(CFG.FovPixels - CFG.FovStep) end)
    plus.Activated:Connect(function() setFov(CFG.FovPixels + CFG.FovStep) end)
    modeBtn.Activated:Connect(function()
        mode = (mode == "Silent") and "Lock" or "Silent"
        modeBtn.Text = "Mode: " .. mode
    end)
    targetBtn.Activated:Connect(function()
        targets = (targets == "Players") and "NPCs" or (targets == "NPCs") and "Both" or "Players"
        targetBtn.Text = "Targets: " .. targets
    end)

    do -- drag the panel by the Aim button; a tap toggles
        local dragging, startInput, startPos, startHolder, moved = false, nil, nil, nil, 0
        toggle.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch
                or input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging, startInput, moved = true, input, 0
                startPos = Vector2.new(input.Position.X, input.Position.Y)
                startHolder = holder.AbsolutePosition
            end
        end)
        UIS.InputChanged:Connect(function(input)
            if dragging and (input == startInput or input.UserInputType == Enum.UserInputType.MouseMovement) then
                local delta = Vector2.new(input.Position.X, input.Position.Y) - startPos
                moved = math.max(moved, delta.Magnitude)
                if moved > 8 then
                    local p, vp = startHolder + delta, cam.ViewportSize
                    holder.Position = UDim2.fromOffset(
                        math.clamp(p.X, 0, vp.X - holder.AbsoluteSize.X),
                        math.clamp(p.Y, 0, vp.Y - holder.AbsoluteSize.Y))
                end
            end
        end)
        UIS.InputEnded:Connect(function(input)
            if dragging and (input == startInput or input.UserInputType == Enum.UserInputType.MouseButton1) then
                dragging = false
                if moved <= 8 then setEnabled(not enabled) end
            end
        end)
    end

    mountGui(gui)

    if UIS.KeyboardEnabled then
        UIS.InputBegan:Connect(function(input, processed)
            if not processed and input.KeyCode == CFG.ToggleKey then setEnabled(not enabled) end
        end)
    end

    RunService.RenderStepped:Connect(function()
        cam = workspace.CurrentCamera
        current = enabled and pickTarget() or nil
        if circle.Visible then refreshCircle() end
        if current and mode == "Lock" then
            local goal = CFrame.lookAt(cam.CFrame.Position, targetPos())
            cam.CFrame = cam.CFrame:Lerp(goal, CFG.LockSmoothing)
        end
    end)

    -- Hooks (Silent mode, valid target only) ------------------------------
    local function silentActive()
        return enabled and mode == "Silent" and current ~= nil and current.Parent ~= nil
    end

    local oldIndex
    oldIndex = hookmetamethod(game, "__index", newcclosure(function(self, key)
        if self == mouse and not checkcaller() and silentActive() then
            if key == "Hit" then return CFrame.new(targetPos()) end
            if key == "Target" then return current end
        end
        return oldIndex(self, key)
    end))

    local function realHitPos()
        local ok, hit = pcall(oldIndex, mouse, "Hit")
        return ok and typeof(hit) == "CFrame" and hit.Position or nil
    end

    local oldNamecall
    oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
        local method = getnamecallmethod()
        if not checkcaller() and silentActive() then
            if (method == "ViewportPointToRay" or method == "ScreenPointToRay") and self == cam then
                local o = cam.CFrame.Position
                return Ray.new(o, (targetPos() - o).Unit)
            elseif method == "FireServer" or method == "InvokeServer" then
                local real = realHitPos()
                if real then
                    local args = table.pack(...)
                    local changed = false
                    for i = 1, args.n do
                        local v = args[i]
                        if typeof(v) == "Vector3" and (v - real).Magnitude <= CFG.RemoteMatchStuds then
                            args[i], changed = targetPos(), true
                        elseif typeof(v) == "CFrame" and (v.Position - real).Magnitude <= CFG.RemoteMatchStuds then
                            args[i], changed = CFrame.new(targetPos()), true
                        end
                    end
                    if changed then return oldNamecall(self, table.unpack(args, 1, args.n)) end
                end
            end
        end
        return oldNamecall(self, ...)
    end))
end

-- Key gate -----------------------------------------------------------
if savedKeyValid() then start() return end

local keyGui = Instance.new("ScreenGui")
keyGui.Name, keyGui.ResetOnSpawn, keyGui.IgnoreGuiInset = "AimKey", false, true

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(280, 150)
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.Position = UDim2.fromScale(0.5, 0.4)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
frame.Parent = keyGui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 36)
title.BackgroundTransparency = 1
title.Text, title.TextScaled, title.TextColor3 = "Enter key", true, Color3.new(1, 1, 1)
title.Parent = frame

local box = Instance.new("TextBox")
box.Size = UDim2.new(1, -30, 0, 38)
box.Position = UDim2.fromOffset(15, 44)
box.PlaceholderText, box.Text, box.ClearTextOnFocus = "Key", "", false
box.TextColor3 = Color3.new(1, 1, 1)
box.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
box.Parent = frame
Instance.new("UICorner", box).CornerRadius = UDim.new(0, 8)

local submit = Instance.new("TextButton")
submit.Size = UDim2.new(1, -30, 0, 36)
submit.Position = UDim2.fromOffset(15, 92)
submit.Text, submit.TextColor3 = "Submit", Color3.new(1, 1, 1)
submit.BackgroundColor3 = Color3.fromRGB(40, 120, 200)
submit.Parent = frame
Instance.new("UICorner", submit).CornerRadius = UDim.new(0, 8)

local function trySubmit()
    if box.Text == KEY then
        if typeof(writefile) == "function" then pcall(writefile, KEY_FILE, KEY) end
        keyGui:Destroy()
        start()
    else
        title.Text, title.TextColor3 = "Wrong key", Color3.fromRGB(255, 90, 90)
    end
end
submit.Activated:Connect(trySubmit)
box.FocusLost:Connect(function(enter) if enter then trySubmit() end end)
mountGui(keyGui)
