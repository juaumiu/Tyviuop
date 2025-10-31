-- Variáveis principais
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")

-- Menu GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game.CoreGui

local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 220, 0, 160)
Frame.Position = UDim2.new(0, 30, 0, 30)
Frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
Frame.Visible = false
Frame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -40, 0, 30)
Title.Position = UDim2.new(0, 0, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "Menu ESP"
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 22
Title.Parent = Frame

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 40, 0, 30)
CloseBtn.Position = UDim2.new(1, -40, 0, 0)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.new(1,0.4,0.4)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Font = Enum.Font.SourceSansBold
CloseBtn.TextSize = 22
CloseBtn.Parent = Frame

local EspPlayerBtn = Instance.new("TextButton")
EspPlayerBtn.Size = UDim2.new(1, -20, 0, 40)
EspPlayerBtn.Position = UDim2.new(0, 10, 0, 50)
EspPlayerBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
EspPlayerBtn.Text = "ESP Jogadores"
EspPlayerBtn.TextColor3 = Color3.new(1,1,1)
EspPlayerBtn.Font = Enum.Font.SourceSans
EspPlayerBtn.TextSize = 20
EspPlayerBtn.Parent = Frame

local EspPcBtn = Instance.new("TextButton")
EspPcBtn.Size = UDim2.new(1, -20, 0, 40)
EspPcBtn.Position = UDim2.new(0, 10, 0, 100)
EspPcBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
EspPcBtn.Text = "ESP Computador"
EspPcBtn.TextColor3 = Color3.new(1,1,1)
EspPcBtn.Font = Enum.Font.SourceSans
EspPcBtn.TextSize = 20
EspPcBtn.Parent = Frame

-- Botão de abrir menu
local OpenBtn = Instance.new("TextButton")
OpenBtn.Size = UDim2.new(0, 60, 0, 30)
OpenBtn.Position = UDim2.new(0, 30, 0, 200)
OpenBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
OpenBtn.Text = "Menu"
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Font = Enum.Font.SourceSansBold
OpenBtn.TextSize = 20
OpenBtn.Parent = ScreenGui

-- Funções de ESP
local playerHighlights = {}
local playerTexts = {}
local pcHighlights = {}
local pcTexts = {}

local function removePlayerESP()
    for _, h in pairs(playerHighlights) do h:Destroy() end
    for _, t in pairs(playerTexts) do t:Destroy() end
    playerHighlights = {}
    playerTexts = {}
end

local function removePcESP()
    for _, h in pairs(pcHighlights) do h:Destroy() end
    for _, t in pairs(pcTexts) do t:Destroy() end
    pcHighlights = {}
    pcTexts = {}
end

local function createBillboard(parent, text, color)
    local bb = Instance.new("BillboardGui")
    bb.Adornee = parent
    bb.Size = UDim2.new(0,100,0,40)
    bb.AlwaysOnTop = true
    bb.StudsOffset = Vector3.new(0, 2, 0)
    local lbl = Instance.new("TextLabel", bb)
    lbl.Size = UDim2.new(1,0,1,0)
    lbl.BackgroundTransparency = 1
    lbl.TextColor3 = color
    lbl.TextStrokeTransparency = 0.3
    lbl.Font = Enum.Font.SourceSansBold
    lbl.TextSize = 18
    lbl.Text = text
    return bb, lbl
end

local espPlayersActive = false
local espPCActive = false

local function updatePlayerESP()
    removePlayerESP()
    if not espPlayersActive then return end
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local char = p.Character
            local highlight = Instance.new("Highlight")
            highlight.Adornee = char
            highlight.FillColor = Color3.new(1,0,0)
            highlight.OutlineColor = Color3.new(0.4,0,0)
            highlight.FillTransparency = 0.6
            highlight.OutlineTransparency = 0.3
            highlight.Parent = char
            table.insert(playerHighlights, highlight)

            local root = char:FindFirstChild("HumanoidRootPart")
            local bb, lbl = createBillboard(root, "", Color3.new(1,0.2,0.2))
            bb.Parent = root
            table.insert(playerTexts, bb)
        end
    end
end

local function updatePcESP()
    removePcESP()
    if not espPCActive then return end
    local pcs = Workspace:FindFirstChild("Computadores")
    if pcs then
        for _, pc in ipairs(pcs:GetChildren()) do
            if pc:IsA("Model") and pc.PrimaryPart then
                local highlight = Instance.new("Highlight")
                highlight.Adornee = pc
                highlight.FillColor = Color3.new(1,0.5,0)
                highlight.OutlineColor = Color3.new(0.5,0.25,0)
                highlight.FillTransparency = 0.6
                highlight.OutlineTransparency = 0.3
                highlight.Parent = pc
                table.insert(pcHighlights, highlight)

                local bb, lbl = createBillboard(pc.PrimaryPart, "", Color3.new(1,0.5,0))
                bb.Parent = pc.PrimaryPart
                table.insert(pcTexts, bb)
            end
        end
    end
end

-- Atualização das distâncias
RunService.RenderStepped:Connect(function()
    if espPlayersActive then
        for i, p in ipairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and playerTexts[i] then
                local dist = (LocalPlayer.Character.HumanoidRootPart.Position - p.Character.HumanoidRootPart.Position).Magnitude
                playerTexts[i].TextLabel.Text = string.format("%s | %.1fm", p.Name, dist)
            end
        end
    end
    if espPCActive then
        local pcs = Workspace:FindFirstChild("Computadores")
        if pcs then
            for i, pc in ipairs(pcs:GetChildren()) do
                if pc:IsA("Model") and pc.PrimaryPart and pcTexts[i] and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                    local dist = (LocalPlayer.Character.HumanoidRootPart.Position - pc.PrimaryPart.Position).Magnitude
                    pcTexts[i].TextLabel.Text = string.format("PC | %.1fm", dist)
                end
            end
        end
    end
end)

-- Botões do menu
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
    OpenBtn.Visible = true
end)

EspPlayerBtn.MouseButton1Click:Connect(function()
    espPlayersActive = not espPlayersActive
    EspPlayerBtn.BackgroundColor3 = espPlayersActive and Color3.fromRGB(160, 60, 60) or Color3.fromRGB(60, 60, 60)
    updatePlayerESP()
end)

EspPcBtn.MouseButton1Click:Connect(function()
    espPCActive = not espPCActive
    EspPcBtn.BackgroundColor3 = espPCActive and Color3.fromRGB(200, 120, 60) or Color3.fromRGB(60, 60, 60)
    updatePcESP()
end)

-- Atualiza ESP ao entrar/renascer
Players.PlayerAdded:Connect(function() if espPlayersActive then updatePlayerESP() end end)
Players.PlayerRemoving:Connect(function() if espPlayersActive then updatePlayerESP() end end)
if LocalPlayer.Character then
    LocalPlayer.CharacterAdded:Connect(function()
        if espPlayersActive then updatePlayerESP() end
        if espPCActive then updatePcESP() end
    end)
end

print("Menu ESP carregado!")
