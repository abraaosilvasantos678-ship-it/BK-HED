local button = script.Parent
local player = game.Players.LocalPlayer

local speedOn = false

button.MouseButton1Click:Connect(function()
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")

    if speedOn then
        humanoid.WalkSpeed = 16 -- normal
        button.Text = "Speed OFF"
    else
        humanoid.WalkSpeed = 32 -- rápido
        button.Text = "Speed ON"
    end

    speedOn = not speedOn
end)
