--// GG DARK HUB //--

local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local savedPos = nil
local noclipEnabled = false

------------------------
-- GUI PRINCIPAL
------------------------

local gui = Instance.new("ScreenGui")
gui.Name = "GG_Dark_Hub"
gui.ResetOnSpawn = false
gui.Parent = game.CoreGui

-- Botão abrir painel
local openBtn = Instance.new("TextButton")
openBtn.Size = UDim2.new(0, 120, 0, 40)
openBtn.Position = UDim2.new(0, 20, 0, 200)
openBtn.Text = "Abrir GG Dark"
openBtn.BackgroundColor3 = Color3.fromRGB(140, 0, 200) -- Roxo
openBtn.TextColor3 = Color3.new(1,1,1)
openBtn.Parent = gui

-- Painel principal
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 300, 0, 350)
main.Position = UDim2.new(0, 20, 0, 250)
main.BackgroundColor3 = Color3.fromRGB(90, 0, 140)
main.Visible = false
main.Parent = gui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,40)
title.Text = "GG DARK HUB"
title.BackgroundColor3 = Color3.fromRGB(70, 0, 120)
title.TextColor3 = Color3.new(1,1,1)
title.Parent = main

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 80, 0, 35)
closeBtn.Position = UDim2.new(1, -90, 0, 5)
closeBtn.Text = "Fechar"
closeBtn.BackgroundColor3 = Color3.fromRGB(60, 0, 100)
closeBtn.TextColor3 = Color3.new(1,1,1)
closeBtn.Parent = main

------------------------
-- BOTÕES DO PAINEL
------------------------

local function makeBtn(text, posY)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -20, 0, 40)
    b.Position = UDim2.new(0, 10, 0, posY)
    b.Text = text
    b.BackgroundColor3 = Color3.fromRGB(140, 0, 200)
    b.TextColor3 = Color3.new(1,1,1)
    b.Parent = main
    return b
end

local saveBtn   = makeBtn("Salvar Posição",      60)
local tpBtn     = makeBtn("Teleportar",          110)
local speedBtn  = makeBtn("Speed",               160)
local jumpBtn   = makeBtn("Desativar Jump",      210)
local floatBtn  = makeBtn("Flutuar",             260)
local noclipBtn = makeBtn("Noclip (ON/OFF)",     310)

------------------------
-- PAINEL SPEED
------------------------

local speedPanel = Instance.new("Frame")
speedPanel.Size = UDim2.new(0, 200, 0, 140)
speedPanel.Position = UDim2.new(0, 330, 0, 250)
speedPanel.BackgroundColor3 = Color3.fromRGB(90, 0, 140)
speedPanel.Visible = false
speedPanel.Parent = gui

local speedTitle = Instance.new("TextLabel")
speedTitle.Size = UDim2.new(1,0,0,30)
speedTitle.Text = "Speed (max 100)"
speedTitle.BackgroundColor3 = Color3.fromRGB(70, 0, 120)
speedTitle.TextColor3 = Color3.new(1,1,1)
speedTitle.Parent = speedPanel

local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(1, -20, 0, 40)
speedBox.Position = UDim2.new(0, 10, 0, 40)
speedBox.PlaceholderText = "Velocidade"
speedBox.BackgroundColor3 = Color3.fromRGB(140, 0, 200)
speedBox.TextColor3 = Color3.new(1,1,1)
speedBox.Parent = speedPanel

local applySpeed = Instance.new("TextButton")
applySpeed.Size = UDim2.new(1, -20, 0, 40)
applySpeed.Position = UDim2.new(0, 10, 0, 90)
applySpeed.Text = "Aplicar"
applySpeed.BackgroundColor3 = Color3.fromRGB(140, 0, 200)
applySpeed.TextColor3 = Color3.new(1,1,1)
applySpeed.Parent = speedPanel

------------------------
-- FUNÇÕES
------------------------

-- Abrir painel
openBtn.MouseButton1Click:Connect(function()
    main.Visible = true
end)

-- Fechar painel
closeBtn.MouseButton1Click:Connect(function()
    main.Visible = false
end)

-- Salvar posição
saveBtn.MouseButton1Click:Connect(function()
    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
    if hrp then
        savedPos = hrp.CFrame
    end
end)

-- Teleportar
tpBtn.MouseButton1Click:Connect(function()
    if savedPos then
        local hrp = player.Character:FindFirstChild("HumanoidRootPart")
        if hrp then
            hrp.CFrame = savedPos
        end
    end
end)

-- Abrir speed
speedBtn.MouseButton1Click:Connect(function()
    speedPanel.Visible = not speedPanel.Visible
end)

-- Aplicar speed (MAX 100)
applySpeed.MouseButton1Click:Connect(function()
    local v = tonumber(speedBox.Text)
    if v and v <= 100 then
        player.Character.Humanoid.WalkSpeed = v
    end
end)

-- Desativar jump
jumpBtn.MouseButton1Click:Connect(function()
    player.Character.Humanoid.JumpPower = 0
end)

-- Flutuar
floatBtn.MouseButton1Click:Connect(function()
    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
    if hrp then
        local bv = Instance.new("BodyVelocity")
        bv.Velocity = Vector3.new(0, 5, 0)
        bv.MaxForce = Vector3.new(0, 5000, 0)
        bv.Parent = hrp
    end
end)

------------------------
-- NOCLIP
------------------------

noclipBtn.MouseButton1Click:Connect(function()
    noclipEnabled = not noclipEnabled
end)

game:GetService("RunService").Stepped:Connect(function()
    if noclipEnabled then
        for _, p in pairs(player.Character:GetDescendants()) do
            if p:IsA("BasePart") then
                p.CanCollide = false
            end
        end
    end
end)
