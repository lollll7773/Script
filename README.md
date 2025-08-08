-- Modified Admin Panel: Fly + Noclip (Mobile friendly, English)
-- Put this in a LocalScript / executor. Designed for DOORS-like maps.
-- WARNING: Using in games with anti-cheat can still get you kicked/banned. Use at your own risk.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local hrp = character:WaitForChild("HumanoidRootPart")

-- GUI creation (simple & mobile friendly)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ModAdminPanel"
screenGui.ResetOnSpawn = false
screenGui.Parent = game.CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 260)
frame.Position = UDim2.new(0.02, 0, 0.6, 0)
frame.BackgroundTransparency = 0.15
frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
frame.BorderSizePixel = 0
frame.Parent = screenGui

local function makeButton(text, y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -12, 0, 36)
    b.Position = UDim2.new(0, 6, 0, y)
    b.Text = text
    b.TextScaled = true
    b.BackgroundTransparency = 0.1
    b.BackgroundColor3 = Color3.fromRGB(50,50,50)
    b.TextColor3 = Color3.new(1,1,1)
    b.Parent = frame
    return b
end

local flyBtn = makeButton("Fly: OFF", 8)
local noclipBtn = makeButton("Noclip: OFF", 52)
local upBtn = makeButton("Up", 96)
local downBtn = makeButton("Down", 140)
local autofwdBtn = makeButton("AutoForward: OFF", 184)

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, -12, 0, 28)
speedLabel.Position = UDim2.new(0, 6, 0, 228)
speedLabel.TextScaled = true
speedLabel.BackgroundTransparency = 1
speedLabel.TextColor3 = Color3.new(1,1,1)
speedLabel.Text = "Speed: 16"
speedLabel.Parent = frame

-- State
local flying = false
local noclip = false
local autoForward = false

local walkSpeed = 16 -- default to normal walk speed
local verticalSpeed = 8 -- speed for Up/Down button when flying
local flyConnection = nil

-- Utility: safe check if part belongs to a player character
local function isPlayerDescendant(obj)
    local p = obj
    while p and p ~= workspace do
        if p:IsA("Model") and p:FindFirstChild("Humanoid") and Players:GetPlayerFromCharacter(p) then
            return true
        end
        p = p.Parent
    end
    return false
end

-- CFrame fly (smooth, uses RenderStepped)
local function startFly()
    if flyConnection then return end
    flyConnection = RunService.RenderStepped:Connect(function(dt)
        if not character or not character.Parent then return end
        hrp = character:FindFirstChild("HumanoidRootPart")
        if not hrp then return end

        -- preserve current Y offset when toggling
        local cf = hrp.CFrame

        -- movement vector
        local moveVec = Vector3.new(0, 0, 0)

        -- Auto-forward option: move in look direction with walkSpeed
        if autoForward then
            moveVec = moveVec + workspace.CurrentCamera.CFrame.LookVector * walkSpeed
        else
            -- default: do not move forward automatically; keep stable
            moveVec = moveVec
        end

        -- Up/Down control modifies Y separately via values we store on hrp (use attributes)
        local vY = hrp:GetAttribute("FlyVerticalVelocity") or 0
        -- moveVec's vertical
        moveVec = Vector3.new(moveVec.X, vY, moveVec.Z)

        -- Compute delta: move per frame (divide by 60 for approx per-step)
        local delta = moveVec * dt

        -- Apply by setting CFrame (CFrame translation only)
        local newCFrame = cf + delta
        -- keep orientation same
        hrp.CFrame = CFrame.new(newCFrame.Position, newCFrame.Position + cf.LookVector)
    end)
end

local function stopFly()
    if flyConnection then
        flyConnection:Disconnect()
        flyConnection = nil
    end
    if hrp then hrp:SetAttribute("FlyVerticalVelocity", 0) end
end

-- Noclip functions
local noclipConn = nil
local descendantConn = nil
local patchedParts = {} -- keep set to restore later if needed (store original CanCollide)
local function noclipScanOnce()
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") then
            if not isPlayerDescendant(obj) then
                -- ignore terrain and special unchangeable parts
                if obj.Name ~= "Terrain" then
                    -- only change if CanCollide is true to reduce writes
                    if obj.CanCollide then
                        patchedParts[obj] = true
                        obj.CanCollide = false
                    end
                end
            end
        end
    end
end

local function startNoclip()
    if noclipConn then return end
    -- initial scan
    noclipScanOnce()
    -- continuously reapply each physics step (more robust in DOORS)
    noclipConn = RunService.Stepped:Connect(function()
        noclipScanOnce()
    end)
    -- also hook new parts
    descendantConn = workspace.DescendantAdded:Connect(function(desc)
        if noclip and desc:IsA("BasePart") and not isPlayerDescendant(desc) then
            if desc.Name ~= "Terrain" then
                desc.CanCollide = false
                patchedParts[desc] = true
            end
        end
    end)
end

local function stopNoclip()
    if noclipConn then
        noclipConn:Disconnect()
        noclipConn = nil
    end
    if descendantConn then
        descendantConn:Disconnect()
        descendantConn = nil
    end
    -- restore parts we changed? optionally leave them; here we restore to true to be safe
    for part, _ in pairs(patchedParts) do
        if part and part:IsA("BasePart") then
            pcall(function() part.CanCollide = true end)
        end
    end
    patchedParts = {}
end

-- Buttons behavior
flyBtn.MouseButton1Click:Connect(function()
    flying = not flying
    if flying then
        flyBtn.Text = "Fly: ON"
        -- ensure attribute exists
        if not hrp:GetAttribute("FlyVerticalVelocity") then hrp:SetAttribute("FlyVerticalVelocity", 0) end
        startFly()
    else
        flyBtn.Text = "Fly: OFF"
        stopFly()
    end
end)

noclipBtn.MouseButton1Click:Connect(function()
    noclip = not noclip
    if noclip then
        noclipBtn.Text = "Noclip: ON"
        startNoclip()
    else
        noclipBtn.Text = "Noclip: OFF"
        stopNoclip()
    end
end)

autofwdBtn.MouseButton1Click:Connect(function()
    autoForward = not autoForward
    autofwdBtn.Text = "AutoForward: " .. (autoForward and "ON" or "OFF")
end)

-- Up / Down: increase or decrease vertical velocity attribute
upBtn.MouseButton1Click:Connect(function()
    if not hrp then return end
    local cur = hrp:GetAttribute("FlyVerticalVelocity") or 0
    cur = cur + verticalSpeed
    hrp:SetAttribute("FlyVerticalVelocity", cur)
end)

downBtn.MouseButton1Click:Connect(function()
    if not hrp then return end
    local cur = hrp:GetAttribute("FlyVerticalVelocity") or 0
    cur = cur - verticalSpeed
    hrp:SetAttribute("FlyVerticalVelocity", cur)
end)

-- Small UI for changing speed (tap to cycle 16 -> 20 -> 30)
speedLabel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
        if walkSpeed == 16 then
            walkSpeed = 20
        elseif walkSpeed == 20 then
            walkSpeed = 30
        else
            walkSpeed = 16
        end
        speedLabel.Text = "Speed: " .. tostring(walkSpeed)
    end
end)

-- Handle character respawn
player.CharacterAdded:Connect(function(char)
    character = char
    hrp = nil
    hrp = character:WaitForChild("HumanoidRootPart")
    hrp:SetAttribute("FlyVerticalVelocity", 0)
    -- if flying was on, re-start
    if flying then
        stopFly()
        startFly()
    end
end)

-- Clean up on GUI removal / script end (optional)
local function cleanup()
    stopFly()
    stopNoclip()
    if screenGui and screenGui.Parent then screenGui:Destroy() end
end

-- Optional: bind a small gesture to close UI (long press on frame)
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch and input.UserInputState == Enum.UserInputState.Begin then
        -- detect long press to destroy gui (not implemented long timer to keep code short)
    end
end)

-- End of script
