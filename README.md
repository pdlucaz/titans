# titans
-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- Variáveis principais
local Character, Humanoid, RootPart
local teleportEnabled = true
local canTeleport = true
local currentTarget = nil
local TPCooldown = 1
local SafePlatformHeight = 500
local LowHealthThreshold = 0.7
local SafePlatform
local floating = false

-- Função atualizar personagem após morte/reset
local function refreshCharacter()
    Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    Humanoid = Character:WaitForChild("Humanoid")
    RootPart = Character:WaitForChild("HumanoidRootPart")
end
refreshCharacter()
LocalPlayer.CharacterAdded:Connect(refreshCharacter)

-- Criar plataforma
local function createPlatform(pos)
    if SafePlatform then SafePlatform:Destroy() end
    SafePlatform = Instance.new("Part")
    SafePlatform.Size = Vector3.new(60, 1, 60)
    SafePlatform.Anchored = true
    SafePlatform.CanCollide = true
    SafePlatform.Position = pos + Vector3.new(0, SafePlatformHeight, 0)
    SafePlatform.Color = Color3.fromRGB(128,128,128)
    SafePlatform.Parent = workspace
end

-- Escolher próximo player
local function chooseNextPlayer(forceChange)
    local availablePlayers = {}
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and plr.Character:FindFirstChild("Humanoid").Health > 0 then
            table.insert(availablePlayers, plr)
        end
    end
    if #availablePlayers == 0 then
        currentTarget = nil
        return
    end
    if forceChange and currentTarget then
        for i, plr in ipairs(availablePlayers) do
            if plr == currentTarget then
                table.remove(availablePlayers, i)
                break
            end
        end
    end
    if #availablePlayers > 0 then
        currentTarget = availablePlayers[math.random(1, #availablePlayers)]
    end
end

-- TP atrás do alvo
local function tpBehindTarget(target)
    if not target or not target.Character then return end
    local targetHum = target.Character:FindFirstChild("Humanoid")
    local targetRoot = target.Character:FindFirstChild("HumanoidRootPart")
    if not targetRoot or targetHum.Health <= 0 then return end
    local behindPos = targetRoot.Position - (targetRoot.CFrame.LookVector * 4)
    RootPart.CFrame = CFrame.new(behindPos, targetRoot.Position)
end

-- Monitor principal
RunService.RenderStepped:Connect(function()
    if not Humanoid or not RootPart then return end

    -- vida baixa → plataforma
    if Humanoid.Health / Humanoid.MaxHealth <= LowHealthThreshold then
        canTeleport = false
        if not SafePlatform then
            createPlatform(RootPart.Position)
        end
        RootPart.CFrame = SafePlatform.CFrame + Vector3.new(0, 5, 0)
    elseif Humanoid.Health / Humanoid.MaxHealth >= 0.99 then
        canTeleport = true
        if SafePlatform then
            SafePlatform:Destroy()
            SafePlatform = nil
        end
    end

    -- segurar player na plataforma
    if SafePlatform and (RootPart.Position - SafePlatform.Position).Magnitude > 30 then
        RootPart.CFrame = SafePlatform.CFrame + Vector3.new(0, 5, 0)
    end

    -- mover plataforma se alguém chegar perto
    if SafePlatform then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local dist = (plr.Character.HumanoidRootPart.Position - SafePlatform.Position).Magnitude
                if dist < 50 then
                    local dir = (SafePlatform.Position - plr.Character.HumanoidRootPart.Position).Unit
                    local newPos = SafePlatform.Position + dir * 500
                    createPlatform(newPos)
                    RootPart.CFrame = SafePlatform.CFrame + Vector3.new(0, 5, 0)
                end
            end
        end
    end

    -- planar mas ainda andar normal
    if floating then
        Humanoid:ChangeState(Enum.HumanoidStateType.Running)
        RootPart.Velocity = Vector3.new(RootPart.Velocity.X, 0, RootPart.Velocity.Z)
    end
end)

-- Loop de teleporte
task.spawn(function()
    while true do
        if teleportEnabled and canTeleport and RootPart then
            if not currentTarget then
                chooseNextPlayer()
            end
            if currentTarget then
                tpBehindTarget(currentTarget)
                if currentTarget.Character and currentTarget.Character:FindFirstChild("Humanoid") and currentTarget.Character.Humanoid.Health <= 0 then
                    chooseNextPlayer(true)
                end
            end
            task.wait(TPCooldown)
        else
            task.wait(0.2)
        end
    end
end)

-- UI principal (fixa no PlayerGui mesmo após respawn)
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "TPGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = PlayerGui

-- Frame principal
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0,200,0,250)
MainFrame.Position = UDim2.new(0,50,0,50)
MainFrame.BackgroundColor3 = Color3.fromRGB(40,40,40)
MainFrame.Visible = false
MainFrame.Parent = ScreenGui

-- Botão abrir/fechar
local ToggleUI = Instance.new("TextButton")
ToggleUI.Size = UDim2.new(0,100,0,30)
ToggleUI.Position = UDim2.new(0,10,0,10)
ToggleUI.Text = "Abrir Menu"
ToggleUI.Parent = ScreenGui
ToggleUI.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
    ToggleUI.Text = MainFrame.Visible and "Fechar Menu" or "Abrir Menu"
end)

-- TextBox cooldown
local TextBox = Instance.new("TextBox")
TextBox.Size = UDim2.new(0,120,0,30)
TextBox.Position = UDim2.new(0,40,0,20)
TextBox.PlaceholderText = "Cooldown"
TextBox.Text = tostring(TPCooldown)
TextBox.Parent = MainFrame
TextBox.FocusLost:Connect(function()
    local value = tonumber(TextBox.Text)
    if value and value > 0 then
        TPCooldown = value
    end
end)

-- Toggle TP
local ToggleTP = Instance.new("TextButton")
ToggleTP.Size = UDim2.new(0,120,0,30)
ToggleTP.Position = UDim2.new(0,40,0,70)
ToggleTP.Text = "TP: ON"
ToggleTP.Parent = MainFrame
ToggleTP.MouseButton1Click:Connect(function()
    teleportEnabled = not teleportEnabled
    ToggleTP.Text = teleportEnabled and "TP: ON" or "TP: OFF"
end)

-- Botão trocar jogador
local ChangeBtn = Instance.new("TextButton")
ChangeBtn.Size = UDim2.new(0,150,0,30)
ChangeBtn.Position = UDim2.new(0,25,0,120)
ChangeBtn.Text = "Trocar Jogador"
ChangeBtn.Parent = MainFrame
ChangeBtn.MouseButton1Click:Connect(function()
    local oldTarget = currentTarget
    chooseNextPlayer(true)
    if currentTarget and currentTarget ~= oldTarget then
        ChangeBtn.Text = "Novo: " .. currentTarget.Name
    else
        ChangeBtn.Text = "Sem outro jogador!"
        task.wait(1.5)
        ChangeBtn.Text = "Trocar Jogador"
    end
end)

-- Toggle Planar
local ToggleFloat = Instance.new("TextButton")
ToggleFloat.Size = UDim2.new(0,150,0,30)
ToggleFloat.Position = UDim2.new(0,25,0,170)
ToggleFloat.Text = "Planar: OFF"
ToggleFloat.Parent = MainFrame
ToggleFloat.MouseButton1Click:Connect(function()
    floating = not floating
    ToggleFloat.Text = floating and "Planar: ON" or "Planar: OFF"
end)
