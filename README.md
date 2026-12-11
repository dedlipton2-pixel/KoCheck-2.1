--[[
    KonCheck v2.0 - Ultimate Battlegrounds Edition
    Вставляй в executor. Открыть/закрыть меню - Правый Shift.
    Бесконечная ульта работает через ReplicatedStorage.Settings.Multipliers.
]]

-- ==================== СЕРВИСЫ ====================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- ==================== СОСТОЯНИЕ ====================
local State = {
    GodMode = false,
    Fly = false,
    Shield = false,
    InfiniteUlt = false,
    SpeedBoost = false,
    UIVisible = true,
}

local Character, Humanoid, HRP
local flyConnection, flyBV, flyBG
local shieldPart
local originalWalkSpeed = 16
local ultTimerValue, ultChargeRateValue

-- ==================== АНИМАЦИЯ ЗАГРУЗКИ ====================
local loadingScreen = Instance.new("ScreenGui")
loadingScreen.Name = "KonCheck_Loading"
loadingScreen.IgnoreGuiInset = true
loadingScreen.DisplayOrder = 999
loadingScreen.Parent = PlayerGui

local loadingFrame = Instance.new("Frame")
loadingFrame.Size = UDim2.new(1, 0, 1, 0)
loadingFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 20)
loadingFrame.BorderSizePixel = 0
loadingFrame.Parent = loadingScreen

local loadingLabel = Instance.new("TextLabel")
loadingLabel.Size = UDim2.new(1, 0, 0, 50)
loadingLabel.Position = UDim2.new(0, 0, 0.4, 0)
loadingLabel.BackgroundTransparency = 1
loadingLabel.Text = "KonCheck"
loadingLabel.TextColor3 = Color3.fromRGB(0, 255, 200)
loadingLabel.TextScaled = true
loadingLabel.Font = Enum.Font.GothamBold
loadingLabel.Parent = loadingFrame

local loadingBarBG = Instance.new("Frame")
loadingBarBG.Size = UDim2.new(0.4, 0, 0, 8)
loadingBarBG.Position = UDim2.new(0.3, 0, 0.55, 0)
loadingBarBG.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
loadingBarBG.BorderSizePixel = 0
loadingBarBG.Parent = loadingFrame

local loadingBar = Instance.new("Frame")
loadingBar.Size = UDim2.new(0, 0, 1, 0)
loadingBar.BackgroundColor3 = Color3.fromRGB(0, 255, 200)
loadingBar.BorderSizePixel = 0
loadingBar.Parent = loadingBarBG

local barTween = TweenService:Create(loadingBar, TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(1, 0, 1, 0)})
barTween:Play()
barTween.Completed:Wait()

loadingLabel.Text = "Готово!"
task.wait(0.5)

local fadeOut = TweenService:Create(loadingFrame, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundTransparency = 1})
local labelFade = TweenService:Create(loadingLabel, TweenInfo.new(0.8), {TextTransparency = 1})
local barFade = TweenService:Create(loadingBarBG, TweenInfo.new(0.8), {BackgroundTransparency = 1})
fadeOut:Play() labelFade:Play() barFade:Play()
fadeOut.Completed:Wait()
loadingScreen:Destroy()

-- ==================== ОСНОВНОЕ МЕНЮ (GUI) ====================
local mainGui = Instance.new("ScreenGui")
mainGui.Name = "KonCheck_Main"
mainGui.IgnoreGuiInset = true
mainGui.DisplayOrder = 100
mainGui.Parent = PlayerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 320, 0, 480)
mainFrame.Position = UDim2.new(0.5, -160, 0.5, -240)
mainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = mainGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = mainFrame

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(0, 255, 200)
stroke.Thickness = 2
stroke.Transparency = 0.5
stroke.Parent = mainFrame

-- Заголовок
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 45)
titleBar.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 12)
titleCorner.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -50, 1, 0)
titleLabel.Position = UDim2.new(0, 15, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "⚡ KonCheck | UBG"
titleLabel.TextColor3 = Color3.fromRGB(0, 255, 200)
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 20
titleLabel.Parent = titleBar

-- Кнопка закрытия
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 35, 0, 35)
closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 16
closeBtn.Parent = titleBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeBtn

-- Контейнер для кнопок
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, -20, 1, -60)
scrollFrame.Position = UDim2.new(0, 10, 0, 55)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.ScrollBarThickness = 4
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(0, 255, 200)
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
scrollFrame.Parent = mainFrame

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 8)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = scrollFrame

-- ==================== СОЗДАНИЕ КНОПОК-ПЕРЕКЛЮЧАТЕЛЕЙ ====================
-- Сохраняем ссылки на кнопки, чтобы обновлять их текст
local toggleButtons = {}

local function createToggleButton(name, layoutOrder, initialState, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 48)
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 50)
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 15
    btn.LayoutOrder = layoutOrder
    btn.Text = name .. ": " .. (initialState and "ВКЛ" or "ВЫКЛ")
    btn.Parent = scrollFrame

    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 8)
    btnCorner.Parent = btn

    local btnStroke = Instance.new("UIStroke")
    btnStroke.Color = Color3.fromRGB(0, 255, 200)
    btnStroke.Thickness = 1
    btnStroke.Transparency = 0.7
    btnStroke.Parent = btn

    -- Анимации наведения
    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(45, 45, 70)}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 30, 50)}):Play()
    end)

    btn.MouseButton1Click:Connect(function()
        -- Визуальный отклик
        TweenService:Create(btn, TweenInfo.new(0.08), {Size = UDim2.new(1, 0, 0, 42)}):Play()
        task.wait(0.08)
        TweenService:Create(btn, TweenInfo.new(0.08), {Size = UDim2.new(1, 0, 0, 48)}):Play()

        local newState = callback()
        if newState ~= nil then
            btn.Text = name .. ": " .. (newState and "ВКЛ" or "ВЫКЛ")
        end
    end)

    toggleButtons[name] = btn
    return btn
end

-- ==================== ФУНКЦИИ ПЕРСОНАЖА ====================
local function onCharacterAdded(char)
    Character = char
    Humanoid = char:WaitForChild("Humanoid")
    HRP = char:WaitForChild("HumanoidRootPart")
    originalWalkSpeed = Humanoid.WalkSpeed

    if State.GodMode then
        Humanoid.MaxHealth = math.huge
        Humanoid.Health = math.huge
    end
    if State.SpeedBoost then
        Humanoid.WalkSpeed = 100
    end
    -- Если полёт был включён до респавна, его нужно перезапустить вручную
    if State.Fly then
        State.Fly = false
        local flyBtn = toggleButtons["✈️ Полет"]
        if flyBtn then flyBtn.Text = "✈️ Полет: ВЫКЛ" end
    end
    -- Щит после респавна пропадает, обновляем состояние
    if State.Shield then
        State.Shield = false
        local shieldBtn = toggleButtons["🔰 Щит"]
        if shieldBtn then shieldBtn.Text = "🔰 Щит: ВЫКЛ" end
    end
end

LocalPlayer.CharacterAdded:Connect(onCharacterAdded)
if LocalPlayer.Character then
    onCharacterAdded(LocalPlayer.Character)
end

-- ==================== 1. БЕССМЕРТИЕ ====================
local function toggleGodMode()
    State.GodMode = not State.GodMode
    if Humanoid then
        if State.GodMode then
            Humanoid.MaxHealth = math.huge
            Humanoid.Health = math.huge
        else
            Humanoid.MaxHealth = 100
            Humanoid.Health = 100
        end
    end
    return State.GodMode
end

-- ==================== 2. ПОЛЁТ ====================
local function startFly()
    if not HRP or not Humanoid then return end
    if flyConnection then return end

    Humanoid.PlatformStand = true
    flyBV = Instance.new("BodyVelocity")
    flyBV.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
    flyBV.Velocity = Vector3.new(0, 0, 0)
    flyBV.Parent = HRP

    flyBG = Instance.new("BodyGyro")
    flyBG.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
    flyBG.P = 3000
    flyBG.CFrame = HRP.CFrame
    flyBG.Parent = HRP

    flyConnection = RunService.RenderStepped:Connect(function()
        if not HRP or not flyBV or not flyBG then return end
        local cam = workspace.CurrentCamera
        local camCF = cam.CFrame
        local move = Vector3.new(0, 0, 0)

        if UserInputService:IsKeyDown(Enum.KeyCode.W) then move = move + camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then move = move - camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then move = move - camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then move = move + camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move = move + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then move = move - Vector3.new(0, 1, 0) end

        flyBV.Velocity = move * 55
        flyBG.CFrame = camCF
    end)
end

local function stopFly()
    if flyConnection then flyConnection:Disconnect() flyConnection = nil end
    if flyBV then flyBV:Destroy() flyBV = nil end
    if flyBG then flyBG:Destroy() flyBG = nil end
    if Humanoid then Humanoid.PlatformStand = false end
end

local function toggleFly()
    State.Fly = not State.Fly
    if State.Fly then startFly() else stopFly() end
    return State.Fly
end

-- ==================== 3. ЩИТ ====================
local function toggleShield()
    State.Shield = not State.Shield
    if State.Shield then
        shieldPart = Instance.new("Part")
        shieldPart.Name = "KonCheck_Shield"
        shieldPart.Shape = Enum.PartType.Ball
        shieldPart.Size = Vector3.new(8, 8, 8)
        shieldPart.Transparency = 0.6
        shieldPart.Color = Color3.fromRGB(0, 255, 200)
        shieldPart.Material = Enum.Material.ForceField
        shieldPart.CanCollide = false
        shieldPart.Anchored = false
        shieldPart.Parent = Character
        shieldPart.CFrame = HRP.CFrame

        local weld = Instance.new("WeldConstraint")
        weld.Part0 = HRP
        weld.Part1 = shieldPart
        weld.Parent = shieldPart
    else
        if shieldPart then shieldPart:Destroy() shieldPart = nil end
    end
    return State.Shield
end

-- ==================== 4. УБИТЬ ВСЕХ ====================
local function killAll()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local targetHumanoid = player.Character:FindFirstChildOfClass("Humanoid")
            if targetHumanoid then
                targetHumanoid.Health = 0
            end
        end
    end
end

-- ==================== 5. БЕСКОНЕЧНАЯ УЛЬТА (Ultimate Battlegrounds) ====================
-- В этой игре ульта управляется через ReplicatedStorage.Settings.Multipliers
local function initUltValues()
    local settings = ReplicatedStorage:FindFirstChild("Settings")
    if not settings then return false end
    local multipliers = settings:FindFirstChild("Multipliers")
    if not multipliers then return false end

    ultTimerValue = multipliers:FindFirstChild("UltimateTimer")
    ultChargeRateValue = multipliers:FindFirstChild("ChargeRate")
    return ultTimerValue ~= nil and ultChargeRateValue ~= nil
end

-- Пытаемся найти значения при запуске
local ultAvailable = initUltValues()

local function toggleInfiniteUlt()
    if not ultAvailable then
        -- Пробуем найти еще раз (вдруг настройки загрузились позже)
        ultAvailable = initUltValues()
        if not ultAvailable then
            return State.InfiniteUlt -- Возвращаем текущее состояние, не меняем
        end
    end

    State.InfiniteUlt = not State.InfiniteUlt

    if State.InfiniteUlt then
        -- Огромный таймер ульты и мгновенный заряд
        ultTimerValue.Value = 32179012381234
        ultChargeRateValue.Value = 32179012381234
    else
        -- Возвращаем стандартные значения (примерные)
        ultTimerValue.Value = 1
        ultChargeRateValue.Value = 1
    end

    return State.InfiniteUlt
end

-- ==================== 6. СКОРОСТЬ ====================
local function toggleSpeedBoost()
    State.SpeedBoost = not State.SpeedBoost
    if Humanoid then
        Humanoid.WalkSpeed = State.SpeedBoost and 100 or originalWalkSpeed
    end
    return State.SpeedBoost
end

-- ==================== ИНИЦИАЛИЗАЦИЯ КНОПОК ====================
createToggleButton("🛡️ Бессмертие", 1, State.GodMode, toggleGodMode)
createToggleButton("✈️ Полет", 2, State.Fly, toggleFly)
createToggleButton("🔰 Щит", 3, State.Shield, toggleShield)
createToggleButton("💀 Убить всех", 4, false, function()
    killAll()
    -- Это кнопка-действие, не переключатель. Возвращаем nil, чтобы текст не менялся.
    return nil
end)
createToggleButton("⚡ Бесконечная ульта", 5, State.InfiniteUlt, toggleInfiniteUlt)
createToggleButton("💨 Скорость", 6, State.SpeedBoost, toggleSpeedBoost)

-- ==================== АНИМАЦИЯ ОТКРЫТИЯ/ЗАКРЫТИЯ ====================
local isOpen = true

local function toggleUI()
    isOpen = not isOpen
    if isOpen then
        mainFrame.Visible = true
        mainFrame.Size = UDim2.new(0, 0, 0, 0)
        TweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
            Size = UDim2.new(0, 320, 0, 480)
        }):Play()
    else
        TweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Size = UDim2.new(0, 0, 0, 0)
        }):Play()
        task.wait(0.3)
        mainFrame.Visible = false
    end
end

closeBtn.MouseButton1Click:Connect(toggleUI)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        toggleUI()
    end
end)

-- ==================== ПЕРЕТАСКИВАНИЕ ОКНА ====================
local dragging = false
local dragStart, startPos

titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- Начальное состояние
mainFrame.Visible = true
