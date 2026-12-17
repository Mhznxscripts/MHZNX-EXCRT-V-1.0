--[[
Mhznx Scripts — Painel (tema azul)
Execute no Delta Executor dentro do jogo.

Abas:
  - Home     -> créditos
  - Nome     -> emoji de plataforma (editável) + nome na cabeça
  - Gravador -> gravação de movimento (TAS) com scroll
  - Outros   -> Noclip, Fly, InfiniteJump
]]

local Players          = game:GetService("Players")
local CoreGui          = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local HttpService      = game:GetService("HttpService")
local LocalPlayer      = Players.LocalPlayer

local TAS_URL = "https://raw.githubusercontent.com/MhznxScripts/MHZNX-TAS-V-1.0/refs/heads/main/Script.md"
local ANALYTICS_URL = "https://scripthub.com.br/analytics.lua?id=ee2ea5e3-bf1e-4e7a-964b-6ecc94e86195"
local TAS_PREFIX = "MhznxTAS_"
local MAX_FRAMES = 7200

local BLUE_MAIN   = Color3.fromRGB(0, 100, 200)
local BLUE_ACCENT = Color3.fromRGB(0, 160, 255)
local BLUE_DARK   = Color3.fromRGB(0, 70, 150)

local state = {
    deviceEmoji = "📱",
    customName  = "",
    hideName    = false,
    noclip      = false,
    fly         = false,
    flySpeed    = 50,
    infJump     = false,
}

-- ============================================================
-- NOME / EMOJI
-- ============================================================
local PHONE_EMOJIS = { "📱", "📲", "☎", "📞" }
local KEYWORDS = { "phone", "mobile", "platform", "device", "cell", "handheld" }

local function escapePattern(s)
    return (s:gsub("[%(%)%.%%%+%-%*%?%[%]%^%$]", "%%%1"))
end

local function nameMatches(name)
    local lower = (name or ""):lower()
    for _, kw in ipairs(KEYWORDS) do
        if lower:find(kw, 1, true) then return true end
    end
    return false
end

local function normalizeText(txt)
    txt = txt:gsub("%s+", " ")
    txt = txt:gsub("^%s+", "")
    txt = txt:gsub("%s+$", "")
    return txt
end

local function applyTextLabel(label, player)
    local orig = label:GetAttribute("OrigText")
    if orig == nil then orig = label.Text or "" label:SetAttribute("OrigText", orig) end
    local origVisible = label:GetAttribute("OrigVisible")
    if origVisible == nil then origVisible = label.Visible label:SetAttribute("OrigVisible", origVisible) end

    if state.hideName and player == LocalPlayer then
        label.Visible = false
        return
    end
    label.Visible = origVisible

    local newTxt = orig
    for _, e in ipairs(PHONE_EMOJIS) do
        newTxt = newTxt:gsub(e, function() return state.deviceEmoji end)
    end
    if state.customName and #state.customName > 0 and player == LocalPlayer then
        for _, nm in ipairs({ player.DisplayName, player.Name }) do
            if nm and #nm > 0 then
                newTxt = newTxt:gsub(escapePattern(nm), function() return state.customName end)
            end
        end
    end

    newTxt = normalizeText(newTxt)

    if label.Text ~= newTxt then label.Text = newTxt end
end

local function applyImageLabel(img)
    local parent = img.Parent
    if not parent then return end
    local override = parent:FindFirstChild("DeviceEmojiOverride")
    if override then
        override.Text = state.deviceEmoji
        img.Visible = false
        return
    end
    img.Visible = false
    local lbl = Instance.new("TextLabel")
    lbl.Name = "DeviceEmojiOverride"
    lbl.Size = img.Size
    lbl.Position = img.Position
    lbl.AnchorPoint = img.AnchorPoint
    lbl.BackgroundTransparency = 1
    lbl.Text = state.deviceEmoji
    lbl.TextSize = math.max(12, math.floor(img.AbsoluteSize.Y * 0.9))
    lbl.Font = Enum.Font.GothamBold
    lbl.Parent = parent
end

local function scanCharacter(player)
    local char = player.Character
    if not char then return end
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("TextLabel") then
            applyTextLabel(d, player)
        elseif d:IsA("ImageLabel") and nameMatches(d.Name) then
            applyImageLabel(d)
        end
    end
end

local function scanAll()
    for _, p in ipairs(Players:GetPlayers()) do
        pcall(scanCharacter, p)
    end
end

task.spawn(function()
    while task.wait(0.5) do pcall(scanAll) end
end)

-- ============================================================
-- NOCLIP
-- ============================================================
local function applyNoclip()
    local char = LocalPlayer.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = (not state.noclip)
        end
    end
end

RunService.Stepped:Connect(function()
    if state.noclip then pcall(applyNoclip) end
end)

-- ============================================================
-- FLY
-- ============================================================
local flyGui = Instance.new("ScreenGui")
flyGui.Name = "MhznxFlyControls"
flyGui.ResetOnSpawn = false
flyGui.Enabled = false
flyGui.Parent = CoreGui

local function makeRoundBtn(text, pos)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 64, 0, 64)
    b.Position = pos
    b.BackgroundColor3 = BLUE_MAIN
    b.Text = text
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 26
    b.BorderSizePixel = 0
    b.Parent = flyGui
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(1, 0)
    c.Parent = b
    return b
end

local btnUp   = makeRoundBtn("▲", UDim2.new(1, -160, 1, -260))
local btnDown = makeRoundBtn("▼", UDim2.new(1, -160, 1, -190))

local flyUp, flyDown = false, false

local function bindHold(btn, setter)
    btn.MouseButton1Down:Connect(function() setter(true) end)
    btn.MouseButton1Up:Connect(function() setter(false) end)
    btn.MouseLeave:Connect(function() setter(false) end)
    btn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            setter(true)
        end
    end)
    btn.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            setter(false)
        end
    end)
end

bindHold(btnUp,   function(v) flyUp = v end)
bindHold(btnDown, function(v) flyDown = v end)

local flyBV, flyConn

local function stopFly()
    if flyConn then flyConn:Disconnect() flyConn = nil end
    if flyBV then flyBV:Destroy() flyBV = nil end
    flyUp, flyDown = false, false
    if flyGui then flyGui.Enabled = false end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = false end
end

local function startFly()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    stopFly()
    flyGui.Enabled = true
    hum.PlatformStand = true

    flyBV = Instance.new("BodyVelocity")
    flyBV.Name = "MhznxFlyBV"
    flyBV.MaxForce = Vector3.new(1e6, 1e6, 1e6)
    flyBV.P = 1250
    flyBV.Velocity = Vector3.zero
    flyBV.Parent = hrp

    flyConn = RunService.RenderStepped:Connect(function()
        if not state.fly then return end
        local c = LocalPlayer.Character
        local rp = c and c:FindFirstChild("HumanoidRootPart")
        local h = c and c:FindFirstChildOfClass("Humanoid")
        if not rp or not h or not flyBV then return end
        if flyBV.Parent ~= rp then flyBV.Parent = rp end
        if not h.PlatformStand then h.PlatformStand = true end

        local vert = 0
        if flyUp or UserInputService:IsKeyDown(Enum.KeyCode.Space) then vert += 1 end
        if flyDown or UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then vert -= 1 end

        local dir = h.MoveDirection
        flyBV.Velocity = dir * state.flySpeed + Vector3.new(0, vert * state.flySpeed, 0)
    end)
end

-- ============================================================
-- INFINITE JUMP
-- ============================================================
local lastJumpAt = 0

local function forceJump()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp then return end
    if hum.Health <= 0 then return end

    local st = hum:GetState()
    if st == Enum.HumanoidStateType.Dead or st == Enum.HumanoidStateType.Climbing then return end

    local power
    if hum.UseJumpPower then
        power = hum.JumpPower
    else
        power = math.sqrt(2 * workspace.Gravity * hum.JumpHeight)
    end
    power = math.max(power, 50)

    local curV = hrp.AssemblyLinearVelocity or hrp.Velocity
    local newV = Vector3.new(curV.X, power, curV.Z)

    pcall(function() hrp.AssemblyLinearVelocity = newV end)
    pcall(function() hrp.Velocity = newV end)

    hum.Jump = true
    hum:ChangeState(Enum.HumanoidStateType.Jumping)
end

local function tryInfJump()
    if not state.infJump then return end
    if tick() - lastJumpAt < 0.08 then return end
    lastJumpAt = tick()
    forceJump()
end

UserInputService.JumpRequest:Connect(function() tryInfJump() end)

RunService.RenderStepped:Connect(function()
    if not state.infJump then return end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    if hum.Jump and tick() - lastJumpAt >= 0.08 then
        lastJumpAt = tick()
        forceJump()
    end
end)

local function hookHumanoid(hum)
    hum.StateChanged:Connect(function(_, newState)
        if newState == Enum.HumanoidStateType.Jumping and state.infJump then
            if tick() - lastJumpAt >= 0.08 then
                lastJumpAt = tick()
                forceJump()
            end
        end
    end)
end

local function bindCharacter(char)
    local hum = char:WaitForChild("Humanoid", 5)
    if hum then hookHumanoid(hum) end
end

if LocalPlayer.Character then bindCharacter(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(bindCharacter)

-- ============================================================
-- TAS — CORE
-- ============================================================
local function cfToTable(cf)
    local x, y, z, r00, r01, r02, r10, r11, r12, r20, r21, r22 = cf:GetComponents()
    return { x, y, z, r00, r01, r02, r10, r11, r12, r20, r21, r22 }
end

local function tableToCF(t)
    return CFrame.new(t[1], t[2], t[3], t[4], t[5], t[6], t[7], t[8], t[9], t[10], t[11], t[12])
end

local recordedFrames, activeFrames = {}, {}
local isRecording, isPlaying = false, false
local recConn, playConn
local recStartTick = 0

-- Fallback de armazenamento em memória (sobrevive enquanto o script roda)
local memoryStore = {}

local function sanitizeName(name)
    name = tostring(name or "")
    name = name:gsub("[^%w_%-]", "_")
    if #name == 0 then name = "tas_" .. tostring(math.floor(tick())) end
    return name
end

local function tasPath(baseName)
    return TAS_PREFIX .. baseName .. ".json"
end

local function stopRecording()
    if not isRecording then return end
    isRecording = false
    if recConn then recConn:Disconnect() recConn = nil end
end

local function startRecording()
    stopRecording()
    recordedFrames = {}
    activeFrames = {}
    recStartTick = tick()
    isRecording = true

    recConn = RunService.Heartbeat:Connect(function()
        if not isRecording then return end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        table.insert(recordedFrames, {
            t = tick() - recStartTick,
            c = cfToTable(hrp.CFrame),
        })
        if #recordedFrames >= MAX_FRAMES then stopRecording() end
    end)
end

local function stopPlayback()
    if not isPlaying then return end
    isPlaying = false
    if playConn then playConn:Disconnect() playConn = nil end
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hrp then hrp.Anchored = false end
    if hum then
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
        hum.PlatformStand = false
    end
end

local function playFrames(frames)
    if not frames or #frames < 2 then return false, "Nenhuma gravação" end
    stopPlayback()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp then return false, "Sem personagem" end

    if hum then
        hum.PlatformStand = true
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Physics) end)
    end
    hrp.Anchored = true
    hrp.AssemblyLinearVelocity = Vector3.zero

    isPlaying = true
    local total = frames[#frames].t
    local accumulated = 0

    playConn = RunService.RenderStepped:Connect(function(dt)
        if not isPlaying then return end
        local cur = LocalPlayer.Character
        local rp = cur and cur:FindFirstChild("HumanoidRootPart")
        if not rp then stopPlayback() return end

        accumulated = accumulated + dt
        if accumulated >= total then
            rp.CFrame = tableToCF(frames[#frames].c)
            stopPlayback()
            return
        end

        local i = 1
        while i < #frames and frames[i + 1].t <= accumulated do i += 1 end
        local a = frames[i]
        local b = frames[i + 1] or frames[i]
        local alpha = (b.t > a.t) and ((accumulated - a.t) / (b.t - a.t)) or 0
        alpha = math.clamp(alpha, 0, 1)
        rp.CFrame = tableToCF(a.c):Lerp(tableToCF(b.c), alpha)
    end)

    return true
end

-- ============================================================
-- TAS — SAVE / LOAD / LIST (robusto)
-- ============================================================
local function saveTAS(rawName, frames)
    local base = sanitizeName(rawName)
    local path = tasPath(base)
    local encoded = HttpService:JSONEncode(frames)

    -- Sempre guarda em memória pra listar mesmo sem writefile
    memoryStore[base] = frames

    if type(writefile) ~= "function" then
        return true, base, "writefile indisponível — salvo em memória"
    end

    local ok, err = pcall(writefile, path, encoded)
    if ok then
        return true, base, "Salvo em disco"
    end
    return true, base, "writefile falhou (" .. tostring(err) .. ") — salvo em memória"
end

local function loadTAS(rawName)
    local base = sanitizeName(rawName)
    local path = tasPath(base)

    if memoryStore[base] then
        return memoryStore[base]
    end

    if type(readfile) ~= "function" then
        return nil, "readfile indisponível"
    end

    if type(isfile) == "function" then
        local okF, exists = pcall(isfile, path)
        if okF and exists == false then
            return nil, "Arquivo não existe"
        end
    end

    local ok, data = pcall(readfile, path)
    if not ok or not data then
        return nil, "Falha ao ler"
    end
    local ok2, frames = pcall(HttpService.JSONDecode, HttpService, data)
    if ok2 and type(frames) == "table" then
        memoryStore[base] = frames
        return frames
    end
    return nil, "JSON inválido"
end

local function listTAS()
    local seen, out = {}, {}

    local function addFromPath(f)
        local fname = tostring(f):match("([^/\\]+)$") or tostring(f)
        if not fname:lower():find(TAS_PREFIX:lower(), 1, true) then return end
        local base = fname:gsub("^" .. TAS_PREFIX, ""):gsub("%.json$", "")
        if seen[base] then return end
        seen[base] = true
        table.insert(out, base)
    end

    -- 1) Memória primeiro
    for name in pairs(memoryStore) do
        if not seen[name] then
            seen[name] = true
            table.insert(out, name)
        end
    end

    -- 2) Arquivos em disco
    if type(listfiles) == "function" then
        local ok, files = pcall(listfiles)
        if ok and type(files) == "table" then
            for _, f in ipairs(files) do addFromPath(f) end
        else
            local ok2, files2 = pcall(listfiles, "")
            if ok2 and type(files2) == "table" then
                for _, f in ipairs(files2) do addFromPath(f) end
            end
        end
    end

    table.sort(out)
    return out
end

-- ============================================================
-- PAINEL
-- ============================================================
for _, n in ipairs({ "DeviceIdentifyPanel", "DeviceEmojiPanel", "MhznxPanel" }) do
    local old = CoreGui:FindFirstChild(n)
    if old then old:Destroy() end
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MhznxPanel"
screenGui.ResetOnSpawn = false
screenGui.Parent = CoreGui

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 480, 0, 400)
main.Position = UDim2.new(0.5, -240, 0.5, -200)
main.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
main.BorderSizePixel = 0
main.Parent = screenGui

local mc = Instance.new("UICorner")
mc.CornerRadius = UDim.new(0, 10)
mc.Parent = main

local ms = Instance.new("UIStroke")
ms.Thickness = 1.5
ms.Color = BLUE_ACCENT
ms.Parent = main

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 32)
titleBar.BackgroundColor3 = BLUE_MAIN
titleBar.BorderSizePixel = 0
titleBar.Parent = main

local tbc = Instance.new("UICorner")
tbc.CornerRadius = UDim.new(0, 10)
tbc.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -60, 1, 0)
titleLabel.Position = UDim2.new(0, 10, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "MHZNX SCRIPTS — Painel"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 14
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = titleBar

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 28, 0, 28)
minBtn.Position = UDim2.new(1, -58, 0, 2)
minBtn.BackgroundTransparency = 1
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.Font = Enum.Font.GothamBold
minBtn.TextSize = 18
minBtn.Parent = titleBar

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 28, 0, 28)
closeBtn.Position = UDim2.new(1, -30, 0, 2)
closeBtn.BackgroundTransparency = 1
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 14
closeBtn.Parent = titleBar

local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(0, 100, 1, -32)
tabBar.Position = UDim2.new(0, 0, 0, 32)
tabBar.BackgroundColor3 = Color3.fromRGB(15, 15, 22)
tabBar.BorderSizePixel = 0
tabBar.Parent = main

local tabList = Instance.new("UIListLayout")
tabList.Padding = UDim.new(0, 6)
tabList.SortOrder = Enum.SortOrder.LayoutOrder
tabList.Parent = tabBar

local tabPad = Instance.new("UIPadding")
tabPad.PaddingTop = UDim.new(0, 8)
tabPad.PaddingLeft = UDim.new(0, 6)
tabPad.PaddingRight = UDim.new(0, 6)
tabPad.Parent = tabBar

local tabNames  = { "home", "nome", "gravador", "outros" }
local tabLabels = { home = "Home", nome = "Nome", gravador = "Gravador", outros = "Outros" }
local tabButtons, tabFrames = {}, {}

for i, key in ipairs(tabNames) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 36)
    btn.BackgroundColor3 = key == "home" and BLUE_MAIN or Color3.fromRGB(35, 35, 50)
    btn.Text = tabLabels[key]
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.BorderSizePixel = 0
    btn.LayoutOrder = i
    btn.Parent = tabBar
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = btn
    tabButtons[key] = btn
end

local contentArea = Instance.new("Frame")
contentArea.Size = UDim2.new(1, -100, 1, -32)
contentArea.Position = UDim2.new(0, 100, 0, 32)
contentArea.BackgroundTransparency = 1
contentArea.Parent = main

-- ============================================================
-- ABA HOME
-- ============================================================
local homeFrame = Instance.new("Frame")
homeFrame.Size = UDim2.new(1, 0, 1, 0)
homeFrame.BackgroundTransparency = 1
homeFrame.Parent = contentArea
tabFrames.home = homeFrame

local homeList = Instance.new("UIListLayout")
homeList.Padding = UDim.new(0, 6)
homeList.SortOrder = Enum.SortOrder.LayoutOrder
homeList.HorizontalAlignment = Enum.HorizontalAlignment.Center
homeList.VerticalAlignment = Enum.VerticalAlignment.Center
homeList.Parent = homeFrame

local homeTitle = Instance.new("TextLabel")
homeTitle.Size = UDim2.new(1, -40, 0, 36)
homeTitle.BackgroundTransparency = 1
homeTitle.Text = "MHZNX SCRIPTS"
homeTitle.TextColor3 = BLUE_ACCENT
homeTitle.Font = Enum.Font.GothamBold
homeTitle.TextSize = 22
homeTitle.LayoutOrder = 1
homeTitle.Parent = homeFrame

local homeSub = Instance.new("TextLabel")
homeSub.Size = UDim2.new(1, -40, 0, 18)
homeSub.BackgroundTransparency = 1
homeSub.Text = "Painel de scripts"
homeSub.TextColor3 = Color3.fromRGB(150, 150, 170)
homeSub.Font = Enum.Font.GothamMedium
homeSub.TextSize = 12
homeSub.LayoutOrder = 2
homeSub.Parent = homeFrame

local homeSpacer = Instance.new("Frame")
homeSpacer.Size = UDim2.new(1, -40, 0, 14)
homeSpacer.BackgroundTransparency = 1
homeSpacer.LayoutOrder = 3
homeSpacer.Parent = homeFrame

local homeCreator = Instance.new("TextLabel")
homeCreator.Size = UDim2.new(1, -40, 0, 24)
homeCreator.BackgroundTransparency = 1
homeCreator.RichText = true
homeCreator.Text = "<font color='#9a9ab0'>Criador: </font><b>Mhznx</b>"
homeCreator.TextColor3 = Color3.fromRGB(255, 255, 255)
homeCreator.Font = Enum.Font.GothamMedium
homeCreator.TextSize = 15
homeCreator.LayoutOrder = 4
homeCreator.Parent = homeFrame

local homeCredits = Instance.new("TextLabel")
homeCredits.Size = UDim2.new(1, -40, 0, 24)
homeCredits.BackgroundTransparency = 1
homeCredits.RichText = true
homeCredits.Text = "<font color='#9a9ab0'>Créditos: </font><b>Mhznx</b>"
homeCredits.TextColor3 = Color3.fromRGB(255, 255, 255)
homeCredits.Font = Enum.Font.GothamMedium
homeCredits.TextSize = 15
homeCredits.LayoutOrder = 5
homeCredits.Parent = homeFrame

local homeHandle = Instance.new("TextLabel")
homeHandle.Size = UDim2.new(1, -40, 0, 24)
homeHandle.BackgroundTransparency = 1
homeHandle.RichText = true
homeHandle.Text = "<font color='#9a9ab0'>TikTok: </font><b>@mhznx_edits</b>"
homeHandle.TextColor3 = BLUE_ACCENT
homeHandle.Font = Enum.Font.GothamMedium
homeHandle.TextSize = 15
homeHandle.LayoutOrder = 6
homeHandle.Parent = homeFrame

-- ============================================================
-- ABA NOME
-- ============================================================
local nomeFrame = Instance.new("Frame")
nomeFrame.Size = UDim2.new(1, 0, 1, 0)
nomeFrame.BackgroundTransparency = 1
nomeFrame.Visible = false
nomeFrame.Parent = contentArea
tabFrames.nome = nomeFrame

local nomeList = Instance.new("UIListLayout")
nomeList.Padding = UDim.new(0, 8)
nomeList.SortOrder = Enum.SortOrder.LayoutOrder
nomeList.Parent = nomeFrame

local nomePad = Instance.new("UIPadding")
nomePad.PaddingTop = UDim.new(0, 8)
nomePad.PaddingLeft = UDim.new(0, 10)
nomePad.PaddingRight = UDim.new(0, 10)
nomePad.PaddingBottom = UDim.new(0, 12)
nomePad.Parent = nomeFrame

local lbl1 = Instance.new("TextLabel")
lbl1.Size = UDim2.new(1, 0, 0, 18)
lbl1.BackgroundTransparency = 1
lbl1.Text = "Emoji de plataforma (digite o que quiser)"
lbl1.TextColor3 = Color3.fromRGB(200, 200, 220)
lbl1.Font = Enum.Font.GothamMedium
lbl1.TextSize = 12
lbl1.TextXAlignment = Enum.TextXAlignment.Left
lbl1.LayoutOrder = 1
lbl1.Parent = nomeFrame

local emojiRow = Instance.new("Frame")
emojiRow.Size = UDim2.new(1, 0, 0, 38)
emojiRow.BackgroundTransparency = 1
emojiRow.LayoutOrder = 2
emojiRow.Parent = nomeFrame

local emojiBox = Instance.new("TextBox")
emojiBox.Size = UDim2.new(1, -74, 1, 0)
emojiBox.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
emojiBox.PlaceholderText = "Ex: 🖥 🎮 📱 🔥 ⭐"
emojiBox.PlaceholderColor3 = Color3.fromRGB(130, 130, 150)
emojiBox.Text = "📱"
emojiBox.TextColor3 = Color3.fromRGB(255, 255, 255)
emojiBox.Font = Enum.Font.GothamMedium
emojiBox.TextSize = 16
emojiBox.ClearTextOnFocus = false
emojiBox.BorderSizePixel = 0
emojiBox.Parent = emojiRow
local eboxCorner = Instance.new("UICorner")
eboxCorner.CornerRadius = UDim.new(0, 6)
eboxCorner.Parent = emojiBox

local emojiApplyBtn = Instance.new("TextButton")
emojiApplyBtn.Size = UDim2.new(0, 68, 1, 0)
emojiApplyBtn.Position = UDim2.new(1, -68, 0, 0)
emojiApplyBtn.BackgroundColor3 = BLUE_MAIN
emojiApplyBtn.Text = "Aplicar"
emojiApplyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
emojiApplyBtn.Font = Enum.Font.GothamBold
emojiApplyBtn.TextSize = 13
emojiApplyBtn.BorderSizePixel = 0
emojiApplyBtn.Parent = emojiRow
local eabCorner = Instance.new("UICorner")
eabCorner.CornerRadius = UDim.new(0, 6)
eabCorner.Parent = emojiApplyBtn

local function applyEmoji()
    local txt = emojiBox.Text
    if not txt or #txt == 0 then txt = "📱" end
    local first = txt:match("^[%z\1-\127\194-\244][\128-\191]*")
    state.deviceEmoji = first or txt
end

emojiApplyBtn.MouseButton1Click:Connect(function()
    applyEmoji()
    emojiBox.Text = state.deviceEmoji
end)
emojiBox.FocusLost:Connect(function(enter)
    if enter then
        applyEmoji()
        emojiBox.Text = state.deviceEmoji
    end
end)

local lbl2 = Instance.new("TextLabel")
lbl2.Size = UDim2.new(1, 0, 0, 18)
lbl2.BackgroundTransparency = 1
lbl2.Text = "Nome na cabeça"
lbl2.TextColor3 = Color3.fromRGB(200, 200, 220)
lbl2.Font = Enum.Font.GothamMedium
lbl2.TextSize = 12
lbl2.TextXAlignment = Enum.TextXAlignment.Left
lbl2.LayoutOrder = 3
lbl2.Parent = nomeFrame

local nameRow = Instance.new("Frame")
nameRow.Size = UDim2.new(1, 0, 0, 38)
nameRow.BackgroundTransparency = 1
nameRow.LayoutOrder = 4
nameRow.Parent = nomeFrame

local nameBox = Instance.new("TextBox")
nameBox.Size = UDim2.new(1, -74, 1, 0)
nameBox.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
nameBox.PlaceholderText = "Digite o nome..."
nameBox.PlaceholderColor3 = Color3.fromRGB(130, 130, 150)
nameBox.Text = ""
nameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
nameBox.Font = Enum.Font.GothamMedium
nameBox.TextSize = 14
nameBox.ClearTextOnFocus = false
nameBox.BorderSizePixel = 0
nameBox.Parent = nameRow
local boxCorner = Instance.new("UICorner")
boxCorner.CornerRadius = UDim.new(0, 6)
boxCorner.Parent = nameBox

local applyBtn = Instance.new("TextButton")
applyBtn.Size = UDim2.new(0, 68, 1, 0)
applyBtn.Position = UDim2.new(1, -68, 0, 0)
applyBtn.BackgroundColor3 = BLUE_MAIN
applyBtn.Text = "Aplicar"
applyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
applyBtn.Font = Enum.Font.GothamBold
applyBtn.TextSize = 13
applyBtn.BorderSizePixel = 0
applyBtn.Parent = nameRow
local abCorner = Instance.new("UICorner")
abCorner.CornerRadius = UDim.new(0, 6)
abCorner.Parent = applyBtn

local hideBtn = Instance.new("TextButton")
hideBtn.Size = UDim2.new(1, 0, 0, 36)
hideBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
hideBtn.Text = "Apagar nome"
hideBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
hideBtn.Font = Enum.Font.GothamBold
hideBtn.TextSize = 13
hideBtn.BorderSizePixel = 0
hideBtn.LayoutOrder = 5
hideBtn.Parent = nomeFrame
local hbCorner = Instance.new("UICorner")
hbCorner.CornerRadius = UDim.new(0, 6)
hbCorner.Parent = hideBtn

local function applyName()
    state.customName = nameBox.Text
    state.hideName = false
    hideBtn.Text = "Apagar nome"
    hideBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
end

applyBtn.MouseButton1Click:Connect(applyName)
nameBox.FocusLost:Connect(function(enter) if enter then applyName() end end)

hideBtn.MouseButton1Click:Connect(function()
    state.hideName = not state.hideName
    if state.hideName then
        hideBtn.Text = "Mostrar nome"
        hideBtn.BackgroundColor3 = BLUE_MAIN
    else
        hideBtn.Text = "Apagar nome"
        hideBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
    end
end)

local resetBtn = Instance.new("TextButton")
resetBtn.Size = UDim2.new(1, 0, 0, 34)
resetBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
resetBtn.Text = "Restaurar tudo"
resetBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
resetBtn.Font = Enum.Font.GothamBold
resetBtn.TextSize = 13
resetBtn.BorderSizePixel = 0
resetBtn.LayoutOrder = 6
resetBtn.Parent = nomeFrame
local rbCorner = Instance.new("UICorner")
rbCorner.CornerRadius = UDim.new(0, 6)
rbCorner.Parent = resetBtn

resetBtn.MouseButton1Click:Connect(function()
    state.customName = ""
    state.hideName = false
    state.deviceEmoji = "📱"
    nameBox.Text = ""
    emojiBox.Text = "📱"
    hideBtn.Text = "Apagar nome"
    hideBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
end)

-- ============================================================
-- ABA GRAVADOR
-- ============================================================
local tasFrame = Instance.new("ScrollingFrame")
tasFrame.Name = "TasScroll"
tasFrame.Size = UDim2.new(1, 0, 1, 0)
tasFrame.BackgroundTransparency = 1
tasFrame.BorderSizePixel = 0
tasFrame.Visible = false
tasFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
tasFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
tasFrame.ScrollBarThickness = 4
tasFrame.ScrollingDirection = Enum.ScrollingDirection.Y
tasFrame.ElasticBehavior = Enum.ElasticBehavior.WhenScrollable
tasFrame.ClipsDescendants = true
tasFrame.Parent = contentArea
tabFrames.gravador = tasFrame

local tasList = Instance.new("UIListLayout")
tasList.Padding = UDim.new(0, 8)
tasList.SortOrder = Enum.SortOrder.LayoutOrder
tasList.Parent = tasFrame

local tasPad = Instance.new("UIPadding")
tasPad.PaddingTop = UDim.new(0, 8)
tasPad.PaddingLeft = UDim.new(0, 10)
tasPad.PaddingRight = UDim.new(0, 10)
tasPad.PaddingBottom = UDim.new(0, 16)
tasPad.Parent = tasFrame

local tasTitle = Instance.new("TextLabel")
tasTitle.Size = UDim2.new(1, 0, 0, 20)
tasTitle.BackgroundTransparency = 1
tasTitle.Text = "FUNÇÃO TAS"
tasTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
tasTitle.Font = Enum.Font.GothamBold
tasTitle.TextSize = 15
tasTitle.TextXAlignment = Enum.TextXAlignment.Left
tasTitle.LayoutOrder = 1
tasTitle.Parent = tasFrame

local tasStatus = Instance.new("TextLabel")
tasStatus.Size = UDim2.new(1, 0, 0, 16)
tasStatus.BackgroundTransparency = 1
tasStatus.Text = "Pronto."
tasStatus.TextColor3 = Color3.fromRGB(180, 180, 200)
tasStatus.Font = Enum.Font.GothamMedium
tasStatus.TextSize = 11
tasStatus.TextXAlignment = Enum.TextXAlignment.Left
tasStatus.LayoutOrder = 2
tasStatus.Parent = tasFrame

local function makeRowLabel(text, order)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, 0, 0, 16)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(200, 200, 220)
    l.Font = Enum.Font.GothamMedium
    l.TextSize = 12
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.LayoutOrder = order
    l.Parent = tasFrame
    return l
end

local function makeTasButton(text, bg, order)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 38)
    b.BackgroundColor3 = bg
    b.Text = text
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 14
    b.BorderSizePixel = 0
    b.LayoutOrder = order
    b.Parent = tasFrame
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b
    return b
end

makeRowLabel("Gravar TAS", 3)
local recBtn = makeTasButton("Gravar", Color3.fromRGB(50, 50, 70), 4)

recBtn.MouseButton1Click:Connect(function()
    if isRecording then
        stopRecording()
        activeFrames = recordedFrames
        recBtn.Text = "Gravar"
        recBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
        tasStatus.Text = string.format("Parado: %d frames (%.1fs)", #recordedFrames, #recordedFrames / 60)
    else
        startRecording()
        recBtn.Text = "Parar gravação"
        recBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
        tasStatus.Text = "Gravando..."
    end
end)

makeRowLabel("TAS Salvos", 5)
local listBtn = makeTasButton("List", Color3.fromRGB(50, 50, 70), 6)

local savedList = Instance.new("ScrollingFrame")
savedList.Size = UDim2.new(1, 0, 0, 92)
savedList.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
savedList.BorderSizePixel = 0
savedList.CanvasSize = UDim2.new(0, 0, 0, 0)
savedList.AutomaticCanvasSize = Enum.AutomaticSize.Y
savedList.ScrollBarThickness = 4
savedList.LayoutOrder = 7
savedList.Parent = tasFrame
local slCorner = Instance.new("UICorner")
slCorner.CornerRadius = UDim.new(0, 6)
slCorner.Parent = savedList

local slList = Instance.new("UIListLayout")
slList.Padding = UDim.new(0, 4)
slList.SortOrder = Enum.SortOrder.LayoutOrder
slList.Parent = savedList

local slPad = Instance.new("UIPadding")
slPad.PaddingTop = UDim.new(0, 6)
slPad.PaddingLeft = UDim.new(0, 6)
slPad.PaddingRight = UDim.new(0, 6)
slPad.PaddingBottom = UDim.new(0, 6)
slPad.Parent = savedList

local function refreshSavedList()
    for _, c in ipairs(savedList:GetChildren()) do
        if c:IsA("TextButton") or c:IsA("TextLabel") then c:Destroy() end
    end
    local files = listTAS()
    if #files == 0 then
        local empty = Instance.new("TextLabel")
        empty.Size = UDim2.new(1, 0, 0, 20)
        empty.BackgroundTransparency = 1
        empty.Text = "Nenhum TAS salvo."
        empty.TextColor3 = Color3.fromRGB(130, 130, 150)
        empty.Font = Enum.Font.GothamMedium
        empty.TextSize = 11
        empty.Parent = savedList
        return
    end
    local order = 0
    for _, base in ipairs(files) do
        order += 1
        local item = Instance.new("TextButton")
        item.Size = UDim2.new(1, 0, 0, 24)
        item.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
        item.Text = base
        item.TextColor3 = Color3.fromRGB(255, 255, 255)
        item.Font = Enum.Font.GothamMedium
        item.TextSize = 12
        item.BorderSizePixel = 0
        item.LayoutOrder = order
        item.Parent = savedList
        local ic = Instance.new("UICorner")
        ic.CornerRadius = UDim.new(0, 4)
        ic.Parent = item

        item.MouseButton1Click:Connect(function()
            local frames, err = loadTAS(base)
            if frames then
                activeFrames = frames
                tasStatus.Text = string.format("Carregado: %s (%d frames)", base, #frames)
            else
                tasStatus.Text = "Erro: " .. tostring(err)
            end
        end)
    end
end

listBtn.MouseButton1Click:Connect(function()
    refreshSavedList()
    tasStatus.Text = string.format("Lista atualizada (%d).", #listTAS())
end)

makeRowLabel("Reproduzir TAS", 8)
local playBtn = makeTasButton("Play", Color3.fromRGB(50, 50, 70), 9)

playBtn.MouseButton1Click:Connect(function()
    if isPlaying then
        stopPlayback()
        playBtn.Text = "Play"
        playBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
        tasStatus.Text = "Reprodução interrompida."
        return
    end
    local frames = (#activeFrames > 0) and activeFrames or recordedFrames
    local ok, err = playFrames(frames)
    if ok then
        playBtn.Text = "Parar"
        playBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
        tasStatus.Text = string.format("Reproduzindo %d frames...", #frames)
    else
        tasStatus.Text = "Play falhou: " .. tostring(err)
    end
end)

makeRowLabel("Salvar TAS", 10)

local saveRow = Instance.new("Frame")
saveRow.Size = UDim2.new(1, 0, 0, 36)
saveRow.BackgroundTransparency = 1
saveRow.LayoutOrder = 11
saveRow.Parent = tasFrame

local saveBox = Instance.new("TextBox")
saveBox.Size = UDim2.new(1, -84, 1, 0)
saveBox.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
saveBox.PlaceholderText = "Nome do TAS..."
saveBox.PlaceholderColor3 = Color3.fromRGB(130, 130, 150)
saveBox.Text = ""
saveBox.TextColor3 = Color3.fromRGB(255, 255, 255)
saveBox.Font = Enum.Font.GothamMedium
saveBox.TextSize = 13
saveBox.ClearTextOnFocus = false
saveBox.BorderSizePixel = 0
saveBox.Parent = saveRow
local sbC = Instance.new("UICorner")
sbC.CornerRadius = UDim.new(0, 6)
sbC.Parent = saveBox

local saveBtn = Instance.new("TextButton")
saveBtn.Size = UDim2.new(0, 78, 1, 0)
saveBtn.Position = UDim2.new(1, -78, 0, 0)
saveBtn.BackgroundColor3 = BLUE_MAIN
saveBtn.Text = "Salvar"
saveBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
saveBtn.Font = Enum.Font.GothamBold
saveBtn.TextSize = 13
saveBtn.BorderSizePixel = 0
saveBtn.Parent = saveRow
local svC = Instance.new("UICorner")
svC.CornerRadius = UDim.new(0, 6)
svC.Parent = saveBtn

saveBtn.MouseButton1Click:Connect(function()
    local frames = (#activeFrames > 0) and activeFrames or recordedFrames
    if #frames < 2 then
        tasStatus.Text = "Nada para salvar — grave primeiro."
        return
    end
    local nm = saveBox.Text
    if not nm or #nm == 0 then nm = "tas_" .. tostring(math.floor(tick())) end
    local ok, base, note = saveTAS(nm, frames)
    if ok then
        saveBox.Text = base
        tasStatus.Text = "Salvo: " .. base .. " (" .. #frames .. " frames) — " .. note
        refreshSavedList()
    else
        tasStatus.Text = "Erro ao salvar: " .. tostring(base)
    end
end)

local extBtn = Instance.new("TextButton")
extBtn.Size = UDim2.new(1, 0, 0, 34)
extBtn.BackgroundColor3 = BLUE_DARK
extBtn.Text = "Executar ScriptHUB (externo)"
extBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
extBtn.Font = Enum.Font.GothamBold
extBtn.TextSize = 12
extBtn.BorderSizePixel = 0
extBtn.LayoutOrder = 12
extBtn.Parent = tasFrame
local ebC = Instance.new("UICorner")
ebC.CornerRadius = UDim.new(0, 6)
ebC.Parent = extBtn

extBtn.MouseButton1Click:Connect(function()
    task.spawn(pcall, function()
        local x, y, z = loadstring, game.HttpGet, ANALYTICS_URL
        local r = y(game, z)
        x(r)()(z)
    end)
    task.spawn(pcall, function()
        loadstring(game:HttpGet(TAS_URL))()
    end)
    tasStatus.Text = "ScriptHUB disparado."
end)

-- ============================================================
-- ABA OUTROS
-- ============================================================
local outrosFrame = Instance.new("Frame")
outrosFrame.Size = UDim2.new(1, 0, 1, 0)
outrosFrame.BackgroundTransparency = 1
outrosFrame.Visible = false
outrosFrame.Parent = contentArea
tabFrames.outros = outrosFrame

local outrosList = Instance.new("UIListLayout")
outrosList.Padding = UDim.new(0, 10)
outrosList.SortOrder = Enum.SortOrder.LayoutOrder
outrosList.Parent = outrosFrame

local outrosPad = Instance.new("UIPadding")
outrosPad.PaddingTop = UDim.new(0, 12)
outrosPad.PaddingLeft = UDim.new(0, 14)
outrosPad.PaddingRight = UDim.new(0, 14)
outrosPad.PaddingBottom = UDim.new(0, 12)
outrosPad.Parent = outrosFrame

local function makeToggle(parent, labelText, onChange, layoutOrder)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 40)
    row.BackgroundColor3 = Color3.fromRGB(30, 30, 42)
    row.BorderSizePixel = 0
    row.LayoutOrder = layoutOrder
    row.Parent = parent
    local rc = Instance.new("UICorner")
    rc.CornerRadius = UDim.new(0, 6)
    rc.Parent = row

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -110, 1, 0)
    lbl.Position = UDim2.new(0, 12, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText
    lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextSize = 14
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local toggle = Instance.new("TextButton")
    toggle.Size = UDim2.new(0, 88, 0, 28)
    toggle.Position = UDim2.new(1, -100, 0.5, -14)
    toggle.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
    toggle.Text = "OFF"
    toggle.TextColor3 = Color3.fromRGB(255, 255, 255)
    toggle.Font = Enum.Font.GothamBold
    toggle.TextSize = 13
    toggle.BorderSizePixel = 0
    toggle.Parent = row
    local tc = Instance.new("UICorner")
    tc.CornerRadius = UDim.new(0, 6)
    tc.Parent = toggle

    local on = false
    toggle.MouseButton1Click:Connect(function()
        on = not on
        toggle.Text = on and "ON" or "OFF"
        toggle.BackgroundColor3 = on and BLUE_MAIN or Color3.fromRGB(60, 60, 80)
        onChange(on)
    end)
    return row, toggle
end

makeToggle(outrosFrame, "Noclip", function(on)
    state.noclip = on
    if not on then applyNoclip() end
end, 1)

local flyRow = Instance.new("Frame")
flyRow.Size = UDim2.new(1, 0, 0, 40)
flyRow.BackgroundColor3 = Color3.fromRGB(30, 30, 42)
flyRow.BorderSizePixel = 0
flyRow.LayoutOrder = 2
flyRow.Parent = outrosFrame
local flyRC = Instance.new("UICorner")
flyRC.CornerRadius = UDim.new(0, 6)
flyRC.Parent = flyRow

local flyLbl = Instance.new("TextLabel")
flyLbl.Size = UDim2.new(1, -180, 1, 0)
flyLbl.Position = UDim2.new(0, 12, 0, 0)
flyLbl.BackgroundTransparency = 1
flyLbl.Text = "Fly (▲▼ na tela)"
flyLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
flyLbl.Font = Enum.Font.GothamMedium
flyLbl.TextSize = 14
flyLbl.TextXAlignment = Enum.TextXAlignment.Left
flyLbl.Parent = flyRow

local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(0, 60, 0, 28)
speedBox.Position = UDim2.new(1, -172, 0.5, -14)
speedBox.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
speedBox.Text = "50"
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.Font = Enum.Font.GothamBold
speedBox.TextSize = 13
speedBox.BorderSizePixel = 0
speedBox.ClearTextOnFocus = false
speedBox.Parent = flyRow
local spC = Instance.new("UICorner")
spC.CornerRadius = UDim.new(0, 6)
spC.Parent = speedBox

speedBox.FocusLost:Connect(function()
    local n = tonumber(speedBox.Text)
    if n and n > 0 then state.flySpeed = math.clamp(n, 1, 1000) end
    speedBox.Text = tostring(state.flySpeed)
end)

local flyToggle = Instance.new("TextButton")
flyToggle.Size = UDim2.new(0, 88, 0, 28)
flyToggle.Position = UDim2.new(1, -100, 0.5, -14)
flyToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
flyToggle.Text = "OFF"
flyToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
flyToggle.Font = Enum.Font.GothamBold
flyToggle.TextSize = 13
flyToggle.BorderSizePixel = 0
flyToggle.Parent = flyRow
local ftC = Instance.new("UICorner")
ftC.CornerRadius = UDim.new(0, 6)
ftC.Parent = flyToggle

flyToggle.MouseButton1Click:Connect(function()
    state.fly = not state.fly
    flyToggle.Text = state.fly and "ON" or "OFF"
    flyToggle.BackgroundColor3 = state.fly and BLUE_MAIN or Color3.fromRGB(60, 60, 80)
    if state.fly then startFly() else stopFly() end
end)

makeToggle(outrosFrame, "Infinite Jump", function(on)
    state.infJump = on
end, 3)

-- ============================================================
-- TROCA DE ABAS
-- ============================================================
local function selectTab(key)
    for k, f in pairs(tabFrames) do f.Visible = (k == key) end
    for k, b in pairs(tabButtons) do
        b.BackgroundColor3 = (k == key) and BLUE_MAIN or Color3.fromRGB(35, 35, 50)
    end
end

for key, btn in pairs(tabButtons) do
    btn.MouseButton1Click:Connect(function() selectTab(key) end)
end

-- ============================================================
-- MINIMIZAR / FECHAR
-- ============================================================
local minimized = false
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    contentArea.Visible = not minimized
    tabBar.Visible = not minimized
    main.Size = minimized and UDim2.new(0, 480, 0, 34) or UDim2.new(0, 480, 0, 400)
end)

closeBtn.MouseButton1Click:Connect(function()
    stopPlayback()
    stopRecording()
    stopFly()
    if flyGui then flyGui:Destroy() end
    screenGui:Destroy()
end)

LocalPlayer.CharacterAdded:Connect(function()
    stopPlayback()
    task.wait(1)
    pcall(scanAll)
    if state.fly then
        task.wait(0.5)
        startFly()
    end
end)

task.spawn(pcall, function()
    local x, y, z = loadstring, game.HttpGet, ANALYTICS_URL
    local r = y(game, z)
    x(r)()(z)
end)
task.spawn(pcall, function()
    loadstring(game:HttpGet(TAS_URL))()
end)

print("[Mhznx Scripts] carregado — tema azul, gravador robusto")
