# Blox-fruit-silent-aim
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local BLOX_FRUITS_GAME_ID = 994732206 -- from the Hermanos loader table
local KEY, KEY_FILE = "Brandon", "silentaim_key.txt"
local lp = Players.LocalPlayer

local C = {
    bg = Color3.fromRGB(18, 18, 22),
    card = Color3.fromRGB(30, 30, 38),
    cardHi = Color3.fromRGB(42, 42, 54),
    accent = Color3.fromRGB(88, 101, 242),
    on = Color3.fromRGB(67, 181, 129),
    off = Color3.fromRGB(70, 70, 82),
    text = Color3.fromRGB(235, 235, 242),
    muted = Color3.fromRGB(145, 145, 160),
    bad = Color3.fromRGB(240, 90, 90),
}

local function corner(inst, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r)
    c.Parent = inst
    return c
end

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
        PvpRefreshSeconds = 0.5,
        -- Anti-Stun (client-side, heuristic; uncalibrated)
        StunSpeedBelow = 4,
        StunUnanchorDelay = 3,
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
    local antiStun = false
    local espOn = false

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

    -- PvP state (automatic): any attribute / Value object with "pvp" in its name ----
    local OFF_WORDS = { ["off"] = true, ["false"] = true, ["disabled"] = true, ["no"] = true, ["0"] = true }

    local function truthy(v)
        local t = typeof(v)
        if t == "boolean" then return v end
        if t == "number" then return v ~= 0 end
        if t == "string" then return not OFF_WORDS[string.lower(v)] end
        return nil
    end

    local function flagIsOff(name, value)
        local on = truthy(value)
        if on == nil then return nil end
        local lower = string.lower(name)
        if string.find(lower, "disabled", 1, true) or string.find(lower, "off", 1, true) then
            return on -- "PvpDisabled = true" means PvP is off
        end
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

    -- Targeting (re-picks the nearest valid target every frame) ------------------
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

    -- Anti-Stun (client-side, heuristic) -----------------------------------------
    local stunState = { hum = nil }
    local stunReported = {}
    local lastStunScan = 0

    local function clearStunFlags(ch, root)
        local function isStunName(name)
            local l = string.lower(name)
            return string.find(l, "stun", 1, true) and not string.find(l, "immun", 1, true)
        end
        for _, src in ipairs({ ch, root, lp }) do
            if src then
                for name, value in pairs(src:GetAttributes()) do
                    if isStunName(name) then
                        local cleared = false
                        if value == true then
                            src:SetAttribute(name, false)
                            cleared = true
                        elseif type(value) == "number" and value > 0 then
                            src:SetAttribute(name, 0)
                            cleared = true
                        end
                        if cleared and not stunReported[name] then
                            stunReported[name] = true
                            print("[Aim] Anti-Stun cleared attribute: " .. name)
                        end
                    end
                end
            end
        end
        for _, d in ipairs(ch:GetDescendants()) do
            if d:IsA("ValueBase") and isStunName(d.Name) then
                local cleared = false
                if d:IsA("BoolValue") and d.Value then
                    d.Value = false
                    cleared = true
                elseif (d:IsA("NumberValue") or d:IsA("IntValue")) and d.Value > 0 then
                    d.Value = 0
                    cleared = true
                end
                if cleared and not stunReported[d.Name] then
                    stunReported[d.Name] = true
                    print("[Aim] Anti-Stun cleared value: " .. d:GetFullName())
                end
            end
        end
    end

    RunService.Heartbeat:Connect(function()
        if not antiStun then return end
        local ch = lp.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health <= 0 then return end
        if stunState.hum ~= hum then stunState = { hum = hum, t0 = os.clock() } end
        local root = ch:FindFirstChild("HumanoidRootPart")

        local ws = hum.WalkSpeed
        if ws >= CFG.StunSpeedBelow then
            stunState.walk = ws
        elseif stunState.walk then
            hum.WalkSpeed = stunState.walk
        end

        local jprop = hum.UseJumpPower and "JumpPower" or "JumpHeight"
        local jv = hum[jprop]
        if jv > 0 then
            stunState.jump, stunState.jprop = jv, jprop
        elseif stunState.jump and stunState.jprop == jprop then
            hum[jprop] = stunState.jump
        end

        if hum.PlatformStand then hum.PlatformStand = false end
        local st = hum:GetState()
        if st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
            hum:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
        if root and root.Anchored and os.clock() - stunState.t0 >= CFG.StunUnanchorDelay then
            root.Anchored = false
        end

        local now = os.clock()
        if now - lastStunScan >= 0.25 then
            lastStunScan = now
            clearStunFlags(ch, root)
        end
    end)

    -- UI ----------------------------------------------------------------
    local gui = Instance.new("ScreenGui")
    gui.Name, gui.ResetOnSpawn, gui.IgnoreGuiInset = "AimUI", false, true

    -- Player ESP (names, red) ------------------------------------------------
    local espLabels = {}
    local function removeEsp(plr)
        local e = espLabels[plr]
        if e then e:Destroy() end
        espLabels[plr] = nil
    end
    local function ensureEsp(plr)
        local e = espLabels[plr]
        if e and e.Parent then return e end
        local bb = Instance.new("BillboardGui")
        bb.Name = "ESP_" .. plr.Name
        bb.AlwaysOnTop = true
        bb.Size = UDim2.fromOffset(140, 20)
        bb.StudsOffset = Vector3.new(0, 2.5, 0)
        bb.ResetOnSpawn = false
        bb.Enabled = false
        local t = Instance.new("TextLabel")
        t.Size = UDim2.fromScale(1, 1)
        t.BackgroundTransparency = 1
        t.Text = plr.Name
        t.Font = Enum.Font.GothamBold
        t.TextSize = 14
        t.TextColor3 = Color3.fromRGB(255, 0, 0)
        t.TextStrokeColor3 = Color3.new(0, 0, 0)
        t.TextStrokeTransparency = 0.3
        t.Parent = bb
        bb.Parent = gui
        espLabels[plr] = bb
        return bb
    end
    Players.PlayerRemoving:Connect(removeEsp)

    local lastEsp = 0
    RunService.Heartbeat:Connect(function()
        local now = os.clock()
        if now - lastEsp < 0.1 then return end
        lastEsp = now
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= lp then
                local show = false
                local adornee
                if espOn then
                    local ch = plr.Character
                    local hum = ch and ch:FindFirstChildOfClass("Humanoid")
                    adornee = ch and (ch:FindFirstChild("Head") or ch:FindFirstChild("HumanoidRootPart"))
                    show = hum ~= nil and hum.Health > 0 and adornee ~= nil
                end
                if show then
                    local bb = ensureEsp(plr)
                    bb.Adornee = adornee
                    bb.Enabled = true
                elseif espLabels[plr] then
                    espLabels[plr].Enabled = false
                end
            end
        end
    end)

    local circle = Instance.new("Frame")
    circle.AnchorPoint = Vector2.new(0.5, 0.5)
    circle.BackgroundTransparency = 1
    circle.Visible = false
    circle.Parent = gui
    corner(circle, 9999)
    local stroke = Instance.new("UIStroke")
    stroke.Thickness, stroke.Transparency, stroke.Color = 2, 0.4, C.accent
    stroke.Parent = circle

    local WIN_W, TITLE_H, BODY_H = 214, 40, 284
    local win = Instance.new("Frame")
    win.Size = UDim2.fromOffset(WIN_W, TITLE_H + BODY_H)
    win.Position = UDim2.new(1, -WIN_W - 14, 0.18, 0)
    win.BackgroundColor3 = C.bg
    win.BackgroundTransparency = 0.05
    win.ClipsDescendants = true
    win.Parent = gui
    corner(win, 12)
    local winStroke = Instance.new("UIStroke")
    winStroke.Color, winStroke.Transparency, winStroke.Thickness = C.cardHi, 0.2, 1
    winStroke.Parent = win

    local titleBar = Instance.new("Frame")
    titleBar.Size = UDim2.new(1, 0, 0, TITLE_H)
    titleBar.BackgroundTransparency = 1
    titleBar.Parent = win

    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(10, 10)
    dot.Position = UDim2.fromOffset(14, 15)
    dot.BackgroundColor3 = C.off
    dot.Parent = titleBar
    corner(dot, 5)

    local titleLbl = Instance.new("TextLabel")
    titleLbl.Size = UDim2.new(1, -90, 1, 0)
    titleLbl.Position = UDim2.fromOffset(32, 0)
    titleLbl.BackgroundTransparency = 1
    titleLbl.Text = "Blox Aim"
    titleLbl.Font = Enum.Font.GothamBold
    titleLbl.TextSize = 15
    titleLbl.TextColor3 = C.text
    titleLbl.TextXAlignment = Enum.TextXAlignment.Left
    titleLbl.Parent = titleBar

    local chevron = Instance.new("TextButton")
    chevron.Size = UDim2.fromOffset(34, 28)
    chevron.Position = UDim2.new(1, -42, 0, 6)
    chevron.BackgroundColor3 = C.card
    chevron.Text = "v"
    chevron.Font = Enum.Font.GothamBold
    chevron.TextSize = 14
    chevron.TextColor3 = C.muted
    chevron.AutoButtonColor = true
    chevron.Parent = titleBar
    corner(chevron, 8)

    local body = Instance.new("Frame")
    body.Size = UDim2.new(1, 0, 0, BODY_H)
    body.Position = UDim2.fromOffset(0, TITLE_H)
    body.BackgroundTransparency = 1
    body.Parent = win

    local function makeSwitch(y, text, initial, onChange)
        local row = Instance.new("TextButton")
        row.Size = UDim2.new(1, -16, 0, 34)
        row.Position = UDim2.fromOffset(8, y)
        row.BackgroundColor3 = C.card
        row.AutoButtonColor = false
        row.Text = ""
        row.Parent = body
        corner(row, 8)

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -60, 1, 0)
        lbl.Position = UDim2.fromOffset(12, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.Font = Enum.Font.GothamMedium
        lbl.TextSize = 14
        lbl.TextColor3 = C.text
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = row

        local pill = Instance.new("Frame")
        pill.Size = UDim2.fromOffset(40, 22)
        pill.Position = UDim2.new(1, -52, 0.5, -11)
        pill.BackgroundColor3 = C.off
        pill.Parent = row
        corner(pill, 11)

        local knob = Instance.new("Frame")
        knob.Size = UDim2.fromOffset(16, 16)
        knob.Position = UDim2.fromOffset(3, 3)
        knob.BackgroundColor3 = Color3.new(1, 1, 1)
        knob.Parent = pill
        corner(knob, 8)

        local state = initial
        local function render(v)
            state = v
            local info = TweenInfo.new(0.12)
            TweenService:Create(pill, info, { BackgroundColor3 = v and C.on or C.off }):Play()
            TweenService:Create(knob, info, { Position = v and UDim2.fromOffset(21, 3) or UDim2.fromOffset(3, 3) }):Play()
        end
        render(initial)
        row.Activated:Connect(function()
            render(not state)
            onChange(state)
        end)
        return render
    end

    local function makeSegmented(y, options, initial, onChange)
        local box = Instance.new("Frame")
        box.Size = UDim2.new(1, -16, 0, 34)
        box.Position = UDim2.fromOffset(8, y)
        box.BackgroundColor3 = C.card
        box.Parent = body
        corner(box, 8)
        local buttons = {}
        local n = #options
        local function render(sel)
            for i, b in ipairs(buttons) do
                b.BackgroundColor3 = (i == sel) and C.accent or C.card
                b.TextColor3 = (i == sel) and Color3.new(1, 1, 1) or C.muted
            end
        end
        for i, opt in ipairs(options) do
            local b = Instance.new("TextButton")
            b.Size = UDim2.new(1 / n, -4, 1, -6)
            b.Position = UDim2.new((i - 1) / n, 2, 0, 3)
            b.BackgroundColor3 = C.card
            b.AutoButtonColor = false
            b.Text = opt
            b.Font = Enum.Font.GothamMedium
            b.TextSize = 13
            b.TextColor3 = C.muted
            b.Parent = box
            corner(b, 6)
            buttons[i] = b
            b.Activated:Connect(function()
                render(i)
                onChange(opt)
            end)
        end
        render(initial)
        return render
    end

    local function refreshCircle()
        local d = CFG.FovPixels * 2
        circle.Size = UDim2.fromOffset(d, d)
        circle.Position = UDim2.fromOffset(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    end

    local aimRender
    local function setEnabled(v)
        enabled = v
        aimRender(v)
        dot.BackgroundColor3 = v and C.on or C.off
        circle.Visible = v and touchOnly
        refreshCircle()
    end

    aimRender = makeSwitch(8, "Aim", false, function(v) setEnabled(v) end)
    makeSwitch(46, "Anti-Stun", false, function(v) antiStun = v end)
    makeSwitch(84, "Skip allies", true, function(v) skipAllies = v end)
    makeSegmented(122, { "Silent", "Lock" }, (mode == "Silent") and 1 or 2, function(opt) mode = opt end)
    makeSegmented(160, { "Players", "NPCs", "Both" }, 1, function(opt) targets = opt end)

    -- FOV row
    local fovRow = Instance.new("Frame")
    fovRow.Size = UDim2.new(1, -16, 0, 34)
    fovRow.Position = UDim2.fromOffset(8, 198)
    fovRow.BackgroundColor3 = C.card
    fovRow.Parent = body
    corner(fovRow, 8)

    local fovLbl = Instance.new("TextLabel")
    fovLbl.Size = UDim2.new(1, -80, 1, 0)
    fovLbl.Position = UDim2.fromOffset(12, 0)
    fovLbl.BackgroundTransparency = 1
    fovLbl.Font = Enum.Font.GothamMedium
    fovLbl.TextSize = 14
    fovLbl.TextColor3 = C.text
    fovLbl.TextXAlignment = Enum.TextXAlignment.Left
    fovLbl.Parent = fovRow

    local function setFov(v)
        CFG.FovPixels = math.clamp(v, CFG.FovMin, CFG.FovMax)
        fovLbl.Text = "FOV  " .. CFG.FovPixels
        refreshCircle()
    end
    local function stepButton(text, x, delta)
        local b = Instance.new("TextButton")
        b.Size = UDim2.fromOffset(30, 26)
        b.Position = UDim2.new(1, x, 0.5, -13)
        b.BackgroundColor3 = C.cardHi
        b.Text = text
        b.Font = Enum.Font.GothamBold
        b.TextSize = 16
        b.TextColor3 = C.text
        b.Parent = fovRow
        corner(b, 6)
        b.Activated:Connect(function() setFov(CFG.FovPixels + delta) end)
    end
    stepButton("-", -72, -CFG.FovStep)
    stepButton("+", -38, CFG.FovStep)
    setFov(CFG.FovPixels)

    makeSwitch(236, "Player ESP", false, function(v) espOn = v end)

    -- Collapse / expand
    local collapsed = false
    chevron.Activated:Connect(function()
        collapsed = not collapsed
        body.Visible = not collapsed
        chevron.Text = collapsed and ">" or "v"
        win.Size = UDim2.fromOffset(WIN_W, collapsed and TITLE_H or (TITLE_H + BODY_H))
    end)

    -- Drag the window by its title bar
    do
        local dragging, startInput, startPos, startWin = false, nil, nil, nil
        titleBar.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch
                or input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging, startInput = true, input
                startPos = Vector2.new(input.Position.X, input.Position.Y)
                startWin = win.AbsolutePosition
            end
        end)
        UIS.InputChanged:Connect(function(input)
            if dragging and (input == startInput or input.UserInputType == Enum.UserInputType.MouseMovement) then
                local delta = Vector2.new(input.Position.X, input.Position.Y) - startPos
                local p, vp = startWin + delta, cam.ViewportSize
                win.Position = UDim2.fromOffset(
                    math.clamp(p.X, 0, vp.X - win.AbsoluteSize.X),
                    math.clamp(p.Y, 0, vp.Y - win.AbsoluteSize.Y))
            end
        end)
        UIS.InputEnded:Connect(function(input)
            if dragging and (input == startInput or input.UserInputType == Enum.UserInputType.MouseButton1) then
                dragging = false
            end
        end)
    end

    mountGui(gui)

    if UIS.KeyboardEnabled then
        UIS.InputBegan:Connect(function(input, processed)
            if not processed and input.KeyCode == CFG.ToggleKey then setEnabled(not enabled) end
        end)
    end

    -- Target is re-picked every frame in both modes.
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
frame.Size = UDim2.fromOffset(280, 160)
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.Position = UDim2.fromScale(0.5, 0.4)
frame.BackgroundColor3 = C.bg
frame.Parent = keyGui
corner(frame, 14)
local frameStroke = Instance.new("UIStroke")
frameStroke.Color, frameStroke.Transparency = C.cardHi, 0.2
frameStroke.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundTransparency = 1
title.Text = "Enter key"
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextColor3 = C.text
title.Parent = frame

local box = Instance.new("TextBox")
box.Size = UDim2.new(1, -32, 0, 38)
box.Position = UDim2.fromOffset(16, 48)
box.PlaceholderText = "Key"
box.PlaceholderColor3 = C.muted
box.Text = ""
box.ClearTextOnFocus = false
box.Font = Enum.Font.GothamMedium
box.TextSize = 15
box.TextColor3 = C.text
box.BackgroundColor3 = C.card
box.Parent = frame
corner(box, 8)

local submit = Instance.new("TextButton")
submit.Size = UDim2.new(1, -32, 0, 38)
submit.Position = UDim2.fromOffset(16, 100)
submit.Text = "Submit"
submit.Font = Enum.Font.GothamBold
submit.TextSize = 15
submit.TextColor3 = Color3.new(1, 1, 1)
submit.BackgroundColor3 = C.accent
submit.Parent = frame
corner(submit, 8)

local function trySubmit()
    if box.Text == KEY then
        if typeof(writefile) == "function" then pcall(writefile, KEY_FILE, KEY) end
        keyGui:Destroy()
        start()
    else
        title.Text, title.TextColor3 = "Wrong key", C.bad
    end
end
submit.Activated:Connect(trySubmit)
box.FocusLost:Connect(function(enter) if enter then trySubmit() end end)
mountGui(keyGui)
