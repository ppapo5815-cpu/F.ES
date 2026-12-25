-- ============================================
-- 🔥 DEADPOOL-DEV 1.0 | COMPLETO + VOLANTE V41 + SNAP CAR ESTABLE + LINE YINYANG + FOV HEX RGB
-- 1-Inicio | 2-Aimbot | 3-Visuales | 4-Character | 5-Vehicle | 6-Shop | 7-Configuracion
-- Presiona G para abrir/cerrar.
-- ============================================

do
    local env = (type(getgenv) == "function" and getgenv()) or _G
    env.DEADPOOL_HUB_LOADING = false
    env.DEADPOOL_HUB_SESSION = (env.DEADPOOL_HUB_SESSION or 0) + 1
    local sessionId = env.DEADPOOL_HUB_SESSION
    env.DEADPOOL_HUB_LOADING = true

    local Players = game:GetService("Players")
    local MarketplaceService = game:GetService("MarketplaceService")
    local TweenService = game:GetService("TweenService")
    local RunService = game:GetService("RunService")
    local HttpService = game:GetService("HttpService")
    local UserInputService = game:GetService("UserInputService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local Debris = game:GetService("Debris")
    local Workspace = game:GetService("Workspace")
    local CoreGui = game:GetService("CoreGui")

    local player = Players.LocalPlayer
    if not player then
        Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
        player = Players.LocalPlayer
    end
    local playerGui = player:WaitForChild("PlayerGui")

    local GREEN_TEXT = Color3.fromRGB(16, 128, 64)
    local GREEN_ACCENT = Color3.fromRGB(34, 197, 94)
    local WHITE_BG = Color3.fromRGB(255, 255, 255)
    local RED_ACCENT = Color3.fromRGB(220, 38, 38)
    local RED_DARK = Color3.fromRGB(69, 10, 14)
    local GOLD_METALLIC = Color3.fromRGB(228, 175, 38)
    local GOLD_METALLIC_DARK = Color3.fromRGB(62, 42, 6)

    local function isSessionActive()
        return env.DEADPOOL_HUB_SESSION == sessionId
    end
    local function cleanupHub()
        env.DEADPOOL_HUB_LOADING = false
    end

    local okMain, errMain = pcall(function()
        -- Bloqueo por juego (bypass activo para evitar kick antes de la intro)
        local ALLOWED_PLACE_IDS, ALLOWED_GAME_IDS = {}, {}
        local BYPASS_KICK_FOR_DEBUG = true
        local function matchesBlockSpinName(name)
            if type(name) ~= "string" then return false end
            local lower = string.lower(name)
            if string.find(lower, "block spin", 1, true) or string.find(lower, "giro de bloques", 1, true)
                or string.find(lower, "blockspin", 1, true) then return true end
            local hasBlock = string.find(lower, "block", 1, true) or string.find(lower, "bloque", 1, true)
            local hasSpin = string.find(lower, "spin", 1, true) or string.find(lower, "giro", 1, true)
            return (hasBlock and hasSpin) == true
        end
        local function isBlockSpinGame()
            if BYPASS_KICK_FOR_DEBUG then return true end
            for _, id in ipairs(ALLOWED_PLACE_IDS) do if game.PlaceId == id then return true end end
            for _, id in ipairs(ALLOWED_GAME_IDS) do if game.GameId == id then return true end end
            local ok, info = pcall(function() return MarketplaceService:GetProductInfo(game.PlaceId, Enum.InfoType.Asset) end)
            if ok and type(info) == "table" and matchesBlockSpinName(info.Name) then return true end
            if Workspace and matchesBlockSpinName(Workspace.Name) then return true end
            return false
        end
        if not isBlockSpinGame() then
            cleanupHub()
            pcall(function() player:Kick("Error 267: SCRIPT BLOCK SPIN") end)
            return
        end

        -- INTRO
        local function createGraffitiWord(parent, text, yScale, heightPx, strokeColor, gradColors)
            local holder = Instance.new("Frame")
            holder.AnchorPoint = Vector2.new(0.5, 0.5)
            holder.Position = UDim2.fromScale(0.5, yScale)
            holder.Size = UDim2.new(0.96, 0, 0, heightPx)
            holder.BackgroundTransparency = 1
            holder.ClipsDescendants = true
            holder.Parent = parent
            local offsets = { Vector2.new(-3,-2), Vector2.new(3,-2), Vector2.new(-3,2), Vector2.new(3,2), Vector2.new(0,-4), Vector2.new(0,4) }
            local shadowLabels = {}
            for _, off in ipairs(offsets) do
                local sh = Instance.new("TextLabel")
                sh.Size = UDim2.fromScale(1, 1)
                sh.Position = UDim2.fromOffset(off.X, off.Y)
                sh.BackgroundTransparency = 1
                sh.Font = Enum.Font.Arcade
                sh.TextScaled = true
                sh.TextColor3 = strokeColor
                sh.TextTransparency = 1
                sh.Text = text
                sh.Parent = holder
                table.insert(shadowLabels, sh)
            end
            local mainLbl = Instance.new("TextLabel")
            mainLbl.Size = UDim2.fromScale(1, 1)
            mainLbl.BackgroundTransparency = 1
            mainLbl.Font = Enum.Font.GothamBlack
            mainLbl.TextScaled = true
            mainLbl.TextColor3 = WHITE_BG
            mainLbl.TextTransparency = 1
            mainLbl.Text = text
            mainLbl.Parent = holder
            local grad = Instance.new("UIGradient")
            grad.Color = gradColors
            grad.Rotation = 90
            grad.Parent = mainLbl
            return holder, mainLbl, shadowLabels, grad
        end

        local function playIntroAndPrompt()
            local parentGui = nil
            pcall(function() parentGui = (gethui and gethui()) or CoreGui end)
            if not parentGui then parentGui = playerGui end
            for _, container in ipairs({ CoreGui, playerGui, parentGui }) do
                if container then
                    local old = container:FindFirstChild("DEADPOOL_Intro_Gui")
                    if old then pcall(function() old:Destroy() end) end
                end
            end
            local gui = Instance.new("ScreenGui")
            gui.Name = "DEADPOOL_Intro_Gui"
            gui.ResetOnSpawn = false
            gui.IgnoreGuiInset = true
            gui.DisplayOrder = 999999
            gui.Parent = parentGui
            local bg = Instance.new("Frame")
            bg.Size = UDim2.fromScale(1, 1)
            bg.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            bg.BorderSizePixel = 0
            bg.Parent = gui
            local darkGrad = ColorSequence.new({
                ColorSequenceKeypoint.new(0.0, Color3.fromRGB(35, 36, 40)),
                ColorSequenceKeypoint.new(0.5, Color3.fromRGB(115, 118, 126)),
                ColorSequenceKeypoint.new(1.0, Color3.fromRGB(25, 26, 30)),
            })
            local chromeGrad = ColorSequence.new({
                ColorSequenceKeypoint.new(0.0, Color3.fromRGB(45, 48, 54)),
                ColorSequenceKeypoint.new(0.25, Color3.fromRGB(215, 220, 230)),
                ColorSequenceKeypoint.new(0.5, WHITE_BG),
                ColorSequenceKeypoint.new(0.75, Color3.fromRGB(120, 125, 135)),
                ColorSequenceKeypoint.new(1.0, Color3.fromRGB(40, 42, 48)),
            })
            local vargasHolder, vargasMain, vargasShadows, vargasGrad = createGraffitiWord(bg, "DEADPOOL-DEV", 0.46, 92, Color3.fromRGB(12, 12, 14), darkGrad)

            -- "1.0" encerrado en verde
            local versionBadge = Instance.new("Frame")
            versionBadge.AnchorPoint = Vector2.new(0.5, 0.5)
            versionBadge.Position = UDim2.fromScale(0.5, 0.54)
            versionBadge.Size = UDim2.fromOffset(88, 30)
            versionBadge.BackgroundColor3 = Color3.fromRGB(12, 34, 21)
            versionBadge.BackgroundTransparency = 1
            versionBadge.Parent = bg
            Instance.new("UICorner", versionBadge).CornerRadius = UDim.new(0, 8)
            local versionStroke = Instance.new("UIStroke", versionBadge)
            versionStroke.Color = GREEN_ACCENT
            versionStroke.Thickness = 2
            versionStroke.Transparency = 1
            local versionLbl = Instance.new("TextLabel", versionBadge)
            versionLbl.Size = UDim2.fromScale(1, 1)
            versionLbl.BackgroundTransparency = 1
            versionLbl.Font = Enum.Font.GothamBlack
            versionLbl.TextSize = 15
            versionLbl.TextColor3 = GREEN_ACCENT
            versionLbl.TextTransparency = 1
            versionLbl.Text = "1.0"

            local aimHolder, aimMain, aimShadows, aimGrad = createGraffitiWord(bg, "AIMBOT", 0.44, 115, Color3.fromRGB(18, 18, 22), chromeGrad)
            aimHolder.Visible = false
            local subLbl = Instance.new("TextLabel")
            subLbl.AnchorPoint = Vector2.new(0.5, 0.5)
            subLbl.Position = UDim2.fromScale(0.5, 0.58)
            subLbl.Size = UDim2.new(0.9, 0, 0, 32)
            subLbl.BackgroundTransparency = 1
            subLbl.Font = Enum.Font.GothamMedium
            subLbl.TextSize = 18
            subLbl.TextColor3 = GREEN_ACCENT
            subLbl.TextTransparency = 1
            subLbl.Text = "S I L E N T   A G G R E S S I V E"
            subLbl.Parent = bg
            local skipBtn = Instance.new("TextButton")
            skipBtn.AnchorPoint = Vector2.new(1, 0)
            skipBtn.Position = UDim2.new(1, -20, 0, 24)
            skipBtn.Size = UDim2.fromOffset(92, 32)
            skipBtn.BackgroundColor3 = WHITE_BG
            skipBtn.TextColor3 = GREEN_TEXT
            skipBtn.Font = Enum.Font.GothamBold
            skipBtn.TextSize = 12
            skipBtn.Text = "Saltar"
            skipBtn.Parent = bg
            Instance.new("UICorner", skipBtn).CornerRadius = UDim.new(0, 6)
            local choiceBox = Instance.new("Frame")
            choiceBox.AnchorPoint = Vector2.new(0.5, 0.5)
            choiceBox.Position = UDim2.fromScale(0.5, 0.74)
            choiceBox.Size = UDim2.fromOffset(330, 52)
            choiceBox.BackgroundTransparency = 1
            choiceBox.Visible = false
            choiceBox.Parent = bg
            local layout = Instance.new("UIListLayout", choiceBox)
            layout.FillDirection = Enum.FillDirection.Horizontal
            layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
            layout.Padding = UDim.new(0, 16)
            local continuarBtn = Instance.new("TextButton")
            continuarBtn.Size = UDim2.fromOffset(148, 46)
            continuarBtn.BackgroundColor3 = GREEN_TEXT
            continuarBtn.TextColor3 = WHITE_BG
            continuarBtn.Font = Enum.Font.GothamBold
            continuarBtn.TextSize = 15
            continuarBtn.Text = "Continuar"
            continuarBtn.Parent = choiceBox
            Instance.new("UICorner", continuarBtn).CornerRadius = UDim.new(0, 8)
            local cancelarBtn = Instance.new("TextButton")
            cancelarBtn.Size = UDim2.fromOffset(148, 46)
            cancelarBtn.BackgroundColor3 = Color3.fromRGB(185, 35, 45)
            cancelarBtn.TextColor3 = WHITE_BG
            cancelarBtn.Font = Enum.Font.GothamBold
            cancelarBtn.TextSize = 15
            cancelarBtn.Text = "Cancelar"
            cancelarBtn.Parent = choiceBox
            Instance.new("UICorner", cancelarBtn).CornerRadius = UDim.new(0, 8)
            local skipped, finished = false, false
            skipBtn.MouseButton1Click:Connect(function() skipped = true end)
            local function setWordTransparency(mainLbl, shadows, t)
                mainLbl.TextTransparency = t
                for _, sh in ipairs(shadows) do sh.TextTransparency = math.clamp(t + 0.15, 0, 1) end
            end
            local animDone = false
            task.spawn(function()
                for i = 1, 12 do
                    if skipped or finished then break end
                    local t = 1 - (i / 12)
                    setWordTransparency(vargasMain, vargasShadows, t)
                    versionBadge.BackgroundTransparency = math.clamp(0.15 + t * 0.85, 0.15, 1)
                    versionStroke.Transparency = t
                    versionLbl.TextTransparency = t
                    task.wait(0.08)
                end
                task.wait(1.2)
                for i = 1, 10 do
                    if skipped or finished then break end
                    local t = i / 10
                    setWordTransparency(vargasMain, vargasShadows, t)
                    versionBadge.BackgroundTransparency = math.clamp(0.15 + t * 0.85, 0.15, 1)
                    versionStroke.Transparency = t
                    versionLbl.TextTransparency = t
                    task.wait(0.06)
                end
                vargasHolder.Visible = false
                versionBadge.Visible = false
                if finished then return end
                aimHolder.Visible = true
                for i = 1, 12 do if skipped or finished then break end setWordTransparency(aimMain, aimShadows, 1 - (i / 12)) task.wait(0.07) end
                TweenService:Create(subLbl, TweenInfo.new(0.6), { TextTransparency = 0.05 }):Play()
                task.wait(1.8)
                animDone = true
            end)
            local shimmerConn = RunService.RenderStepped:Connect(function()
                if finished then return end
                local offset = math.sin(os.clock() * 2.2) * 0.35
                aimGrad.Offset = Vector2.new(offset, 0)
                vargasGrad.Offset = Vector2.new(-offset, 0)
            end)
            while not animDone and not skipped do task.wait(0.05) end
            vargasHolder.Visible = false
            versionBadge.Visible = false
            aimHolder.Visible = true
            setWordTransparency(aimMain, aimShadows, 0)
            subLbl.TextTransparency = 0.05
            skipBtn.Visible = false
            choiceBox.Visible = true
            local decision = nil
            continuarBtn.MouseButton1Click:Connect(function() decision = true end)
            cancelarBtn.MouseButton1Click:Connect(function() decision = false end)
            while decision == nil do task.wait(0.05) end
            finished = true
            if shimmerConn then shimmerConn:Disconnect() end
            gui:Destroy()
            return decision
        end

        if not env.DEADPOOL_INTRO_PLAYED then
            env.DEADPOOL_INTRO_PLAYED = true
            if not playIntroAndPrompt() then
                env.DEADPOOL_INTRO_PLAYED = false
                cleanupHub()
                return
            end
        end

        -- Base
        local Remotes = ReplicatedStorage:WaitForChild("Remotes")
        local r = player
        local s = r.Character or r.CharacterAdded:Wait()
        local u = s:WaitForChild("HumanoidRootPart")
        local y = Workspace.CurrentCamera
        local z = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled

        local bgImage = "https://cdn.discordapp.com/attachments/1556410637523886082/1570272193827307621/IMG_2995.png"

        local hasDrawing = (typeof(Drawing) == "table" or typeof(Drawing) == "userdata") and type(Drawing.new) == "function"
        local function safeDrawingNew(kind)
            if not hasDrawing then return nil end
            local ok, obj = pcall(Drawing.new, kind)
            return ok and obj or nil
        end

        local function loadWindUI()
            local ok1, res1 = pcall(function()
                return loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
            end)
            if ok1 and res1 then return res1 end
            local ok2, res2 = pcall(function()
                return loadstring(game:HttpGet("https://raw.githubusercontent.com/Footagesus/WindUI/main/source.lua"))()
            end)
            if ok2 and res2 then return res2 end
            return nil
        end

        local function safeSetControl(ctrl, value)
            if not ctrl then return end
            pcall(function()
                if type(ctrl.Set) == "function" then ctrl:Set(value)
                elseif type(ctrl.Select) == "function" then ctrl:Select(value) end
            end)
        end

        local A = loadWindUI()
        if not A then
            A = { CreateWindow = function() return { Tab = function() return { Section = function() end, Toggle = function() end, Slider = function() end, Button = function() end, Input = function() return {} end, Paragraph = function() end, Divider = function() end, Dropdown = function() end } end, ConfigManager = { CreateConfig = function() return { Register = function() end, Save = function() end, Load = function() end } end }, Notify = function() end, Toggle = function() end, SetVisible = function() end, Visible = true } end, Notify = function() end }
        end

        local B = A and A.CreateWindow and A:CreateWindow({
            Title = "DEADPOOL-DEV [1.0]",
            Icon = bgImage,
            Author = "DEADPOOL-DEV 1.0",
            Folder = "DEADPOOL_DEV_Configs",
            Size = UDim2.fromOffset(650, 420),
            Theme = "Light",
            BackgroundImage = bgImage,
            BackgroundTransparency = 0.12,
            Transparent = false,
            Resizable = true,
            KeyCode = Enum.KeyCode.G
        }) or { Tab = function() return { Section = function() end, Toggle = function() end, Slider = function() end, Button = function() end, Input = function() return {} end, Paragraph = function() end, Divider = function() end, Dropdown = function() end } end, ConfigManager = { CreateConfig = function() return { Register = function() end, Save = function() end, Load = function() end } end } }

        if B and B.EditOpenButton then
            pcall(function()
                B:EditOpenButton({ Title = "DEADPOOL-DEV", Icon = bgImage, CornerRadius = UDim.new(0, 16), StrokeThickness = 2.5, Color = ColorSequence.new(GREEN_TEXT, GREEN_ACCENT), OnlyMobile = false, Enabled = true, Draggable = true })
                B:Tag({ Title = "1.0", Icon = bgImage, Color = GREEN_ACCENT, Radius = 13 })
            end)
        end

        local D = B.ConfigManager:CreateConfig("DEADPOOLDEVConfig")

        local E; pcall(function() E = Remotes:WaitForChild("Send", 5) end)
        local G, H, I, F, BallRGB, OptimizeMode = false, 150, nil, false, true, false
        local LineSilEnabled = false
        local FovShapeMode = "Hexagon"

        -- FOV + LINE YINYANG GUI
        local fovGui = Instance.new("ScreenGui")
        fovGui.Name = "DEADPOOL_FOV_Gui"
        fovGui.ResetOnSpawn = false
        fovGui.IgnoreGuiInset = true
        fovGui.DisplayOrder = 9999
        pcall(function() fovGui.Parent = (gethui and gethui()) or CoreGui end)
        if not fovGui.Parent then fovGui.Parent = playerGui end

        local mobileStroke, J
        if not z then
            J = safeDrawingNew("Circle")
            if J then
                J.Color = Color3.fromRGB(255, 230, 0); J.Thickness = 2.2; J.NumSides = 64
                J.Filled = false; J.Transparency = 1; J.Radius = H; J.Visible = false
            end
        else
            J = Instance.new("Frame")
            J.Size = UDim2.fromOffset(H * 2, H * 2); J.AnchorPoint = Vector2.new(0.5, 0.5)
            J.Position = UDim2.fromScale(0.5, 0.5); J.BackgroundTransparency = 1; J.Visible = false
            J.Parent = fovGui
            Instance.new("UICorner", J).CornerRadius = UDim.new(1, 0)
            mobileStroke = Instance.new("UIStroke", J)
            mobileStroke.Color = Color3.fromRGB(255, 230, 0); mobileStroke.Thickness = 2.4; mobileStroke.Transparency = 0.08
        end

        local hexLinesDrawing = nil
        if hasDrawing and not z then
            hexLinesDrawing = {}
            for idx = 1, 6 do
                local ln = safeDrawingNew("Line")
                if ln then ln.Thickness = 2.6; ln.Transparency = 1; ln.Visible = false end
                hexLinesDrawing[idx] = ln
            end
        end

        local hexMobileFrames = {}
        if z then
            for idx = 1, 6 do
                local seg = Instance.new("Frame")
                seg.AnchorPoint = Vector2.new(0.5, 0.5)
                seg.BorderSizePixel = 0
                seg.BackgroundColor3 = WHITE_BG
                seg.Visible = false
                seg.Parent = fovGui
                hexMobileFrames[idx] = seg
            end
        end

        -- Línea Yin-Yang animada fluyendo
        local YINYANG_SEGMENTS = 10
        local lineYinYangShadow = {}
        local lineYinYangSegs = {}
        local lineYinYangHeadOuter, lineYinYangHeadInner = nil, nil
        if hasDrawing and not z then
            for i = 1, YINYANG_SEGMENTS do
                local sh = safeDrawingNew("Line")
                if sh then sh.Color = Color3.fromRGB(12, 12, 16); sh.Thickness = 6.2; sh.Transparency = 0.65; sh.Visible = false end
                lineYinYangShadow[i] = sh

                local ln = safeDrawingNew("Line")
                if ln then ln.Thickness = 3.2; ln.Transparency = 1; ln.Visible = false end
                lineYinYangSegs[i] = ln
            end
            lineYinYangHeadOuter = safeDrawingNew("Circle")
            if lineYinYangHeadOuter then lineYinYangHeadOuter.Color = WHITE_BG; lineYinYangHeadOuter.Thickness = 2.2; lineYinYangHeadOuter.NumSides = 24; lineYinYangHeadOuter.Filled = false; lineYinYangHeadOuter.Radius = 8; lineYinYangHeadOuter.Transparency = 1; lineYinYangHeadOuter.Visible = false end
            lineYinYangHeadInner = safeDrawingNew("Circle")
            if lineYinYangHeadInner then lineYinYangHeadInner.Color = Color3.fromRGB(15, 15, 20); lineYinYangHeadInner.Thickness = 2; lineYinYangHeadInner.NumSides = 16; lineYinYangHeadInner.Filled = true; lineYinYangHeadInner.Radius = 3.5; lineYinYangHeadInner.Transparency = 1; lineYinYangHeadInner.Visible = false end
        end

        local yinYangMobileHolder = Instance.new("Frame")
        yinYangMobileHolder.Name = "DEADPOOL_YinYang_Mobile"
        yinYangMobileHolder.Size = UDim2.fromScale(1, 1)
        yinYangMobileHolder.BackgroundTransparency = 1
        yinYangMobileHolder.Visible = false
        yinYangMobileHolder.ZIndex = 20
        yinYangMobileHolder.Parent = fovGui

        local lineYinYangMobileSegs = {}
        for i = 1, YINYANG_SEGMENTS do
            local seg = Instance.new("Frame")
            seg.AnchorPoint = Vector2.new(0.5, 0.5)
            seg.BorderSizePixel = 0
            seg.BackgroundColor3 = (i % 2 == 0) and WHITE_BG or Color3.fromRGB(18, 18, 24)
            seg.ZIndex = 20
            seg.Parent = yinYangMobileHolder
            local st = Instance.new("UIStroke", seg)
            st.Color = (i % 2 == 0) and Color3.fromRGB(18, 18, 24) or WHITE_BG
            st.Thickness = 1
            lineYinYangMobileSegs[i] = seg
        end

        local lineYinYangHeadMobile = Instance.new("Frame")
        lineYinYangHeadMobile.Name = "DEADPOOL_YinYang_Head"
        lineYinYangHeadMobile.AnchorPoint = Vector2.new(0.5, 0.5)
        lineYinYangHeadMobile.Size = UDim2.fromOffset(16, 16)
        lineYinYangHeadMobile.BackgroundColor3 = WHITE_BG
        lineYinYangHeadMobile.ZIndex = 21
        lineYinYangHeadMobile.Parent = yinYangMobileHolder
        Instance.new("UICorner", lineYinYangHeadMobile).CornerRadius = UDim.new(1, 0)
        local yyDot = Instance.new("Frame", lineYinYangHeadMobile)
        yyDot.AnchorPoint = Vector2.new(0.5, 0.5)
        yyDot.Position = UDim2.fromScale(0.5, 0.5)
        yyDot.Size = UDim2.fromOffset(6, 6)
        yyDot.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
        Instance.new("UICorner", yyDot).CornerRadius = UDim.new(1, 0)

        local function hideLineSilVisuals()
            for i = 1, YINYANG_SEGMENTS do
                if lineYinYangShadow[i] then lineYinYangShadow[i].Visible = false end
                if lineYinYangSegs[i] then lineYinYangSegs[i].Visible = false end
            end
            if lineYinYangHeadOuter then lineYinYangHeadOuter.Visible = false end
            if lineYinYangHeadInner then lineYinYangHeadInner.Visible = false end
            yinYangMobileHolder.Visible = false
        end

        local P, TracerESP = {}, nil
        local HideNameEnabled, SnapEnabled, snapSavedCFrame = false, false, nil
        local InfiniteJumpEnabled, JumpBoostPower = false, 90
        local SpeedEnabled, SpeedValue = false, 28
        local SpinEnabled, SpinSpeed = false, 300
        local autoPickupEnabled, autoPickupRadius = false, 30
        local meleeAuraEnabled, meleeAuraRadius = false, 10
        local espEnabled, invViewerActive, droppedEspActive = false, false, false
        local EnabledSkip = false

        local lastSelfAttackAt = 0
        local function markSelfAttack() lastSelfAttackAt = os.clock() end

        local carSnapEnabled = false
        local carSnapDepth = 65
        local carSnapFloorPart = nil
        local carSnapOriginY = nil
        local carSnapTargetY = nil
        local carSnapGuardUntil = 0
        local carSnapBoxVisible = false
        local setCarSnapUIState = nil
        local ToggleCarSnapBox = nil

        local volanteEnabled = false
        local volanteStarting = false
        local stopVolanteV41 = nil
        local startVolanteV41 = nil

        env.DEADPOOL_HUB_WHEEL_SNAP_BUSY = function() return false end
        env.DEADPOOL_HUB_WHEEL_IS_SNAPPED = function() return (SnapEnabled == true) or (carSnapEnabled == true) end
        env.DEADPOOL_HUB_WHEEL_IN_INTERIOR = function(root) return root and root.Position.Y < 20 end
        env.DEADPOOL_HUB_WHEEL_SPIN_ACTIVE = function() return SpinEnabled == true end

        local fovCycleClock = 0
        local function getMulticolorFovColor(t, segOffset)
            local hue = (t * 0.22 + (segOffset or 0) * 0.08) % 1
            return Color3.fromHSV(hue, 0.92, 1)
        end

        local function isCharacterReady(char)
            if not char then return false end
            local hum = char:FindFirstChildOfClass("Humanoid")
            return hum and hum.Health > 0
        end
        local function isPlayerExcluded(plrName)
            for _, entry in ipairs(P) do
                if entry ~= "" and string.find(string.lower(plrName), string.lower(entry), 1, true) then return true end
            end
            return false
        end
        local function getScreenCenter2D() return Vector2.new(y.ViewportSize.X / 2, y.ViewportSize.Y / 2) end
        local function getClosestTargetToAim()
            local bestPlayer, bestDist = nil, H
            local center = getScreenCenter2D()
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= r and plr.Character and isCharacterReady(plr.Character) then
                    local head = plr.Character:FindFirstChild("Head")
                    if head and head:IsA("BasePart") and not isPlayerExcluded(plr.Name) then
                        local screenPos, onScreen = y:WorldToViewportPoint(head.Position)
                        if onScreen and screenPos.Z > 0 then
                            local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                            if dist <= bestDist then bestDist = dist; bestPlayer = plr end
                        end
                    end
                end
            end
            return bestPlayer
        end
        local function getLocalChestPosition()
            local char = r.Character
            if not char then return nil end
            local chest = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso") or char:FindFirstChild("HumanoidRootPart")
            return chest and chest:IsA("BasePart") and chest.Position or nil
        end

        -- Números de daño flotantes
        local damageGui = Instance.new("ScreenGui")
        damageGui.Name = "DEADPOOL_Damage_Numbers"; damageGui.ResetOnSpawn = false; damageGui.IgnoreGuiInset = true; damageGui.DisplayOrder = 100000
        pcall(function() damageGui.Parent = (gethui and gethui()) or CoreGui end)
        if not damageGui.Parent then damageGui.Parent = playerGui end

        local lastHealthMap, hookedPlayers = {}, {}
        local function spawnDamageNumber(targetChar, amount)
            if not isSessionActive() or not targetChar or amount <= 0 then return end
            if (os.clock() - lastSelfAttackAt) > 2.6 then return end
            local anchor = targetChar:FindFirstChild("Head") or targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChildWhichIsA("BasePart")
            if not anchor then return end
            local bb = Instance.new("BillboardGui"); bb.Name = "Deadpool_Dmg_Popup"; bb.Adornee = anchor; bb.Size = UDim2.fromOffset(120, 40); bb.StudsOffsetWorldSpace = Vector3.new((math.random()-0.5)*2.2, 2.1 + math.random()*0.7, (math.random()-0.5)*1.2); bb.AlwaysOnTop = true; bb.MaxDistance = 2000; bb.Parent = damageGui
            local lbl = Instance.new("TextLabel"); lbl.Size = UDim2.fromScale(1, 1); lbl.BackgroundTransparency = 1; lbl.Font = Enum.Font.GothamBlack; lbl.TextScaled = true; lbl.TextColor3 = GOLD_METALLIC; lbl.Text = "-" .. tostring(math.max(1, math.floor(amount + 0.5))); lbl.Parent = bb
            local grad = Instance.new("UIGradient"); grad.Color = ColorSequence.new({ ColorSequenceKeypoint.new(0.0, Color3.fromRGB(140, 96, 14)), ColorSequenceKeypoint.new(0.35, Color3.fromRGB(255, 232, 130)), ColorSequenceKeypoint.new(0.6, Color3.fromRGB(212, 158, 28)), ColorSequenceKeypoint.new(1.0, Color3.fromRGB(115, 76, 10)) }); grad.Rotation = 90; grad.Parent = lbl
            local stroke = Instance.new("UIStroke"); stroke.Color = GOLD_METALLIC_DARK; stroke.Thickness = 2.4; stroke.Parent = lbl
            TweenService:Create(bb, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { StudsOffsetWorldSpace = bb.StudsOffsetWorldSpace + Vector3.new(0, 2.4, 0) }):Play()
            TweenService:Create(lbl, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { TextTransparency = 1 }):Play()
            TweenService:Create(stroke, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { Transparency = 1 }):Play()
            Debris:AddItem(bb, 0.85)
        end
        local function hookPlayerHealthForDamage(plr)
            if plr == r or hookedPlayers[plr] then return end
            hookedPlayers[plr] = true
            local function attachChar(char)
                local hum = char:WaitForChild("Humanoid", 15)
                if not hum or not isSessionActive() then return end
                lastHealthMap[plr] = hum.Health
                hum.HealthChanged:Connect(function(newHp)
                    if not isSessionActive() then return end
                    local prevHp = lastHealthMap[plr]; lastHealthMap[plr] = newHp
                    if type(prevHp) == "number" and newHp < prevHp then spawnDamageNumber(char, prevHp - newHp) end
                end)
            end
            if plr.Character then task.spawn(attachChar, plr.Character) end
            plr.CharacterAdded:Connect(function(ch) if isSessionActive() then task.spawn(attachChar, ch) end end)
        end
        for _, plr in ipairs(Players:GetPlayers()) do hookPlayerHealthForDamage(plr) end
        Players.PlayerAdded:Connect(hookPlayerHealthForDamage)
        Players.PlayerRemoving:Connect(function(plr) lastHealthMap[plr] = nil; hookedPlayers[plr] = nil end)
        task.spawn(function()
            while isSessionActive() do
                task.wait(0.12)
                for _, plr in ipairs(Players:GetPlayers()) do
                    if plr ~= r and plr.Character then
                        local hum = plr.Character:FindFirstChildOfClass("Humanoid")
                        if hum then
                            local prev = lastHealthMap[plr]
                            if type(prev) == "number" and hum.Health < prev then spawnDamageNumber(plr.Character, prev - hum.Health) end
                            lastHealthMap[plr] = hum.Health
                        end
                    end
                end
            end
        end)

        local function applyOptimization(enabled)
            OptimizeMode = (enabled == true)
            pcall(function()
                settings().Rendering.QualityLevel = OptimizeMode and Enum.QualityLevel.Level01 or Enum.QualityLevel.Automatic
                game:GetService("Lighting").GlobalShadows = not OptimizeMode
            end)
        end

        local function spawnRedTracer(fromPos, toPos, spreadOffset)
            local targetPos = toPos + (spreadOffset or Vector3.zero)
            local distance = (targetPos - fromPos).Magnitude
            if distance < 0.1 then return end
            local linePart = Instance.new("Part")
            linePart.Name = "DEADPOOL_BallRGB_Line"; linePart.Anchored = true; linePart.CanCollide = false; linePart.Material = Enum.Material.Neon; linePart.Color = Color3.fromRGB(255, 25, 25); linePart.Transparency = 0.05; linePart.Size = Vector3.new(0.08, 0.08, distance); linePart.CFrame = CFrame.new(fromPos, targetPos) * CFrame.new(0, 0, -distance / 2); linePart.Parent = Workspace
            TweenService:Create(linePart, TweenInfo.new(OptimizeMode and 0.16 or 0.28, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Transparency = 1 }):Play()
            Debris:AddItem(linePart, 0.32)
        end
        local function spawnShotVolley(fromPos, toPos, shotsCount)
            if not BallRGB then return end
            local count = math.clamp(shotsCount or 1, 1, OptimizeMode and 3 or 8)
            for idx = 1, count do
                local spread = count > 1 and Vector3.new((math.random()-0.5)*0.9,(math.random()-0.5)*0.9,(math.random()-0.5)*0.9) or Vector3.zero
                spawnRedTracer(fromPos, toPos, spread)
            end
        end

        -- SILENT AIM ORIGINAL (INTACTO)
        if E and E.FireServer and type(hookfunction) == "function" then
            local origFireServer
            pcall(function()
                origFireServer = hookfunction(E.FireServer, function(remote, ...)
                    if remote ~= E then return origFireServer(remote, ...) end
                    local action = select(2, ...)
                    if action == "shoot_gun" then
                        local args = { ... }
                        markSelfAttack()
                        local char = r.Character
                        local head = char and char:FindFirstChild("Head")
                        local originPos = (head and head.Position) or (u and u.Position) or Vector3.zero
                        local volleyCount = (type(args[5]) == "table" and type(args[5][1]) == "table") and math.max(1, #args[5][1]) or 1
                        local endPos
                        local shotTarget = F and getClosestTargetToAim() or nil
                        I = shotTarget
                        if shotTarget and shotTarget.Character and isCharacterReady(shotTarget.Character) then
                            local targetHead = shotTarget.Character:FindFirstChild("Head")
                            if targetHead and targetHead:IsA("BasePart") then
                                args[4] = CFrame.new(originPos, targetHead.Position)
                                args[5] = { [1] = { [1] = { Instance = targetHead, Normal = Vector3.new(0,1,0), Position = targetHead.Position } } }
                                endPos = targetHead.Position
                            end
                        end
                        if not endPos then
                            local shotCF = args[4]
                            endPos = (typeof(shotCF) == "CFrame") and (shotCF.Position + shotCF.LookVector * 500) or (originPos + y.CFrame.LookVector * 500)
                        end
                        spawnShotVolley(originPos, endPos, volleyCount)
                        return origFireServer(remote, table.unpack(args))
                    elseif action == "melee_hit" or action == "punch" then
                        markSelfAttack()
                    end
                    return origFireServer(remote, ...)
                end)
            end)
        end

        -- SKIP ANIMATION
        local CrateController = nil
        pcall(function()
            local modulesFolder = ReplicatedStorage:FindFirstChild("Modules")
            local gameFolder = modulesFolder and modulesFolder:FindFirstChild("Game")
            local crateSystem = gameFolder and gameFolder:FindFirstChild("CrateSystem")
            local crateMod = crateSystem and crateSystem:FindFirstChild("Crate")
            if crateMod then CrateController = require(crateMod) end
        end)
        task.spawn(function()
            while isSessionActive() do
                task.wait()
                if EnabledSkip and CrateController then
                    if CrateController.class and CrateController.class.objects then
                        for _, crate in pairs(CrateController.class.objects) do
                            pcall(function()
                                if crate.states and crate.states.open and crate.states.open.set then crate.states.open.set(true) end
                                if CrateController.skipping and CrateController.skipping.set then CrateController.skipping.set(true) end
                            end)
                        end
                    end
                    if CrateController.spinning and CrateController.skip_spin then
                        pcall(function() if not CrateController.spinning.get() then CrateController.skip_spin() end end)
                    end
                end
            end
        end)

        -- MELÉE AURA
        local function getEquippedFists(char)
            if not char then return nil end
            for _, child in ipairs(char:GetChildren()) do
                if child:IsA("Tool") then
                    local lname = string.lower(child.Name)
                    if lname == "fists" or string.find(lname, "fist", 1, true) or string.find(lname, "puño", 1, true) then return child end
                end
            end
            return nil
        end
        local function findNearbyMeleeTarget(root, maxDist)
            local bestChar, bestRoot, bestDist = nil, nil, maxDist
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= r and not isPlayerExcluded(plr.Name) then
                    local char = plr.Character; local hum = char and char:FindFirstChildOfClass("Humanoid"); local hrp = char and char:FindFirstChild("HumanoidRootPart")
                    if char and hum and hum.Health > 0 and hrp then
                        local dist = (hrp.Position - root.Position).Magnitude
                        if dist <= bestDist then bestDist = dist; bestChar = char; bestRoot = hrp end
                    end
                end
            end
            return bestChar, bestRoot
        end
        local meleeAccum = 0
        RunService.Heartbeat:Connect(function(dt)
            if not isSessionActive() or not meleeAuraEnabled then return end
            meleeAccum += dt; if meleeAccum < 0.14 then return end; meleeAccum = 0
            local char = r.Character; local root = char and char:FindFirstChild("HumanoidRootPart"); if not char or not root then return end
            local fists = getEquippedFists(char); if not fists then return end
            local targetChar, targetRoot = findNearbyMeleeTarget(root, meleeAuraRadius); if not targetChar or not targetRoot then return end
            markSelfAttack()
            pcall(function() fists:Activate() end)
            if E then
                local hitPart = targetChar:FindFirstChild("Head") or targetRoot
                pcall(function() E:FireServer("melee_hit", fists, hitPart, targetRoot.Position) end)
                pcall(function() E:FireServer("punch", targetChar, hitPart) end)
            end
        end)

        -- CHARACTER HELPERS
        local originalWalkSpeed, jumpConnection, spinConnection, snapAnchorPart = nil, nil, nil, nil
        local function applyHideName(state)
            local hidden = (state == nil) and HideNameEnabled or (state == true)
            pcall(function()
                local char = r.Character; if not char then return end
                local root = char:FindFirstChild("HumanoidRootPart"); if not root then return end
                local bb = root:FindFirstChild("CharacterBillboardGui"); local lbl = bb and bb:FindFirstChild("PlayerName")
                if lbl and lbl:IsA("TextLabel") then lbl.Visible = not hidden end
            end)
        end
        local function removeSnapPlatform()
            if snapAnchorPart then pcall(function() snapAnchorPart:Destroy() end) snapAnchorPart = nil end
        end
        local function applySnap(state)
            SnapEnabled = (state == true)
            local root = r.Character and r.Character:FindFirstChild("HumanoidRootPart"); if not root then return end
            if SnapEnabled then
                snapSavedCFrame = snapSavedCFrame or root.CFrame
                local downCF = snapSavedCFrame * CFrame.new(0, -100, 0)
                root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero; root.CFrame = downCF
                removeSnapPlatform()
                local pad = Instance.new("Part"); pad.Name = "DEADPOOL_SnapPad"; pad.Size = Vector3.new(12, 1, 12); pad.CFrame = downCF * CFrame.new(0, -3.5, 0); pad.Anchored = true; pad.CanCollide = true; pad.Transparency = 1; pad.Parent = Workspace; snapAnchorPart = pad
            else
                removeSnapPlatform()
                if snapSavedCFrame then root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero; root.CFrame = snapSavedCFrame; snapSavedCFrame = nil end
            end
        end
        local function setupInfiniteJump()
            if jumpConnection then jumpConnection:Disconnect() jumpConnection = nil end
            if InfiniteJumpEnabled then
                jumpConnection = UserInputService.JumpRequest:Connect(function()
                    if not isSessionActive() then return end
                    local char = r.Character; local hum = char and char:FindFirstChildOfClass("Humanoid"); local root = char and char:FindFirstChild("HumanoidRootPart")
                    if hum and root then hum:ChangeState(Enum.HumanoidStateType.Jumping); root.AssemblyLinearVelocity = Vector3.new(root.AssemblyLinearVelocity.X, math.max(root.AssemblyLinearVelocity.Y, JumpBoostPower), root.AssemblyLinearVelocity.Z) end
                end)
            end
        end
        local function setSpeedValue(newSpeed)
            local num = tonumber(newSpeed); if not num then return end
            SpeedValue = math.clamp(math.floor(num), 1, 200)
            if SpeedEnabled then local hum = r.Character and r.Character:FindFirstChildOfClass("Humanoid"); if hum then originalWalkSpeed = originalWalkSpeed or hum.WalkSpeed; hum.WalkSpeed = SpeedValue end end
        end
        local function applySpeed()
            local hum = r.Character and r.Character:FindFirstChildOfClass("Humanoid"); if not hum then return end
            if SpeedEnabled then originalWalkSpeed = originalWalkSpeed or hum.WalkSpeed; hum.WalkSpeed = SpeedValue
            elseif originalWalkSpeed ~= nil then hum.WalkSpeed = originalWalkSpeed; originalWalkSpeed = nil end
        end
        RunService.Heartbeat:Connect(function()
            if not isSessionActive() or not SpeedEnabled then return end
            local hum = r.Character and r.Character:FindFirstChildOfClass("Humanoid")
            if hum and hum.WalkSpeed ~= SpeedValue then hum.WalkSpeed = SpeedValue end
        end)
        local function setupSpin()
            if spinConnection then spinConnection:Disconnect() spinConnection = nil end
            if SpinEnabled then
                spinConnection = RunService.Heartbeat:Connect(function(dt)
                    if not isSessionActive() then return end
                    local root = r.Character and r.Character:FindFirstChild("HumanoidRootPart")
                    if root then root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(SpinSpeed) * dt, 0) end
                end)
            end
        end
        r.CharacterAdded:Connect(function(newChar)
            if not isSessionActive() then return end
            s = newChar; u = newChar:WaitForChild("HumanoidRootPart")
            removeSnapPlatform(); snapSavedCFrame = nil; SnapEnabled = false
            task.wait(0.4); originalWalkSpeed = nil
            if HideNameEnabled then applyHideName(true) end
            if InfiniteJumpEnabled then setupInfiniteJump() end
            if SpeedEnabled then applySpeed() end
            if SpinEnabled then setupSpin() end
        end)

        -- RENDERING FOV HEX MULTICOLOR + LINE YINYANG ANIMADA
        local function updateHexMobile(center, radius, clockT)
            local verts = {}
            for i = 0, 5 do local ang = math.rad(i * 60 - 90); verts[i + 1] = Vector2.new(center.X + math.cos(ang) * radius, center.Y + math.sin(ang) * radius) end
            for i = 1, 6 do
                local p1, p2 = verts[i], verts[(i % 6) + 1]; local seg = hexMobileFrames[i]
                if seg then local delta = p2 - p1; seg.Size = UDim2.fromOffset(delta.Magnitude, 2.6); seg.Position = UDim2.fromOffset((p1.X + p2.X) * 0.5, (p1.Y + p2.Y) * 0.5); seg.Rotation = math.deg(math.atan2(delta.Y, delta.X)); seg.BackgroundColor3 = getMulticolorFovColor(clockT, i); seg.Visible = true end
            end
        end
        local function hideHexMobile() for i = 1, 6 do if hexMobileFrames[i] then hexMobileFrames[i].Visible = false end end end

        local smoothFrom, smoothTo = nil, nil
        local renderAccum = 0
        RunService.RenderStepped:Connect(function(dt)
            if not isSessionActive() then return end
            if OptimizeMode then renderAccum += dt; if renderAccum < 0.033 then return end renderAccum = 0 end
            pcall(function()
                y = Workspace.CurrentCamera; if not y then return end
                local nowClock = os.clock(); fovCycleClock = fovCycleClock + dt
                local fovColor = getMulticolorFovColor(fovCycleClock, 0); local rainbowColor = Color3.fromHSV((nowClock * 0.55) % 1, 1, 1)
                local closest = getClosestTargetToAim(); I = F and closest or nil
                local center = getScreenCenter2D(); local showFov = (F == true) or (G == true)

                if not z then
                    if J then J.Visible = showFov and (FovShapeMode == "Circle"); if J.Visible then J.Position = center; J.Radius = H; J.Color = fovColor end end
                    if hexLinesDrawing then
                        if showFov and (FovShapeMode == "Hexagon") then
                            local verts = {}; for i = 0, 5 do local ang = math.rad(i * 60 - 90); verts[i + 1] = Vector2.new(center.X + math.cos(ang) * H, center.Y + math.sin(ang) * H) end
                            for i = 1, 6 do local ln = hexLinesDrawing[i]; if ln then ln.From = verts[i]; ln.To = verts[(i % 6) + 1]; ln.Color = getMulticolorFovColor(fovCycleClock, i); ln.Thickness = 2.6; ln.Visible = true end end
                        else for i = 1, 6 do if hexLinesDrawing[i] then hexLinesDrawing[i].Visible = false end end end
                    end
                else
                    if J then J.Visible = showFov and (FovShapeMode == "Circle"); if J.Visible then J.Position = UDim2.fromScale(0.5, 0.5); J.Size = UDim2.fromOffset(H * 2, H * 2); if mobileStroke then mobileStroke.Color = fovColor end end end
                    if showFov and (FovShapeMode == "Hexagon") then updateHexMobile(center, H, fovCycleClock) else hideHexMobile() end
                end

                local showLineSil = false
                if LineSilEnabled and closest and closest.Character then
                    local targetHead = closest.Character:FindFirstChild("Head"); local chestWorld = getLocalChestPosition()
                    if targetHead and targetHead:IsA("BasePart") and chestWorld then
                        local fromScreen, fromOn = y:WorldToViewportPoint(chestWorld); local headScreen, headOn = y:WorldToViewportPoint(targetHead.Position)
                        if headOn and headScreen.Z > 0 then
                            local rawFrom = fromOn and Vector2.new(fromScreen.X, fromScreen.Y) or Vector2.new(center.X, y.ViewportSize.Y * 0.82)
                            local rawTo = Vector2.new(headScreen.X, headScreen.Y)
                            local alpha = math.clamp(dt * 26, 0.15, 0.85)
                            smoothFrom = smoothFrom and smoothFrom:Lerp(rawFrom, alpha) or rawFrom; smoothTo = smoothTo and smoothTo:Lerp(rawTo, alpha) or rawTo
                            showLineSil = true

                            local dir = smoothTo - smoothFrom
                            local perp = (dir.Magnitude > 1) and Vector2.new(-dir.Y, dir.X).Unit or Vector2.zero
                            local flow = nowClock * 4.5
                            local prevPt = smoothFrom

                            if not z then
                                for i = 1, YINYANG_SEGMENTS do
                                    local t = i / YINYANG_SEGMENTS
                                    local wave = math.sin((t * math.pi * 2) - flow) * 5.2
                                    local curPt = smoothFrom:Lerp(smoothTo, t) + perp * wave
                                    local phase = math.floor(((t * YINYANG_SEGMENTS) + flow * 1.4)) % 2
                                    local col = (phase == 0) and WHITE_BG or Color3.fromRGB(16, 16, 22)
                                    local sh = lineYinYangShadow[i]
                                    if sh then sh.From = prevPt; sh.To = curPt; sh.Visible = true end
                                    local ln = lineYinYangSegs[i]
                                    if ln then ln.From = prevPt; ln.To = curPt; ln.Color = col; ln.Visible = true end
                                    prevPt = curPt
                                end
                
... (Restantes: 91 KB)
