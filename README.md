-- ============================================
-- 🔥 TONI STARCK 1.0 | COMPLETO + SILENT AIM FIXED + VOLANTE V41 + SNAP CAR ESTABLE + LINE DORADA/ROJA FLUIDA + FOV HEX RGB
-- 1-Aimbot | 2-Visuales | 3-Character | 4-Vehicle | 5-Shop | 6-Configuracion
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

    local GREEN_ACCENT = Color3.fromRGB(34, 197, 94)
    local WHITE_BG = Color3.fromRGB(255, 255, 255)
    local RED_ACCENT = Color3.fromRGB(220, 38, 38)
    local RED_BRIGHT = Color3.fromRGB(239, 68, 68)
    local RED_DARK = Color3.fromRGB(69, 10, 14)
    local GOLD_METALLIC = Color3.fromRGB(245, 196, 56)
    local GOLD_METALLIC_DARK = Color3.fromRGB(62, 42, 6)
    local GLASS_SILVER = Color3.fromRGB(226, 236, 248)

    local function isSessionActive()
        return env.DEADPOOL_HUB_SESSION == sessionId
    end
    local function cleanupHub()
        env.DEADPOOL_HUB_LOADING = false
    end

    local okMain, errMain = pcall(function()
        -- Bloqueo por juego (bypass activo para evitar kick)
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

        local titleRich = 'TONI STARCK <font color="rgb(34,197,94)">[1.0]</font>'
        local B = A and A.CreateWindow and A:CreateWindow({
            Title = titleRich,
            Icon = bgImage,
            Author = "TONI STARCK 1.0",
            Folder = "TONI_STARCK_Configs",
            Size = UDim2.fromOffset(650, 420),
            Theme = "Dark",
            Accent = RED_ACCENT,
            BackgroundImage = bgImage,
            BackgroundTransparency = 0.14,
            Transparent = false,
            Resizable = true,
            KeyCode = Enum.KeyCode.G
        }) or { Tab = function() return { Section = function() end, Toggle = function() end, Slider = function() end, Button = function() end, Input = function() return {} end, Paragraph = function() end, Divider = function() end, Dropdown = function() end } end, ConfigManager = { CreateConfig = function() return { Register = function() end, Save = function() end, Load = function() end } end } }

        local redGrad = ColorSequence.new({
            ColorSequenceKeypoint.new(0, RED_DARK),
            ColorSequenceKeypoint.new(0.5, RED_ACCENT),
            ColorSequenceKeypoint.new(1, RED_BRIGHT),
        })

        if B then
            pcall(function()
                if B.UIElements and B.UIElements.Main then
                    B.UIElements.Main.BackgroundColor3 = Color3.fromRGB(28, 8, 12)
                    local mainStroke = B.UIElements.Main:FindFirstChildOfClass("UIStroke")
                    if mainStroke then
                        mainStroke.Color = RED_ACCENT
                        mainStroke.Thickness = 2.2
                    end
                end
            end)
            if B.EditOpenButton then
                pcall(function()
                    B:EditOpenButton({ Title = "TONI STARCK", Icon = bgImage, CornerRadius = UDim.new(0, 16), StrokeThickness = 2.5, Color = redGrad, OnlyMobile = false, Enabled = true, Draggable = true })
                    B:Tag({ Title = "1.0", Icon = bgImage, Color = GREEN_ACCENT, Radius = 13 })
                end)
            end
        end

        local D = B.ConfigManager:CreateConfig("TONISTARCKConfig")

        local E; pcall(function() E = Remotes:WaitForChild("Send", 5) end)
        local G, H, I, F, BallRGB, OptimizeMode = false, 150, nil, false, true, false
        local LineSilEnabled = false
        local FovShapeMode = "Hexagon"

        -- FOV + LINEA DORADA Y ROJA FLUIDA (SIN CÍRCULOS)
        local fovGui = Instance.new("ScreenGui")
        fovGui.Name = "TONI_STARCK_FOV_Gui"
        fovGui.ResetOnSpawn = false
        fovGui.IgnoreGuiInset = true
        fovGui.DisplayOrder = 9999
        pcall(function() fovGui.Parent = (gethui and gethui()) or CoreGui end)
        if not fovGui.Parent then fovGui.Parent = playerGui end

        local mobileStroke, J
        if not z then
            J = safeDrawingNew("Circle")
            if J then
                J.Color = GOLD_METALLIC; J.Thickness = 2.2; J.NumSides = 64
                J.Filled = false; J.Transparency = 1; J.Radius = H; J.Visible = false
            end
        else
            J = Instance.new("Frame")
            J.Size = UDim2.fromOffset(H * 2, H * 2); J.AnchorPoint = Vector2.new(0.5, 0.5)
            J.Position = UDim2.fromScale(0.5, 0.5); J.BackgroundTransparency = 1; J.Visible = false
            J.Parent = fovGui
            Instance.new("UICorner", J).CornerRadius = UDim.new(1, 0)
            mobileStroke = Instance.new("UIStroke", J)
            mobileStroke.Color = GOLD_METALLIC; mobileStroke.Thickness = 2.4; mobileStroke.Transparency = 0.08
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

        -- Línea Dorada y Roja fluida continua (sin círculos ni puntos en la punta)
        local LINE_SEGMENTS = 18
        local lineShadow = {}
        local lineSegs = {}
        if hasDrawing and not z then
            for i = 1, LINE_SEGMENTS do
                local sh = safeDrawingNew("Line")
                if sh then sh.Color = Color3.fromRGB(24, 6, 8); sh.Thickness = 6.2; sh.Transparency = 0.55; sh.Visible = false end
                lineShadow[i] = sh

                local ln = safeDrawingNew("Line")
                if ln then ln.Thickness = 3.6; ln.Transparency = 1; ln.Visible = false end
                lineSegs[i] = ln
            end
        end

        local lineMobileHolder = Instance.new("Frame")
        lineMobileHolder.Name = "TONI_STARCK_GoldRedLine_Mobile"
        lineMobileHolder.Size = UDim2.fromScale(1, 1)
        lineMobileHolder.BackgroundTransparency = 1
        lineMobileHolder.Visible = false
        lineMobileHolder.ZIndex = 20
        lineMobileHolder.Parent = fovGui

        local lineMobileSegs = {}
        for i = 1, LINE_SEGMENTS do
            local seg = Instance.new("Frame")
            seg.AnchorPoint = Vector2.new(0.5, 0.5)
            seg.BorderSizePixel = 0
            seg.BackgroundColor3 = GOLD_METALLIC
            seg.ZIndex = 20
            seg.Parent = lineMobileHolder
            lineMobileSegs[i] = seg
        end

        local function hideLineSilVisuals()
            for i = 1, LINE_SEGMENTS do
                if lineShadow[i] then lineShadow[i].Visible = false end
                if lineSegs[i] then lineSegs[i].Visible = false end
            end
            lineMobileHolder.Visible = false
        end

        local P, TracerESP = {}, nil
        local HideNameEnabled = false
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
        local carSnapFloorBox = nil
        local carSnapOriginY = nil
        local carSnapTargetY = nil
        local carSnapGuardUntil = 0
        local carSnapBoxVisible = false
        local carSnapSavedCollide = {}
        local setCarSnapUIState = nil
        local ToggleCarSnapBox = nil

        local volanteEnabled = false
        local volanteStarting = false
        local stopVolanteV41 = nil
        local startVolanteV41 = nil

        env.DEADPOOL_HUB_WHEEL_SNAP_BUSY = function() return false end
        env.DEADPOOL_HUB_WHEEL_IS_SNAPPED = function() return carSnapEnabled == true end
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
        local function getHeadAimPosition(head)
            if not head or not head:IsA("BasePart") then return nil end
            return head.Position + Vector3.new(0, math.clamp(head.Size.Y * 0.14, 0.08, 0.35), 0)
        end
        local function getClosestTargetToAim()
            local bestPlayer, bestDist = nil, H
            local center = getScreenCenter2D()
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= r and plr.Character and isCharacterReady(plr.Character) then
                    local head = plr.Character:FindFirstChild("Head")
                    local aimPos = getHeadAimPosition(head)
                    if head and aimPos and not isPlayerExcluded(plr.Name) then
                        local screenPos, onScreen = y:WorldToViewportPoint(aimPos)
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
        damageGui.Name = "TONI_STARCK_Damage_Numbers"; damageGui.ResetOnSpawn = false; damageGui.IgnoreGuiInset = true; damageGui.DisplayOrder = 100000
        pcall(function() damageGui.Parent = (gethui and gethui()) or CoreGui end)
        if not damageGui.Parent then damageGui.Parent = playerGui end

        local lastHealthMap, hookedPlayers = {}, {}
        local function spawnDamageNumber(targetChar, amount)
            if not isSessionActive() or not targetChar or amount <= 0 then return end
            if (os.clock() - lastSelfAttackAt) > 2.6 then return end
            local anchor = targetChar:FindFirstChild("Head") or targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChildWhichIsA("BasePart")
            if not anchor then return end
            local bb = Instance.new("BillboardGui"); bb.Name = "ToniStarck_Dmg_Popup"; bb.Adornee = anchor; bb.Size = UDim2.fromOffset(120, 40); bb.StudsOffsetWorldSpace = Vector3.new((math.random()-0.5)*2.2, 2.1 + math.random()*0.7, (math.random()-0.5)*1.2); bb.AlwaysOnTop = true; bb.MaxDistance = 2000; bb.Parent = damageGui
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
            linePart.Name = "TONI_STARCK_BallRGB_Line"; linePart.Anchored = true; linePart.CanCollide = false; linePart.Material = Enum.Material.Neon; linePart.Color = Color3.fromRGB(255, 25, 25); linePart.Transparency = 0.05; linePart.Size = Vector3.new(0.08, 0.08, distance); linePart.CFrame = CFrame.new(fromPos, targetPos) * CFrame.new(0, 0, -distance / 2); linePart.Parent = Workspace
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

        -- SILENT AIM FULL CABEZA (CORREGIDO + CONTADOR DE TIROS)
        local shotCounter = 0
        local lastRewrittenClock = 0
        local silentDebugOnce = true

        local function getShotVolleyInfo(rawHits)
            if type(rawHits) ~= "table" then
                return 1, false
            end
            if type(rawHits[1]) == "table" then
                return math.max(1, #rawHits[1]), true
            end
            return math.max(1, #rawHits), false
        end

        local function buildHitEntry(targetHead, aimPos, originPos, existingEntry)
            local normalVec = (originPos - aimPos).Magnitude > 0.01
                and (originPos - aimPos).Unit
                or Vector3.new(0, 1, 0)

            if type(existingEntry) == "table" then
                local copy = table.clone(existingEntry)
                copy.Instance = targetHead
                copy.Part = existingEntry.Part and targetHead or nil
                copy.Normal = normalVec
                copy.Position = aimPos
                copy.Distance = (aimPos - originPos).Magnitude
                return copy
            end

            return {
                Instance = targetHead,
                Normal = normalVec,
                Position = aimPos,
                Distance = (aimPos - originPos).Magnitude
            }
        end

        local function rewriteShootArgs(args)
            if type(args) ~= "table" or args[2] ~= "shoot_gun" then
                return args
            end

            local now = os.clock()
            if (now - lastRewrittenClock) < 0.002 then
                return args
            end
            lastRewrittenClock = now

            shotCounter += 1
            markSelfAttack()

            if silentDebugOnce then
                silentDebugOnce = false
                pcall(function()
                    print(string.format(
                        "[TONI_SILENT] Tiro #%d | a1=%s | a3=%s | a4=%s | a5=%s",
                        shotCounter,
                        typeof(args[1]),
                        typeof(args[3]),
                        typeof(args[4]),
                        typeof(args[5])
                    ))
                end)
            end

            local char = r.Character
            local head = char and char:FindFirstChild("Head")
            local originPos = (head and head.Position) or (u and u.Position) or Vector3.zero

            local volleyCount, isNestedVolley = getShotVolleyInfo(args[5])
            local endPos = nil

            local shotTarget = F and getClosestTargetToAim() or nil
            I = shotTarget

            if shotTarget and shotTarget.Character and isCharacterReady(shotTarget.Character) then
                local targetHead = shotTarget.Character:FindFirstChild("Head")
                local aimPos = getHeadAimPosition(targetHead)
                if targetHead and aimPos then
                    local shotOrigin = (typeof(args[4]) == "CFrame") and args[4].Position or originPos
                    args[4] = CFrame.new(shotOrigin, aimPos)

                    if isNestedVolley then
                        local srcBucket = args[5][1]
                        local hits = {}
                        for i = 1, volleyCount do
                            hits[i] = buildHitEntry(targetHead, aimPos, shotOrigin, srcBucket[i])
                        end
                        local newHitsOuter = table.clone(args[5])
                        newHitsOuter[1] = hits
                        args[5] = newHitsOuter
                    else
                        local hits = {}
                        for i = 1, volleyCount do
                            hits[i] = buildHitEntry(targetHead, aimPos, shotOrigin, type(args[5]) == "table" and args[5][i] or nil)
                        end
                        args[5] = hits
                    end
                    endPos = aimPos
                end
            end

            if not endPos then
                local shotCF = args[4]
                endPos = (typeof(shotCF) == "CFrame")
                    and (shotCF.Position + shotCF.LookVector * 500)
                    or (originPos + y.CFrame.LookVector * 500)
            end

            spawnShotVolley(originPos, endPos, volleyCount)
            return args
        end

        local hookedFireServer = false
        if E and E.FireServer and type(hookfunction) == "function" then
            local origFireServer
            local okHook = pcall(function()
                origFireServer = hookfunction(E.FireServer, function(remote, ...)
                    if remote ~= E then
                        return origFireServer(remote, ...)
                    end
                    local action = select(2, ...)
                    if action == "shoot_gun" then
                        local args = rewriteShootArgs({ ... })
                        return origFireServer(remote, table.unpack(args))
                    elseif action == "melee_hit" or action == "punch" then
                        markSelfAttack()
                    end
                    return origFireServer(remote, ...)
                end)
            end)
            hookedFireServer = okHook and (origFireServer ~= nil)
        end

        if not hookedFireServer and type(hookmetamethod) == "function" and type(getnamecallmethod) == "function" then
            local origNamecall
            pcall(function()
                origNamecall = hookmetamethod(game, "__namecall", function(self, ...)
                    if self == E and getnamecallmethod() == "FireServer" then
                        local action = select(2, ...)
                        if action == "shoot_gun" then
                            local args = rewriteShootArgs({ ... })
                            return origNamecall(self, table.unpack(args))
                        elseif action == "melee_hit" or action == "punch" then
                            markSelfAttack()
                        end
                    end
                    return origNamecall(self, ...)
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
        local spinConnection = nil
        local function applyHideName(state)
            local hidden = (state == nil) and HideNameEnabled or (state == true)
            pcall(function()
                local char = r.Character; if not char then return end
                local root = char:FindFirstChild("HumanoidRootPart"); if not root then return end
                local bb = root:FindFirstChild("CharacterBillboardGui"); local lbl = bb and bb:FindFirstChild("PlayerName")
                if lbl and lbl:IsA("TextLabel") then lbl.Visible = not hidden end
            end)
        end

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
            task.wait(0.4)
            if HideNameEnabled then applyHideName(true) end
            if SpinEnabled then setupSpin() end
        end)

        -- RENDERING FOV HEX MULTICOLOR + LINEA DORADA Y ROJA FLUIDA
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
                    local targetHead = closest.Character:FindFirstChild("Head")
                    local aimWorld = getHeadAimPosition(targetHead)
                    local chestWorld = getLocalChestPosition()
                    if targetHead and aimWorld and chestWorld then
                        local fromScreen, fromOn = y:WorldToViewportPoint(chestWorld); local headScreen, headOn = y:WorldToViewportPoint(aimWorld)
                        if headOn and headScreen.Z > 0 then
                            local rawFrom = fromOn and Vector2.new(fromScreen.X, fromScreen.Y) or Vector2.new(center.X, y.ViewportSize.Y * 0.82)
                            local rawTo = Vector2.new(headScreen.X, headScreen.Y)
                            local alpha = math.clamp(dt * 26, 0.15, 0.85)
                            smoothFrom = smoothFrom and smoothFrom:Lerp(rawFrom, alpha) or rawFrom; smoothTo = smoothTo and smoothTo:Lerp(rawTo, alpha) or rawTo
                            showLineSil = true

                            local dir = smoothTo - smoothFrom
                            local perp = (dir.Magnitude > 1) and Vector2.new(-dir.Y, dir.X).Unit or Vector2.zero
                            local flow = nowClock * 7.5
                            local prevPt = smoothFrom

                            if not z then
                                for i = 1, LINE_SEGMENTS do
                                    local t = i / LINE_SEGMENTS
                                    local wave = math.sin((t * math.pi * 3) - flow) * 3.8
                                    local curPt = smoothFrom:Lerp(smoothTo, t) + perp * wave
                                    local blend = (math.sin((t * math.pi * 4) - flow * 1.35) + 1) * 0.5
                                    local col = RED_BRIGHT:Lerp(GOLD_METALLIC, blend)
                                    local sh = lineShadow[i]
                                    if sh then sh.From = prevPt; sh.To = curPt; sh.Visible = true end
                                    local ln = lineSegs[i]
                                    if ln then ln.From = prevPt; ln.To = curPt; ln.Color = col; ln.Visible = true end
                                    prevPt = curPt
                                end
                            else
                                lineMobileHolder.Visible = true
                                for i = 1, LINE_SEGMENTS do
                                    local t = i / LINE_SEGMENTS
                                    local wave = math.sin((t * math.pi * 3) - flow) * 3.8
                                    local curPt = smoothFrom:Lerp(smoothTo, t) + perp * wave
                                    local seg = lineMobileSegs[i]
                                    if seg then
                                        local delta = curPt - prevPt
                                        seg.Size = UDim2.fromOffset(math.max(2, delta.Magnitude), 3.4)
                                        seg.Position = UDim2.fromOffset((prevPt.X + curPt.X) * 0.5, (prevPt.Y + curPt.Y) * 0.5)
                                        seg.Rotation = math.deg(math.atan2(delta.Y, delta.X))
                                        local blend = (math.sin((t * math.pi * 4) - flow * 1.35) + 1) * 0.5
                                        seg.BackgroundColor3 = RED_BRIGHT:Lerp(GOLD_METALLIC, blend)
                                    end
                                    prevPt = curPt
                                end
                            end
                        end
                    end
                end
                if not showLineSil then smoothFrom, smoothTo = nil, nil; hideLineSilVisuals() end

                local showDiamond = false
                if closest and closest.Character and hasDrawing and not OptimizeMode then
                    local head = closest.Character:FindFirstChild("Head")
                    if head then
                        local headScreen, headOnScreen = y:WorldToViewportPoint(head.Position)
                        if headOnScreen and headScreen.Z > 0 then
                            showDiamond = true
                            if not TracerESP then TracerESP = {}; for idx = 1, 4 do TracerESP[idx] = safeDrawingNew("Line") end end
                            local pTo = Vector2.new(headScreen.X, headScreen.Y)
                            local topPt = y:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0)); local botPt = y:WorldToViewportPoint(head.Position - Vector3.new(0, 0.5, 0))
                            local radius = math.clamp((topPt - botPt).Magnitude / 2, 8, 25)
                            local pts = { { Vector2.new(pTo.X, pTo.Y - radius), Vector2.new(pTo.X + radius, pTo.Y) }, { Vector2.new(pTo.X + radius, pTo.Y), Vector2.new(pTo.X, pTo.Y + radius) }, { Vector2.new(pTo.X, pTo.Y + radius), Vector2.new(pTo.X - radius, pTo.Y) }, { Vector2.new(pTo.X - radius, pTo.Y), Vector2.new(pTo.X, pTo.Y - radius) } }
                            for idx = 1, 4 do local line = TracerESP[idx]; if line then line.From, line.To = pts[idx][1], pts[idx][2]; line.Color = rainbowColor; line.Thickness = 1.6; line.Visible = true end end
                        end
                    end
                end
                if not showDiamond and TracerESP then for idx = 1, 4 do if TracerESP[idx] then TracerESP[idx].Visible = false end end end
            end)
        end)

        -- CUADRO SNAP VEHÍCULO
        local snapGui = Instance.new("ScreenGui"); snapGui.Name = "TONI_STARCK_Vehicle_Snap_Gui"; snapGui.ResetOnSpawn = false; snapGui.IgnoreGuiInset = true; snapGui.DisplayOrder = 100010
        pcall(function() snapGui.Parent = (gethui and gethui()) or CoreGui end); if not snapGui.Parent then snapGui.Parent = playerGui end

        local snapBox = Instance.new("Frame"); snapBox.Name = "SnapCard"; snapBox.Position = UDim2.fromOffset(14, 14); snapBox.Size = UDim2.fromOffset(198, 92); snapBox.BackgroundColor3 = WHITE_BG; snapBox.BorderSizePixel = 0; snapBox.ClipsDescendants = true; snapBox.Visible = false; snapBox.Parent = snapGui
        Instance.new("UICorner", snapBox).CornerRadius = UDim.new(0, 10)
        local snapStroke = Instance.new("UIStroke", snapBox); snapStroke.Color = RED_ACCENT; snapStroke.Thickness = 2

        local snowHolder = Instance.new("Frame", snapBox); snowHolder.Size = UDim2.fromScale(1, 1); snowHolder.BackgroundTransparency = 1; snowHolder.ZIndex = 1
        local flakes = {}
        for i = 1, 16 do
            local fl = Instance.new("Frame", snowHolder); local sz = math.random(2, 4)
            fl.Size = UDim2.fromOffset(sz, sz); fl.Position = UDim2.fromOffset(math.random(4, 192), math.random(4, 88)); fl.BackgroundColor3 = Color3.fromRGB(254, 202, 202); fl.BackgroundTransparency = 0.25; fl.BorderSizePixel = 0; fl.ZIndex = 1
            Instance.new("UICorner", fl).CornerRadius = UDim.new(1, 0)
            table.insert(flakes, { obj = fl, speed = math.random(14, 34), drift = (math.random() - 0.5) * 14 })
        end
        RunService.RenderStepped:Connect(function(dt)
            if not isSessionActive() or not snapBox.Visible then return end
            for _, f in ipairs(flakes) do
                local p = f.obj.Position; local nx = p.X.Offset + f.drift * dt; local ny = p.Y.Offset + f.speed * dt
                if ny > 94 then ny = -4; nx = math.random(4, 192) end
                if nx < 0 then nx = 194 elseif nx > 196 then nx = 2 end
                f.obj.Position = UDim2.fromOffset(nx, ny)
            end
        end)

        local snapTitle = Instance.new("TextLabel", snapBox); snapTitle.Position = UDim2.fromOffset(8, 4); snapTitle.Size = UDim2.fromOffset(130, 18); snapTitle.BackgroundTransparency = 1; snapTitle.Font = Enum.Font.GothamBlack; snapTitle.TextSize = 12; snapTitle.TextXAlignment = Enum.TextXAlignment.Left; snapTitle.TextColor3 = RED_ACCENT; snapTitle.Text = "SNAP"; snapTitle.ZIndex = 3
        local closeSnapBtn = Instance.new("TextButton", snapBox); closeSnapBtn.Position = UDim2.new(1, -24, 0, 4); closeSnapBtn.Size = UDim2.fromOffset(18, 18); closeSnapBtn.BackgroundColor3 = WHITE_BG; closeSnapBtn.TextColor3 = RED_ACCENT; closeSnapBtn.Font = Enum.Font.GothamBold; closeSnapBtn.TextSize = 12; closeSnapBtn.Text = "X"; closeSnapBtn.ZIndex = 4; Instance.new("UICorner", closeSnapBtn).CornerRadius = UDim.new(0, 4); Instance.new("UIStroke", closeSnapBtn).Color = RED_ACCENT
        local depthLabel = Instance.new("TextLabel", snapBox); depthLabel.Position = UDim2.fromOffset(8, 24); depthLabel.Size = UDim2.fromOffset(182, 14); depthLabel.BackgroundTransparency = 1; depthLabel.Font = Enum.Font.GothamBold; depthLabel.TextSize = 10; depthLabel.TextXAlignment = Enum.TextXAlignment.Left; depthLabel.TextColor3 = RED_ACCENT; depthLabel.Text = "Bajar: " .. tostring(carSnapDepth) .. " studs"; depthLabel.ZIndex = 3
        local barBg = Instance.new("Frame", snapBox); barBg.Position = UDim2.fromOffset(8, 41); barBg.Size = UDim2.fromOffset(182, 12); barBg.BackgroundColor3 = Color3.fromRGB(254, 226, 226); barBg.BorderSizePixel = 0; barBg.ZIndex = 3; Instance.new("UICorner", barBg).CornerRadius = UDim.new(1, 0)
        local barFill = Instance.new("Frame", barBg); barFill.Size = UDim2.fromScale(math.clamp((carSnapDepth - 10) / 140, 0, 1), 1); barFill.BackgroundColor3 = RED_ACCENT; barFill.BorderSizePixel = 0; barFill.ZIndex = 4; Instance.new("UICorner", barFill).CornerRadius = UDim.new(1, 0)

        local function getCurrentVehicleRoot()
            local hum = r.Character and r.Character:FindFirstChildOfClass("Humanoid"); local seat = hum and hum.SeatPart
            if not seat or not seat:IsA("BasePart") then return nil, nil, nil end
            local root = seat.AssemblyRootPart or seat
            if root:IsDescendantOf(r.Character) then root = seat end
            local model = seat:FindFirstAncestorOfClass("Model")
            if model == r.Character then model = nil end
            return seat, root, model
        end

        local function restoreCarSnapCollisions()
            for part, prev in pairs(carSnapSavedCollide) do
                if part and part.Parent then pcall(function() part.CanCollide = prev end) end
                carSnapSavedCollide[part] = nil
            end
        end
        local function applyCarSnapCollisions(seat, model)
            if not model then return end
            for _, d in ipairs(model:GetDescendants()) do
                if d:IsA("BasePart") and d ~= seat then
                    if carSnapSavedCollide[d] == nil then carSnapSavedCollide[d] = d.CanCollide end
                    d.CanCollide = false
                end
            end
        end

        local function setCarSnapDepth(newDepth)
            carSnapDepth = math.clamp(math.floor(tonumber(newDepth) or 65), 10, 150)
            barFill.Size = UDim2.fromScale((carSnapDepth - 10) / 140, 1)
            depthLabel.Text = "Bajar: " .. tostring(carSnapDepth) .. " studs"
            if carSnapEnabled and carSnapOriginY then
                carSnapTargetY = carSnapOriginY - carSnapDepth
                local seat, root = getCurrentVehicleRoot()
                if seat and root and not root.Anchored then
                    local flatLook = Vector3.new(seat.CFrame.LookVector.X, 0, seat.CFrame.LookVector.Z)
                    if flatLook.Magnitude < 0.01 then flatLook = Vector3.new(0, 0, -1) end
                    local pos = Vector3.new(root.Position.X, carSnapTargetY, root.Position.Z)
                    root.AssemblyLinearVelocity = Vector3.new(root.AssemblyLinearVelocity.X, 0, root.AssemblyLinearVelocity.Z)
                    root.AssemblyAngularVelocity = Vector3.zero
                    root.CFrame = CFrame.lookAt(pos, pos + flatLook.Unit, Vector3.yAxis)
                end
            end
        end

        local barDragging = false
        local function updateBarFromX(xPos)
            local ratio = math.clamp((xPos - barBg.AbsolutePosition.X) / math.max(1, barBg.AbsoluteSize.X), 0, 1)
            setCarSnapDepth(10 + ratio * 140)
        end
        barBg.InputBegan:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then barDragging = true; updateBarFromX(inp.Position.X) end
        end)
        UserInputService.InputChanged:Connect(function(inp)
            if barDragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then updateBarFromX(inp.Position.X) end
        end)
        UserInputService.InputEnded:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then barDragging = false end
        end)

        local toggleSnapCardBtn = Instance.new("TextButton", snapBox); toggleSnapCardBtn.Position = UDim2.fromOffset(8, 59); toggleSnapCardBtn.Size = UDim2.fromOffset(182, 25); toggleSnapCardBtn.BackgroundColor3 = RED_ACCENT; toggleSnapCardBtn.TextColor3 = WHITE_BG; toggleSnapCardBtn.Font = Enum.Font.GothamBold; toggleSnapCardBtn.TextSize = 11; toggleSnapCardBtn.Text = "Activar Snap"; toggleSnapCardBtn.ZIndex = 4; Instance.new("UICorner", toggleSnapCardBtn).CornerRadius = UDim.new(0, 6)

        local function destroyCarSnapFloor()
            if carSnapFloorBox then pcall(function() carSnapFloorBox:Destroy() end) carSnapFloorBox = nil end
            if carSnapFloorPart then pcall(function() carSnapFloorPart:Destroy() end) carSnapFloorPart = nil end
        end
        local function ensureCarSnapFloor(posX, targetY, posZ)
            if not carSnapFloorPart or not carSnapFloorPart.Parent then
                local floor = Instance.new("Part")
                floor.Name = "TONI_STARCK_SnapCar_Floor"
                floor.Anchored = true
                floor.CanCollide = true
                floor.Material = Enum.Material.Glass
                floor.Color = GLASS_SILVER
                floor.Transparency = 0.92
                floor.Size = Vector3.new(260, 4, 260)
                floor.Parent = Workspace
                carSnapFloorPart = floor

                local box = Instance.new("SelectionBox")
                box.Name = "TONI_STARCK_SnapCar_Box"
                box.Adornee = floor
                box.Color3 = GLASS_SILVER
                box.LineThickness = 0.03
                box.SurfaceTransparency = 1
                box.Parent = floor
                carSnapFloorBox = box
            end
            carSnapFloorPart.Position = Vector3.new(posX, targetY - 4.4, posZ)
        end

        local function applyCarSnap(state)
            carSnapEnabled = (state == true)
            local seat, root, model = getCurrentVehicleRoot()
            carSnapGuardUntil = os.clock() + 0.75
            if carSnapEnabled then
                if root and not root.Anchored then
                    applyCarSnapCollisions(seat, model)
                    carSnapOriginY = root.Position.Y
                    carSnapTargetY = carSnapOriginY - carSnapDepth
                    local targetPos = Vector3.new(root.Position.X, carSnapTargetY, root.Position.Z)
                    local flatLook = seat and Vector3.new(seat.CFrame.LookVector.X, 0, seat.CFrame.LookVector.Z) or Vector3.new(0, 0, -1)
                    if flatLook.Magnitude < 0.01 then flatLook = Vector3.new(0, 0, -1) end
                    root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero
                    root.CFrame = CFrame.lookAt(targetPos, targetPos + flatLook.Unit, Vector3.yAxis)
                    ensureCarSnapFloor(targetPos.X, carSnapTargetY, targetPos.Z)
                end
            else
                destroyCarSnapFloor()
                restoreCarSnapCollisions()
                if root and not root.Anchored and carSnapOriginY then
                    local upPos = Vector3.new(root.Position.X, carSnapOriginY + 2.5, root.Position.Z)
                    local flatLook = seat and Vector3.new(seat.CFrame.LookVector.X, 0, seat.CFrame.LookVector.Z) or Vector3.new(0, 0, -1)
                    if flatLook.Magnitude < 0.01 then flatLook = Vector3.new(0, 0, -1) end
                    root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero
                    root.CFrame = CFrame.lookAt(upPos, upPos + flatLook.Unit, Vector3.yAxis)
                end
                carSnapOriginY, carSnapTargetY = nil, nil
            end
            if setCarSnapUIState then setCarSnapUIState() end
        end
        setCarSnapUIState = function()
            snapBox.Visible = carSnapBoxVisible
            if carSnapEnabled then toggleSnapCardBtn.Text = "Desactivar Snap"; toggleSnapCardBtn.BackgroundColor3 = GREEN_ACCENT
            else toggleSnapCardBtn.Text = "Activar Snap"; toggleSnapCardBtn.BackgroundColor3 = RED_ACCENT end
        end
        toggleSnapCardBtn.MouseButton1Click:Connect(function() applyCarSnap(not carSnapEnabled) end)
        closeSnapBtn.MouseButton1Click:Connect(function()
            carSnapBoxVisible = false; snapBox.Visible = false
            if carSnapEnabled then applyCarSnap(false) end
            safeSetControl(ToggleCarSnapBox, false)
        end)

        RunService.PreSimulation:Connect(function(dt)
            if not isSessionActive() or not carSnapEnabled then return end
            local seat, root, model = getCurrentVehicleRoot()
            if not seat or not root or root.Anchored then
                destroyCarSnapFloor(); restoreCarSnapCollisions()
                return
            end
            applyCarSnapCollisions(seat, model)
            local targetY = carSnapTargetY or ((carSnapOriginY or root.Position.Y) - carSnapDepth)
            ensureCarSnapFloor(root.Position.X, targetY, root.Position.Z)

            local pos = root.Position
            local dy = targetY - pos.Y
            if math.abs(dy) > 0.35 then
                local stepY = math.clamp(dy, -math.max(2.5, (dt or 0.016) * 42), math.max(2.5, (dt or 0.016) * 42))
                local flatLook = Vector3.new(seat.CFrame.LookVector.X, 0, seat.CFrame.LookVector.Z)
                if flatLook.Magnitude < 0.01 then flatLook = Vector3.new(0, 0, -1) end
                local nextPos = Vector3.new(pos.X, pos.Y + stepY, pos.Z)
                root.CFrame = CFrame.lookAt(nextPos, nextPos + flatLook.Unit, Vector3.yAxis)
            end

            local vel = root.AssemblyLinearVelocity
            if math.abs(vel.Y) > 1.5 or os.clock() < carSnapGuardUntil then
                root.AssemblyLinearVelocity = Vector3.new(vel.X, math.clamp(vel.Y * 0.1, -1.5, 1.5), vel.Z)
            end
            local ang = root.AssemblyAngularVelocity
            root.AssemblyAngularVelocity = Vector3.new(ang.X * 0.05, math.clamp(ang.Y, -2.2, 2.2), ang.Z * 0.05)
        end)

        -- MOTOR VOLANTE V41 (TONI STARCK ROJO)
        startVolanteV41 = function()
            if volanteStarting then return end
            volanteStarting = true
            if stopVolanteV41 then pcall(stopVolanteV41) end

            local MOVE_CAR_FALLBACK_SPEED = 95
            local JOYSTICK_DIRECTION_DEADZONE_PX, JOYSTICK_DIRECTION_RELEASE_PX = 4, 2
            local TURN_FIXED_RESPONSIVENESS, TURN_FIXED_MAX_ANGULAR_VELOCITY, TURN_MAX_PHYSICAL_LEAD = 68, 16, math.rad(95)
            local MOVE_CAR_ACCEL_PER_SECOND, MOVE_CAR_BRAKE_DECEL_PER_SECOND, MOVE_CAR_TURN_MIN_SPEED = 150, 52, 0.42
            local ANTI_DRIFT_SIDE_DAMPING, ANTI_DRIFT_MAX_LATERAL_ACCEL, ANTI_DRIFT_FORCE_RESPONSE = 20, 320, 36
            local HOVER_MIN_CLEARANCE, HOVER_MAX_CLEARANCE, HOVER_DEFAULT_CLEARANCE = 0.00, 6.00, 2.00
            local HOVER_UPDATE_INTERVAL, HOVER_SEAT_SETTLE_SECONDS = 0.05, 0.14
            local HOVER_SPRING, HOVER_DAMPING, HOVER_FORCE_RESPONSE, HOVER_SLIDER_SMOOTHING = 73, 31, 16, 5
            local HOVER_UP_ACCEL_LIMIT, HOVER_DOWN_ACCEL_LIMIT = 245, 110
            local HOVER_GROUND_STEP_LIMIT, HOVER_MAX_SLOPE_EXTRA, HOVER_SLOPE_BLEND = 0.80, 0.36, 6

            local hoverExtraClearance = math.clamp(tonumber(env.DEADPOOL_STICK_HOVER_HEIGHT) or HOVER_DEFAULT_CLEARANCE, HOVER_MIN_CLEARANCE, HOVER_MAX_CLEARANCE)
            local VERTICAL_MIN, VERTICAL_MAX = 0.24, 0.86
            local verticalSetting = math.clamp(tonumber(env.DEADPOOL_STICK_VERTICAL_SETTING) or 0.21, 0, 1)
            local joystickYScale = math.clamp(VERTICAL_MAX - verticalSetting * (VERTICAL_MAX - VERTICAL_MIN) - 0.055, 0.22, 0.82)

            local live = true
            local carModel, carSeat, carRoot = nil, nil, nil
            local alignmentAttachment, angularMotor, levelRootToSeat = nil, nil, nil
            local hoverAttachment, hoverForce = nil, nil
            local hoverInitialClearance, hoverFilteredGround = nil, nil
            local hoverEnteredAt, hoverAccum = 0, 0
            local hoverSmoothedAcceleration, hoverSmoothedSlopeExtra, hoverSmoothedSliderHeight = 0, 0, hoverExtraClearance
            local hoverProbeWidth, hoverProbeLength = 2.2, 3.5
            local hoverAssemblyForces, hoverLastAssemblySync = {}, 0
            local wheelSuspendedLastFrame, wheelSpinWasActive = false, false
            local moveAttachment, moveMotor, antiDriftForce = nil, nil, nil
            local moveSpeed, brakeRampActive = MOVE_CAR_FALLBACK_SPEED, false
            local desiredAngleUnwrapped, actualAngleUnwrapped, turnSetpointUnwrapped = 0, 0, 0
            local lastDesiredRaw, lastActualRaw = nil, nil
            local initialSeatForward, desiredWorldForward, gestureCameraForward = nil, nil, nil
            local desiredAngle, hasSteered, dragging, dragInput = 0, false, false, nil
            local dragStartPosition, moveInputActive, steeringEdgeEngaged = nil, false, false
            local connections = {}

            local wallSavedCollide, wallScanAccum = {}, 0
            local wallParams = OverlapParams.new(); wallParams.FilterType = Enum.RaycastFilterType.Exclude; wallParams.MaxParts = 0
            local floorWords = { "floor","ground","baseplate","terrain","road","street","sidewalk","pavement","asphalt","bridge","piso","suelo","calle","carretera","grass","sand","dirt" }
            local doorWallWords = { "wall","door","gate","fence","barrera","puerta","muro","pared","reja","frame","hinge","porton","barrier","blocker","collider" }
            local function isFloorPart(part)
                if not part or not part:IsA("BasePart") then return false end
                if part.Name == "TONI_STARCK_SnapCar_Floor" then return true end
                if part.CFrame.UpVector:Dot(Vector3.yAxis) < 0.72 then return false end
                local n = string.lower(part.Name)
                for _, w in ipairs(floorWords) do if string.find(n, w, 1, true) then return true end end
                return math.min(part.Size.X, part.Size.Z) >= 6 and part.Size.Y <= 4
            end
            local function isDoorOrWallPart(part)
                if not part or not part:IsA("BasePart") or not part.CanCollide or not carRoot then return false end
                if part.Name == "TONI_STARCK_SnapCar_Floor" then return false end
                if isFloorPart(part) then return false end
                local n = string.lower(part.Name)
                for _, w in ipairs(doorWallWords) do if string.find(n, w, 1, true) then return true end end
                local parentName = part.Parent and string.lower(part.Parent.Name) or ""
                for _, w in ipairs(doorWallWords) do if string.find(parentName, w, 1, true) then return true end end
                return part.Anchored and (part.Position.Y > (carRoot.Position.Y - 3.5))
            end
            local function restoreWallCollisions()
                for part, prev in pairs(wallSavedCollide) do if part and part.Parent then pcall(function() part.CanCollide = prev end) end; wallSavedCollide[part] = nil end
            end
            local function scanPassThroughWalls()
                if not live or not carModel or not carRoot or not carRoot.Parent then return end
                local excl = { carModel }; if player.Character then table.insert(excl, player.Character) end
                wallParams.FilterDescendantsInstances = excl
                local ok, parts = pcall(function() return Workspace:GetPartBoundsInRadius(carRoot.Position, 54, wallParams) end)
                if not ok or not parts then return end
                local activeSet = {}
                for _, part in ipairs(parts) do
                    if part:IsA("BasePart") and part.CanCollide and isDoorOrWallPart(part) then
                        if wallSavedCollide[part] == nil then wallSavedCollide[part] = true end
                        pcall(function() part.CanCollide = false end); activeSet[part] = true
                    end
                end
                for part, prev in pairs(wallSavedCollide) do if not activeSet[part] then if part and part.Parent then pcall(function() part.CanCollide = prev end) end; wallSavedCollide[part] = nil end end
            end

            local lastVel = Vector3.zero
            local function dampenCrashImpact()
                if not carRoot or not carRoot.Parent or carRoot.Anchored then return end
                local v = carRoot.AssemblyLinearVelocity
                if (v - lastVel).Magnitude > 28 or os.clock() < carSnapGuardUntil then carRoot.AssemblyLinearVelocity = lastVel:Lerp(v, 0.18); carRoot.AssemblyAngularVelocity = carRoot.AssemblyAngularVelocity * 0.12 end
                lastVel = carRoot.AssemblyLinearVelocity
            end

            local cameraActive, cameraView, cameraProxy = false, nil, nil
            local cameraRenderName = "TONI_JOYSTICK_NATIVE_CAMERA_" .. tostring(sessionId)
            local cameraSteerRenderName = "TONI_CAMERA_RELATIVE_ACTIVE_STEER_" .. tostring(sessionId)

            local function connect(sig, cb) local c = sig:Connect(cb); table.insert(connections, c); return c end
            local function make(cls, props, parent) local obj = Instance.new(cls); for k, v in pairs(props) do obj[k] = v end; if parent then obj.Parent = parent end; return obj end

            local accent = RED_ACCENT
            local gui = make("ScreenGui", { Name = "TONI_DIRECTION_GUI", DisplayOrder = 215, ResetOnSpawn = false, IgnoreGuiInset = true }, playerGui)

            local nativeUI = {
                names = { steeringwheel=true, steerwheel=true, vehiclewheel=true, carwheel=true, carsteeringwheel=true, vehiclesteeringwheel=true, drivesteeringwheel=true, steeringwheelgui=true, steeringwheelbutton=true, steeringwheelframe=true, steeringframe=true, wheelgui=true, wheelpanel=true, vehiclewheelgui=true, wheelcontrol=true, wheelcontrols=true },
                hidden = setmetatable({}, { __mode = "k" }),
            }
            function nativeUI.hide(obj)
                if not obj or not obj.Parent or obj:IsDescendantOf(gui) then return end
                if not (obj:IsA("GuiObject") or obj:IsA("LayerCollector")) then return end
                if not nativeUI.names[string.lower(obj.Name)] or nativeUI.hidden[obj] ~= nil then return end
                pcall(function() if obj:IsA("LayerCollector") then nativeUI.hidden[obj] = { property = "Enabled", original = obj.Enabled }; obj.Enabled = false else nativeUI.hidden[obj] = { property = "Visible", original = obj.Visible }; obj.Visible = false end end)
            end
            function nativeUI.hideAll() for _, obj in ipairs(playerGui:GetDescendants()) do nativeUI.hide(obj) end end
            function nativeUI.restore() for obj, rec in pairs(nativeUI.hidden) do if obj and obj.Parent then pcall(function() obj[rec.property] = rec.original end) end; nativeUI.hidden[obj] = nil end end
            connect(playerGui.DescendantAdded, function(obj) if carSeat and carSeat.Parent then nativeUI.hide(obj) end end)

            local WHEEL_VISUAL_SCALE = 0.84
            local ring = make("Frame", { Name = "ToniFunctionalSportWheel", AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 23, joystickYScale, 0), Size = UDim2.fromOffset(164, 164), BackgroundTransparency = 1, Active = true, Visible = false }, gui)
            make("UICorner", { CornerRadius = UDim.new(1, 0) }, ring); make("UIScale", { Name = "TONI_COMPACT_WHEEL_SCALE", Scale = WHEEL_VISUAL_SCALE }, ring)
            local knob = make("Frame", { Name = "DirectionBall", Size = UDim2.fromOffset(66, 66), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = accent, BackgroundTransparency = 1, BorderSizePixel = 0, Active = true, ZIndex = 16 }, ring)
            make("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)

            local wheelUI = {}
            do
                local wheelRed, wheelRose = Color3.fromRGB(220, 38, 38), Color3.fromRGB(254, 202, 202)
                local function wheelCircle(parent, d, col, tr, z) local p = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(d, d), BackgroundColor3 = col, BackgroundTransparency = tr, BorderSizePixel = 0, ZIndex = z }, parent); make("UICorner", { CornerRadius = UDim.new(1, 0) }, p); return p end
                local function whe
