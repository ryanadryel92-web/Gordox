-- GORDOX Hub - Script Completo Básico para Blox Fruits (Uso pessoal e entretenimento)

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ChatService = game:GetService("Chat")

local GORDOX = {}
GORDOX.Enabled = {
    AutoFarm = false,
    AutoCollectFruit = false,
    AutoOpenBoxes = false,
}

-- Função para enviar mensagem no chat
function GORDOX.Notify(msg)
    ChatService:Chat(player.Character.Head, "[GORDOX Hub] "..msg, Enum.ChatColor.Blue)
end

-- Teleporte para coordenadas
function GORDOX.TeleportToPosition(x, y, z)
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        player.Character.HumanoidRootPart.CFrame = CFrame.new(x, y, z)
        GORDOX.Notify("Teleportado para: "..x..", "..y..", "..z)
    end
end

-- Teleporte para locais importantes (exemplo)
GORDOX.Locations = {
    StarterIsland = CFrame.new(0, 50, 0),
    SecondIsland = CFrame.new(500, 50, 500),
    ThirdIsland = CFrame.new(1000, 50, 1000),
}

function GORDOX.TeleportToLocation(name)
    local location = GORDOX.Locations[name]
    if location then
        GORDOX.TeleportToPosition(location.X, location.Y, location.Z)
    else
        GORDOX.Notify("Localização inválida: "..name)
    end
end

-- Auto Farm básico (atacar inimigos próximos)
function GORDOX.AutoFarm()
    spawn(function()
        while GORDOX.Enabled.AutoFarm do
            wait(1)
            local enemies = Workspace.Enemies:GetChildren()
            for _, enemy in pairs(enemies) do
                if enemy:FindFirstChild("Humanoid") and enemy.Humanoid.Health > 0 then
                    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                        player.Character.HumanoidRootPart.CFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0, 0, 3)
                        -- Ataque simulado (você pode adaptar para ataques reais)
                        enemy.Humanoid:TakeDamage(20)
                        GORDOX.Notify("Atacando: "..enemy.Name)
                        wait(0.5)
                    end
                end
            end
        end
    end)
end

-- Auto coletar frutas (exemplo simples)
function GORDOX.AutoCollectFruit()
    spawn(function()
        while GORDOX.Enabled.AutoCollectFruit do
            wait(2)
            for _, fruit in pairs(Workspace.Fruits:GetChildren()) do
                if fruit:IsA("Part") and (fruit.Position - player.Character.HumanoidRootPart.Position).magnitude < 50 then
                    player.Character.HumanoidRootPart.CFrame = fruit.CFrame
                    GORDOX.Notify("Coletando fruta: "..fruit.Name)
                    wait(1)
                end
            end
        end
    end)
end

-- Auto abrir caixas (exemplo simples)
function GORDOX.AutoOpenBoxes()
    spawn(function()
        while GORDOX.Enabled.AutoOpenBoxes do
            wait(5)
            -- Supondo que exista um evento para abrir caixas
            local openBoxEvent = ReplicatedStorage:FindFirstChild("OpenBoxEvent")
            if openBoxEvent then
                openBoxEvent:FireServer()
                GORDOX.Notify("Caixa aberta!")
            end
        end
    end)
end

-- Comandos via chat para ativar/desativar funções
player.Chatted:Connect(function(msg)
    local command = msg:lower()
    if command == "!autofarm" then
        GORDOX.Enabled.AutoFarm = not GORDOX.Enabled.AutoFarm
        if GORDOX.Enabled.AutoFarm then
            GORDOX.Notify("AutoFarm ativado!")
            GORDOX.AutoFarm()
        else
            GORDOX.Notify("AutoFarm desativado!")
        end
    elseif command == "!autofruit" then
        GORDOX.Enabled.AutoCollectFruit = not GORDOX.Enabled.AutoCollectFruit
        if GORDOX.Enabled.AutoCollectFruit then
            GORDOX.Notify("Auto coletar frutas ativado!")
            GORDOX.AutoCollectFruit()
        else
            GORDOX.Notify("Auto coletar frutas desativado!")
        end
    elseif command == "!autobox" then
        GORDOX.Enabled.AutoOpenBoxes = not GORDOX.Enabled.AutoOpenBoxes
        if GORDOX.Enabled.AutoOpenBoxes then
            GORDOX.Notify("Auto abrir caixas ativado!")
            GORDOX.AutoOpenBoxes()
        else
            GORDOX.Notify("Auto abrir caixas desativado!")
        end
    elseif command:sub(1, 10) == "!teleport " then
        local loc = command:sub(11)
        GORDOX.TeleportToLocation(loc:gsub("^%l", string.upper))
    elseif command == "!help" then
        GORDOX.Notify("Comandos: !autofarm, !autofruit, !autobox, !teleport <Local>, !help")
    end
end)

GORDOX.Notify("GORDOX Hub carregado! Use !help para comandos.")

return GORDOX
