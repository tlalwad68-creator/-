# local plr = game.Players.LocalPlayer
local root = (plr.Character or plr.CharacterAdded:Wait()):WaitForChild("HumanoidRootPart")

-- إنشاء الزر (صغير ومختصر)
local gui = Instance.new("ScreenGui", plr.PlayerGui)
local btn = Instance.new("TextButton", gui)
btn.Size, btn.Position = UDim2.new(0, 120, 0, 40), UDim2.new(0.5, -60, 0.8, 0)
btn.BackgroundColor3, btn.TextColor3 = Color3.fromRGB(0, 80, 150), Color3.new(1, 1, 1)
btn.Text, btn.Draggable, btn.Active = "سحب dliver", true, true

local active, conn, part = false, nil, nil

btn.MouseButton1Click:Connect(function()
    active = not active
    -- البحث عن البارت بالمسار المباشر من صورتك
    part = workspace:FindFirstChild("TouchParts", true).Cargo.dliver
    
    if active and part then
        btn.Text, btn.BackgroundColor3 = "تثبيت", Color3.new(0, 0.6, 1)
        part.Anchored, part.CanCollide = false, false
        conn = game:GetService("RunService").Heartbeat:Connect(function()
            part.CFrame = root.CFrame * CFrame.new(0, 0, -3)
        end)
    elseif part then
        btn.Text, btn.BackgroundColor3 = "سحب dliver", Color3.fromRGB(0, 80, 150)
        if conn then conn:Disconnect() end
        part.Anchored = true
    end
end)-
تعهه
