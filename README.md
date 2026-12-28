--[[
  syndicate.free — key gate + faced loader + skinchanger/visual tabs
  veta edition: key check gates the whole script via `if`. paste faced inside the block.
]]

local KEY_CODE = "GHTR259259223H42"
local KEY_LINK = "https://work.ink/2nN9/ebe02e73-1fd9-4c31-9d2b-18bb4d602b9e"

-- ============ KEY GATE ============
-- returns true if key valid, false if user closed/gave up.
-- cached across re-executions via getgenv()._e4l_key_ok.
local function runKeyGate()
    if getgenv()._e4l_key_ok then return true end

    local sg = Instance.new("ScreenGui")
    sg.Name = "e4l_KeySystem"
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = (gethui and gethui()) or game:GetService("CoreGui")

    local bg = Instance.new("Frame")
    bg.Size = UDim2.new(0, 420, 0, 226)
    bg.Position = UDim2.new(0.5, -210, 0.5, -113)
    bg.BackgroundColor3 = Color3.fromRGB(24, 23, 22)
    bg.BorderSizePixel = 0
    bg.Parent = sg
    Instance.new("UICorner", bg).CornerRadius = UDim.new(0, 8)
    local bgStroke = Instance.new("UIStroke", bg)
    bgStroke.Color = Color3.fromRGB(48, 44, 40)
    bgStroke.Thickness = 1.5
    bgStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    local title = Instance.new("TextLabel", bg)
    title.Size = UDim2.new(1, -40, 0, 28)
    title.Position = UDim2.new(0, 20, 0, 16)
    title.BackgroundTransparency = 1
    title.Text = "syndicate.free — key required"
    title.Font = Enum.Font.GothamMedium
    title.TextSize = 16
    title.TextColor3 = Color3.fromRGB(232, 222, 210)
    title.TextXAlignment = Enum.TextXAlignment.Left

    local sub = Instance.new("TextLabel", bg)
    sub.Size = UDim2.new(1, -40, 0, 16)
    sub.Position = UDim2.new(0, 20, 0, 44)
    sub.BackgroundTransparency = 1
    sub.Text = "copy the link, get the key, paste below"
    sub.Font = Enum.Font.Gotham
    sub.TextSize = 12
    sub.TextColor3 = Color3.fromRGB(148, 138, 128)
    sub.TextXAlignment = Enum.TextXAlignment.Left

    local linkBtn = Instance.new("TextButton", bg)
    linkBtn.Size = UDim2.new(1, -40, 0, 34)
    linkBtn.Position = UDim2.new(0, 20, 0, 72)
    linkBtn.BackgroundColor3 = Color3.fromRGB(38, 34, 30)
    linkBtn.BorderSizePixel = 0
    linkBtn.Text = "click to copy key link"
    linkBtn.Font = Enum.Font.GothamMedium
    linkBtn.TextSize = 12
    linkBtn.TextColor3 = Color3.fromRGB(200, 188, 174)
    linkBtn.AutoButtonColor = false
    Instance.new("UICorner", linkBtn).CornerRadius = UDim.new(0, 5)
    local linkStroke = Instance.new("UIStroke", linkBtn)
    linkStroke.Color = Color3.fromRGB(60, 54, 48)
    linkStroke.Thickness = 1
    linkBtn.MouseButton1Click:Connect(function()
        if setclipboard then setclipboard(KEY_LINK) elseif toclipboard then toclipboard(KEY_LINK) end
        linkBtn.Text = "copied"
        task.wait(1.5)
        linkBtn.Text = "click to copy key link"
    end)
    linkBtn.MouseEnter:Connect(function() linkBtn.BackgroundColor3 = Color3.fromRGB(48, 42, 36) end)
    linkBtn.MouseLeave:Connect(function() linkBtn.BackgroundColor3 = Color3.fromRGB(38, 34, 30) end)

    local box = Instance.new("TextBox", bg)
    box.Size = UDim2.new(1, -40, 0, 36)
    box.Position = UDim2.new(0, 20, 0, 116)
    box.BackgroundColor3 = Color3.fromRGB(18, 16, 14)
    box.BorderSizePixel = 0
    box.Text = ""
    box.PlaceholderText = "paste key here"
    box.PlaceholderColor3 = Color3.fromRGB(90, 84, 78)
    box.Font = Enum.Font.Code
    box.TextSize = 14
    box.TextColor3 = Color3.fromRGB(230, 220, 208)
    box.ClearTextOnFocus = false
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 5)
    local boxStroke = Instance.new("UIStroke", box)
    boxStroke.Color = Color3.fromRGB(52, 46, 40)
    boxStroke.Thickness = 1

    local submit = Instance.new("TextButton", bg)
    submit.Size = UDim2.new(1, -40, 0, 34)
    submit.Position = UDim2.new(0, 20, 0, 162)
    submit.BackgroundColor3 = Color3.fromRGB(184, 92, 54)
    submit.BorderSizePixel = 0
    submit.Text = "submit"
    submit.Font = Enum.Font.GothamBold
    submit.TextSize = 13
    submit.TextColor3 = Color3.fromRGB(250, 244, 236)
    submit.AutoButtonColor = false
    Instance.new("UICorner", submit).CornerRadius = UDim.new(0, 5)

    local status = Instance.new("TextLabel", bg)
    status.Size = UDim2.new(1, -40, 0, 14)
    status.Position = UDim2.new(0, 20, 0, 202)
    status.BackgroundTransparency = 1
    status.Text = ""
    status.Font = Enum.Font.Gotham
    status.TextSize = 11
    status.TextColor3 = Color3.fromRGB(200, 92, 92)
    status.TextXAlignment = Enum.TextXAlignment.Left

    local dragging, dragStart, startPos
    title.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true; dragStart = i.Position; startPos = bg.Position
            i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    game:GetService("UserInputService").InputChanged:Connect(function(i)
        if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then
            local d = i.Position - dragStart
            bg.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)

    local result = false
    local function trySubmit()
        local code = box.Text:gsub("%s+", "")
        if code == KEY_CODE then
            result = true
            getgenv()._e4l_key_ok = true
            status.TextColor3 = Color3.fromRGB(140, 196, 132)
            status.Text = "key accepted — loading"
            task.wait(0.4)
            sg:Destroy()
        else
            status.Text = "invalid key"
            boxStroke.Color = Color3.fromRGB(180, 70, 70)
            task.wait(0.25)
            boxStroke.Color = Color3.fromRGB(52, 46, 40)
        end
    end
    submit.MouseButton1Click:Connect(trySubmit)
    box.FocusLost:Connect(function(enter) if enter then trySubmit() end end)

    while not result do task.wait(0.1) end
    return true
end

-- ============ THE GATE ============
if not runKeyGate() then return end

-- ============ TAB INJECTION (runs after gate passes) ============
local menuCreated = false

local function addE4lTabs(menu)
    local lp = game:GetService("Players").LocalPlayer

    -- SKINCHANGER
    local skinTab = menu:Tab("Skinchanger")
    local skinL = skinTab:Section("Character")
    local skinR = skinTab:Section("Appearance", "right")

    skinL:Toggle({
        title = "god mode", default = false,
        callback = function(on)
            local c = lp.Character
            if c and c:FindFirstChild("Humanoid") then
                c.Humanoid.MaxHealth = on and math.huge or 100
                if on then c.Humanoid.Health = math.huge end
            end
        end,
    })
    skinL:Toggle({
        title = "infinite jump", default = false,
        callback = function(on)
            if getgenv()._e4l_ijump then getgenv()._e4l_ijump:Disconnect(); getgenv()._e4l_ijump = nil end
            if on then
                getgenv()._e4l_ijump = game:GetService("UserInputService").JumpRequest:Connect(function()
                    local c = lp.Character
                    if c and c:FindFirstChild("Humanoid") then c.Humanoid:ChangeState("Jumping") end
                end)
            end
        end,
    })
    skinL:Button({
        title = "reset character",
        callback = function()
            local c = lp.Character
            if c and c:FindFirstChild("Humanoid") then c.Humanoid.Health = 0 end
        end,
    })
    skinR:Colorpicker({
        title = "body color", default = Color3.fromRGB(230, 220, 208),
        callback = function(color)
            local c = lp.Character
            if not c then return end
            local bc = c:FindFirstChildOfClass("BodyColors")
            if not bc then return end
            bc.HeadColor3 = color; bc.TorsoColor3 = color
            bc["Right ArmColor3"] = color; bc["Left ArmColor3"] = color
            bc["Right LegColor3"] = color; bc["Left LegColor3"] = color
        end,
    })
    skinR:Colorpicker({
        title = "self highlight", default = Color3.fromRGB(184, 92, 54),
        callback = function(color)
            local c = lp.Character
            if not c then return end
            local h = c:FindFirstChild("e4l_self")
            if not h then
                h = Instance.new("Highlight", c); h.Name = "e4l_self"; h.Adornee = c
            end
            h.FillColor = color; h.OutlineColor = Color3.fromRGB(250, 240, 230); h.FillTransparency = 0.65
        end,
    })

    -- VISUAL
    local visTab = menu:Tab("Visual")
    local visL = visTab:Section("Player ESP")
    local visR = visTab:Section("Environment", "right")

    local highlights = {}
    local espColor = Color3.fromRGB(220, 110, 60)
    local function clearESP()
        for _, h in pairs(highlights) do if h and h.Parent then h:Destroy() end end
        highlights = {}
    end
    visL:Toggle({
        title = "player highlight", default = false,
        callback = function(on)
            clearESP()
            if not on then return end
            for _, p in ipairs(game:GetService("Players"):GetPlayers()) do
                if p ~= lp and p.Character then
                    local h = Instance.new("Highlight")
                    h.Adornee = p.Character
                    h.FillColor = espColor
                    h.OutlineColor = Color3.fromRGB(250, 235, 220)
                    h.FillTransparency = 0.65
                    h.Parent = p.Character
                    highlights[p] = h
                end
            end
        end,
    })
    visL:Colorpicker({
        title = "esp color", default = espColor,
        callback = function(color)
            espColor = color
            for _, h in pairs(highlights) do if h and h.Parent then h.FillColor = color end end
        end,
    })
    visR:Toggle({
        title = "fullbright", default = false,
        callback = function(on)
            local L = game:GetService("Lighting")
            if on then
                getgenv()._e4l_old_l = { Brightness = L.Brightness, ClockTime = L.ClockTime, FogEnd = L.FogEnd }
                L.Brightness = 2; L.ClockTime = 14; L.FogEnd = 1e6
            else
                local o = getgenv()._e4l_old_l
                if o then L.Brightness = o.Brightness; L.ClockTime = o.ClockTime; L.FogEnd = o.FogEnd end
            end
        end,
    })
    visR:Toggle({
        title = "no fog", default = false,
        callback = function(on)
            game:GetService("Lighting").FogEnd = on and 1e6 or 100000
        end,
    })
    visR:Toggle({
        title = "xray lighting", default = false,
        callback = function(on)
            game:GetService("Lighting").Ambient = on and Color3.fromRGB(180, 180, 180) or Color3.fromRGB(70, 70, 70)
        end,
    })
end

-- ============ HOOK uishit.Create ============
do
    local g = getgenv()
    local mt = getmetatable(g) or {}
    local origNI = mt.__newindex
    mt.__newindex = function(t, k, v)
        if k == "uishit" and type(v) == "table" then
            if origNI then origNI(t, k, v) else rawset(t, k, v) end
            local umt = getmetatable(v) or {}
            local origUNI = umt.__newindex
            umt.__newindex = function(ut, uk, uv)
                if uk == "Create" and type(uv) == "function" then
                    rawset(ut, uk, function(self, opts)
                        menuCreated = true
                        local menu = uv(self, opts)
                        pcall(addE4lTabs, menu)
                        return menu
                    end)
                else
                    if origUNI then origUNI(ut, uk, uv) else rawset(ut, uk, uv) end
                end
            end
            setmetatable(v, umt)
        else
            if origNI then origNI(t, k, v) else rawset(t, k, v) end
        end
    end
    pcall(setmetatable, g, mt)
end

-- fallback: if faced didn't auto-create the menu, do it ourselves
task.spawn(function()
    task.wait(2)
    if menuCreated then return end
    local u = getgenv().uishit
    if u and type(u.Create) == "function" then
        pcall(function() u:Create({title = "syndicate.free"}) end)
    end
end)

-- ============================================================
-- >>> PASTE THE ENTIRE faced.txt BELOW THIS LINE <<<
-- every line of it, from "local function e4l44gant77()" to the
-- final "e4l44gant77()" call. nothing above this line needs
-- touching. key gate already passed by the time you get here.
-- ============================================================
