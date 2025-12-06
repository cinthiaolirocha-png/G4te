--===[ VELOZ HUB | Key System by theo666 ]===--

local Key = "Velozhub273792789278797892798279987892789729887ofc"
local ExpirationDays = 3
local Link = "https://rkns.link/dho05"
local HubScript = "https://raw.githubusercontent.com/cinthiaolirocha-png/Veloz-hub-2025-natal/refs/heads/main/README.md"

local player = game:GetService("Players").LocalPlayer
local HttpService = game:GetService("HttpService")

local FileName = "VelozHubKey.txt"

-- Funções para salvar e carregar timestamp
local function saveTimestamp(timestamp)
    if writefile then
        writefile(FileName, tostring(timestamp))
    end
end

local function loadTimestamp()
    if isfile and isfile(FileName) then
        local content = readfile(FileName)
        return tonumber(content) or 0
    end
    return 0
end

-- Checar se key ainda é válida
local currentTime = os.time()
local savedTime = loadTimestamp()
if savedTime > currentTime then
    print("Key ainda válida! Acessando hub...")
    loadstring(game:HttpGet(HubScript))()
    return
end

--===[ GUI Key System ]===--
local ScreenGui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
ScreenGui.Name = "VelozHubGui"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 300, 0, 250)
Frame.Position = UDim2.new(0.5, -150, 0.5, -125)
Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Frame.Active = true
Frame.Draggable = true

-- Título
local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, -20, 0, 40)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Text = "Veloz Hub | by theo666"
Title.Font = Enum.Font.SourceSansBold
Title.TextScaled = true

-- TextBox da Key
local TextBox = Instance.new("TextBox", Frame)
TextBox.Size = UDim2.new(1, -20, 0, 40)
TextBox.Position = UDim2.new(0, 10, 0, 50)
TextBox.PlaceholderText = "Digite sua Key..."
TextBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
TextBox.TextColor3 = Color3.new(1,1,1)

-- Botão Verificar Key
local Button = Instance.new("TextButton", Frame)
Button.Size = UDim2.new(1, -20, 0, 40)
Button.Position = UDim2.new(0, 10, 0, 100)
Button.Text = "Verificar Key"
Button.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
Button.TextColor3 = Color3.new(1,1,1)

-- Botão Get Key
local GetKeyButton = Instance.new("TextButton", Frame)
GetKeyButton.Size = UDim2.new(1, -20, 0, 40)
GetKeyButton.Position = UDim2.new(0, 10, 0, 150)
GetKeyButton.Text = "Get Key"
GetKeyButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
GetKeyButton.TextColor3 = Color3.new(1,1,1)

-- Status
local Status = Instance.new("TextLabel", Frame)
Status.Size = UDim2.new(1, -20, 0, 40)
Status.Position = UDim2.new(0, 10, 0, 200)
Status.BackgroundTransparency = 1
Status.TextColor3 = Color3.new(1,1,1)
Status.Text = ""

-- Verificar Key
Button.MouseButton1Click:Connect(function()
    if TextBox.Text == Key then
        Status.Text = "Key correta! Acessando hub..."
        local expireTime = os.time() + ExpirationDays*24*60*60
        saveTimestamp(expireTime)
        wait(1)
        ScreenGui:Destroy()
        -- Executa o hub
        loadstring(game:HttpGet(HubScript))()
    else
        Status.Text = "Key incorreta!"
    end
end)

-- Get Key Button
GetKeyButton.MouseButton1Click:Connect(function()
    if setclipboard then
        setclipboard(Link)
        Status.Text = "Link copiado!"
    else
        Status.Text = "Não é possível copiar no seu executor."
    end
end)
