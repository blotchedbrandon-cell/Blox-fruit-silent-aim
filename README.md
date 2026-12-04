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
        warn("[Aim] Wrong game. Expected GameId " .. BLOX_FRUITS_GAME_ID .. ", got " .. tostring(game.GameId))
        return
    end

    local CFG = {
        FovPixels = 180, FovStep = 20, FovMin = 60, FovMax = 500,
        MaxDistance = 800,
        AimPart = "HumanoidRootPart",
        EnemiesFolder = "Enemies",  -- UNVERIFIED mob folder name
        MaxFacingAngle = 90,        -- Silent: max degrees from your facing; uncalibrated
        AllyCheckSilent = false,
        Prediction = 0,             -- seconds of velocity lead; uncalibrated
        LockSmoothing = 0.35,       -- 0-1; uncalibrated
        RemoteMatchStuds = 15,      -- Silent: remote-arg rewrite radius (heuristic)
        RemoteSkipNearSelf = 6,     -- Silent: never rewrite args this close to your own character
        FaceTarget = true,          -- Silent: turn your character toward the target (untested)
        ToggleKey = Enum.KeyCode.T, -- keyboard only
        SafeZoneAttributes = {},    -- UNSET: e.g. {"InSafeZone"}
        SafeZoneFolders = {},       -- UNSET: e.g. {"Map.SafeZones"}
        PvpRefreshSeconds = 0.5,    -- how often each player's PvP flag is re-read
    }
    local minFacingDot = math.cos(math.rad(CFG.MaxFacingAngle))

    for _, name in ipairs({ "hookmetamethod", "checkcaller", "newcclosure", "getnamecallmethod" }) do
        if typeof(getgenv()[name]) ~= "function" then
            warn("[Aim] Missing executor function: " .. name)
            return
        end
    end

    local mouse = lp:GetMouse()
    local cam = workspace.CurrentCamera
    local touchOnly = UIS.TouchEnabled and not UIS.KeyboardEnabled
    local enabled, current = false, nil
    local mode = touchOnly and "Lock" or "Silent"
    local targets = "Players"
    local skipAllies = true

    -- Allies: same team or Roblox friend (cached, lookups run in the background).
    local friendCache = {}
    local function isAlly(plr)
        if lp.Team ~= nil and plr.Team == lp.Team then return true end
        local id = plr.UserId
        local cached = friendCache[id]
        if cached == nil then
            friendCache[id] = false
            task.spawn(function()
                local ok, res = pcall(lp.IsFriendsWith, lp, id)
                if ok then friendCache[id] = res end
            end)
            return false
        end
        return cached
    end

    -- Safe zones -----------------------------------------------------------
    local safeParts = {}
    local function rescanSafeZones()
        local list = {}
        for _, path in ipairs(CFG.SafeZoneFolders) do
            local inst = workspace
            for seg in string.gmatch(path, "[^%.]+") do
                inst = inst and inst:FindFirstChild(seg)
            end
            if inst then
                if inst:IsA("BasePart") then table.insert(list, inst) end
                for _, d in ipairs(inst:GetDescendants()) do
                    if d:IsA("BasePart") then table.insert(list, d) end
                end
            end
        end
        safeParts = list
    end
    if #CFG.SafeZoneFolders > 0 then
        rescanSafeZones()
        task.spawn(function()
            while task.wait(3) do rescanSafeZones() end
        end)
    end

    local function inSafeZone(model, part)
        if model:FindFirstChildOfClass("ForceField") then return true end
        for _, attr in ipairs(CFG.SafeZoneAttributes) do
            if model:GetAttribute(attr) or part:GetAttribute(attr) then return true end
        end
        local p = part.Position
        for _, zone in ipairs(safeParts) do
            if zone.Parent then
                local rel = zone.CFrame:PointToObjectSpace(p)
                local h = zone.Size / 2
                if math.abs(rel.X) <= h.X and math.abs(rel.Y) <= h.Y and math.abs(rel.Z) <= h.Z then
                    return true
                end
            end
        end
        return false
    end

    -- PvP state (automatic) ------------------------------------------------
    -- Looks for any attribute / Value object whose name contains "pvp".
    local OFF_WORDS = { ["off"] = true, ["false"] = true, ["disabled"] = true, ["no"] = true, ["0"] = true }

    local function truthy(v)
        local t = typeof(v)
        if t == "boolean" then return v end
        if t == "number" then return v ~= 0 end
        if t == "string" then return not OFF_WORDS[string.lower(v)] end
        return nil -- unknown type: ignore
    end

    local function flagIsOff(name, value)
        local on = truthy(value)
        if on == nil then return nil end
        local lower = string.lower(name)
        local inverted = string.find(lower, "disabled", 1, true) or string.find(lower, "off", 1, true)
        if inverted then return on end -- "PvpDisabled = true" means PvP is off
        return not on
    end

    local pvpCache, pvpReported = {}, {}
    local function scanPvp(plr)
        local sources = { plr, plr.Character, plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") }
        for _, src in ipairs(sources) do
            if src then
                for name, value in pairs(src:GetAttributes()) do
                    if string.find(string.lower(name), "pvp", 1, true) then
                        local off = flagIsOff(name, value)
                        if off ~= nil then return off, src.Name .. " attr " .. name end
                    end
                end
            end
        end
        for _, d in ipairs(plr:GetDescendants()) do
            if d:IsA("ValueBase") and string.find(string.lower(d.Name), "pvp", 1, true) then
                local off = flagIsOff(d.Name, d.Value)
                if off ~= nil then return off, d:GetFullName() end
            end
        end
        return false, nil -- no flag found: treat as targetable
    end

    local function pvpOff(plr)
        local entry = pvpCache[plr]
        local now = os.clock()
        if not entry or now - entry.t >= CFG.PvpRefreshSeconds then
            local off, source = scanPvp(plr)
            entry = { t = now, off = off }
            pvpCache[plr] = entry
            if source and not pvpReported[plr] then
                pvpReported[plr] = true
                print("[Aim] PvP flag for " .. plr.Name .. ": " .. source)
            end
        end
        return entry.off
    end
    Players.PlayerRemoving:Connect(function(plr)
        pvpCache[plr], pvpReported[plr] = nil, nil
    end)

    local function aimOrigin()
        if touchOnly then return cam.ViewportSize / 2 end
        return UIS:GetMouseLocation()
    end

    local function pickTarget()
        local origin = aimOrigin()
        local myRoot = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
        local useFacing = (mode == "Silent") and myRoot ~= nil
        local useAllies = skipAllies and (mode == "Lock" or CFG.AllyCheckSilent)
        local best, bestDist = nil, CFG.FovPixels

        local function consider(model, plr)
            local hum = model:FindFirstChildOfClass("Humanoid")
            local part = model:FindFirstChild(CFG.AimPart)
            if not (hum and part and hum.Health > 0) then return end
            if plr and (inSafeZone(model, part) or pvpOff(plr)) then return end
            if myRoot then
                local offset = part.Position - myRoot.Position
                if offset.Magnitude > CFG.MaxDistance then return end
                if useFacing and offset.Magnitude > 0.01
                    and myRoot.CFrame.LookVector:Dot(offset.Unit) < minFacingDot then
                    return
                end
            end
            local sp, onScreen = cam:WorldToViewportPoint(part.Position)
            if not onScreen then return end
            local d = (Vector2.new(sp.X, sp.Y) - origin).Magnitude
            if d < bestDist then best, bestDist = part, d end
        end

        if targets ~= "NPCs" then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= lp and plr.Character and not (useAllies and isAlly(plr)) then
                    consider(plr.Character, plr)
                end
            end
        end
        if targets ~= "Players" then
            local folder = workspace:FindFirstChild(CFG.EnemiesFolder)
            if folder then
                for _, mob in ipairs(folder:GetChildren()) do consider(mob, nil) end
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
    holder.Size = UDim2.fromOffset(140, 196)
    holder.Position = UDim2.new(1, -160, 0.3, 0)
    holder.BackgroundTransparency = 1
    holder.Parent = gui

    local extra = Instance.new("Frame")
    extra.Size = UDim2.fromOffset(140, 148)
    extra.Position = UDim2.fromOffset(0, 48)
    extra.BackgroundTransparency = 1
    extra.Parent = holder

    local function makeButton(parent, text, size, pos)
        local b = Instance.new("TextButton")
        b.Size, b.Position, b.Text = size, pos, text
        b.TextScaled = true
        b.TextColor3 = Color3.new(1, 1, 1)
        b.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
        b.BackgroundTransparency = 0.25
        b.Parent = parent
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
        return b
    end

    local toggle = makeButton(holder, "Aim: OFF", UDim2.fromOffset(94, 44), UDim2.fromOffset(0, 0))
    local hideBtn = makeButton(holder, "≡", UDim2.fromOffset(40, 44), UDim2.fromOffset(100, 0))
    local modeBtn = makeButton(extra, "Mode: " .. mode, UDim2.fromOffset(140, 34), UDim2.fromOffset(0, 0))
    local targetBtn = makeButton(extra, "Targets: Players", UDim2.fromOffset(140, 34), UDim2.fromOffset(0, 38))
    local allyBtn = makeButton(extra, "Allies: Skip", UDim2.fromOffset(140, 34), UDim2.fromOffset(0, 76))
    local minus = makeButton(extra, "-", UDim2.fromOffset(68, 30), UDim2.fromOffset(0, 114))
    local plus = makeButton(extra, "+", UDim2.fromOffset(68, 30), UDim2.fromOffset(72, 114))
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
    allyBtn.Activated:Connect(function()
        skipAllies = not skipAllies
        allyBtn.Text = skipAllies and "Allies: Skip" or "Allies: Hit"
    end)
    hideBtn.Activated:Connect(function() extra.Visible = not extra.Visible end)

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
    end)

    RunService:BindToRenderStep("AimLock", Enum.RenderPriority.Camera.Value + 1, function()
        if enabled and mode == "Lock" and current and current.Parent then
            local goal = CFrame.lookAt(cam.CFrame.Position, targetPos())
            cam.CFrame = cam.CFrame:Lerp(goal, CFG.LockSmoothing)
        end
    end)

    -- Silent hooks ---------------------------------------------------------
    local function silentActive()
        return enabled and mode == "Silent" and current ~= nil and current.Parent ~= nil
    end

    local lastFace = 0
    local function faceTarget()
        if not CFG.FaceTarget then return end
        local now = os.clock()
        if now - lastFace < 0.25 then return end
        lastFace = now
        local root = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
        if not (root and current and current.Parent) then return end
        local p = targetPos()
        local flat = Vector3.new(p.X, root.Position.Y, p.Z)
        if (flat - root.Position).Magnitude < 0.5 then return end
        task.defer(function()
            if root.Parent then root.CFrame = CFrame.lookAt(root.Position, flat) end
        end)
    end

    local oldIndex
    oldIndex = hookmetamethod(game, "__index", newcclosure(function(self, key)
        if self == mouse and not checkcaller() and silentActive() then
            if key == "Hit" then
                faceTarget()
                return CFrame.new(targetPos())
            end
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
                local myRoot = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
                if real then
                    local args = table.pack(...)
                    local changed = false
                    local function eligible(pos)
                        if (pos - real).Magnitude > CFG.RemoteMatchStuds then return false end
                        if myRoot and (pos - myRoot.Position).Magnitude <= CFG.RemoteSkipNearSelf then
                            return false
                        end
                        return true
                    end
                    for i = 1, args.n do
                        local v = args[i]
                        if typeof(v) == "Vector3" and eligible(v) then
                            args[i], changed = targetPos(), true
                        elseif typeof(v) == "CFrame" and eligible(v.Position) then
                            args[i], changed = CFrame.new(targetPos()), true
                        end
                    end
                    if changed then
                        faceTarget()
                        return oldNamecall(self, table.unpack(args, 1, args.n))
                    end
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
