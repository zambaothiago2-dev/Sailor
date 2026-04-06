local player = game.Players.LocalPlayer
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local VirtualUser = game:GetService("VirtualUser")

local BossName = "Lonely Hunter" -- Nome do boss

-- GUI
local gui = Instance.new("ScreenGui", player.PlayerGui)

local toggle = Instance.new("TextButton", gui)
toggle.Size = UDim2.new(0,120,0,40)
toggle.Position = UDim2.new(1,-130,0,10)
toggle.Text = "MENU"
toggle.BackgroundColor3 = Color3.fromRGB(30,30,30)
toggle.TextColor3 = Color3.new(1,1,1)

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0,300,0,200)
frame.Position = UDim2.new(0.5,-150,0.5,-100)
frame.BackgroundColor3 = Color3.fromRGB(40,40,40)
frame.Visible = false

local autoboss = Instance.new("TextButton", frame)
autoboss.Size = UDim2.new(0,200,0,40)
autoboss.Position = UDim2.new(0.5,-100,0,60)
autoboss.Text = "Auto Boss"
autoboss.BackgroundColor3 = Color3.fromRGB(60,60,60)
autoboss.TextColor3 = Color3.new(1,1,1)

toggle.MouseButton1Click:Connect(function()
	frame.Visible = not frame.Visible
end)

-- Equipar espada
function EquipSword()
	for i,v in pairs(player.Backpack:GetChildren()) do
		if v:IsA("Tool") then
			v.Parent = player.Character
		end
	end
end

-- Atacar
function Attack()
	VirtualUser:Button1Down(Vector2.new(0,0))
	wait()
	VirtualUser:Button1Up(Vector2.new(0,0))
end

-- Server Hop
function ServerHop()
	local servers = {}
	local req = game:HttpGet("https://games.roblox.com/v1/games/"..game.PlaceId.."/servers/Public?sortOrder=Asc&limit=100")
	local data = HttpService:JSONDecode(req)

	for i,v in pairs(data.data) do
		if v.playing < v.maxPlayers then
			table.insert(servers, v.id)
		end
	end

	if #servers > 0 then
		TeleportService:TeleportToPlaceInstance(game.PlaceId, servers[math.random(1,#servers)], player)
	end
end

-- Auto Boss
autoboss.MouseButton1Click:Connect(function()
	while true do
		wait(2)

		local boss = workspace.Enemies:FindFirstChild(BossName)

		if boss and boss:FindFirstChild("Humanoid") then
			repeat
				wait()
				player.Character.HumanoidRootPart.CFrame =
					boss.HumanoidRootPart.CFrame * CFrame.new(0,0,5)

				EquipSword()
				Attack()

			until boss.Humanoid.Health <= 0

			wait(3)
			ServerHop()
		else
			ServerHop()
		end
	end
end)
