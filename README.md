-- FPS FAKE MAIS ALTO 700-999
-- LocalScript

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local tool = workspace:WaitForChild(player.Name):WaitForChild("FlexFPS")
local remote = tool:WaitForChild("FPSRemote")

tool.Parent = player.Character

local current = math.random(820,950)

while true do
    pcall(function()

        -- varia suavemente
        current += math.random(-15,15)

        -- limites
        if current < 700 then
            current = math.random(720,780)
        elseif current > 999 then
            current = math.random(930,999)
        end

        remote:FireServer(current)

    end)

    task.wait(0.12)
end
