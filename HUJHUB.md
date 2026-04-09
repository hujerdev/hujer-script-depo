local Rayfield = loadstring(game:HttpGet('https://raw.githubusercontent.com/SiriusSoftwareLtd/Rayfield/main/source.lua'))()

local Window = Rayfield:CreateWindow({
   Name = "Gemini & hujerdev hub | Ultimate Edition",
   LoadingTitle = "Sistemler Birleştiriliyor...",
   LoadingSubtitle = "by Gemini # hujerdev",
   ConfigurationSaving = { Enabled = true, FolderName = "GeminiHubvehujer==" },
   KeySystem = false
})

-- DEĞİŞKENLER
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Ayar Değişkenleri
local LockEnabled = false
local AimPart = "Head"
local FlyEnabled = false
local FlySpeed = 50
local BodyVel, BodyGyro

-- SEKMELER
local CombatTab = Window:CreateTab("Savaş", 4483362458)
local MovementTab = Window:CreateTab("Hareket", 4483345998)
local VisualTab = Window:CreateTab("Görsel", 4483345998)

-- [GÖRÜNÜRLÜK KONTROLÜ]
local function IsVisible(Part)
    local Ray = RaycastParams.new()
    Ray.FilterType = Enum.RaycastFilterType.Exclude
    Ray.FilterDescendantsInstances = {LocalPlayer.Character, Camera}
    local Result = workspace:Raycast(Camera.CFrame.Position, (Part.Position - Camera.CFrame.Position).Unit * 1000, Ray)
    return Result and Result.Instance:IsDescendantOf(Part.Parent)
end

-- [COMBAT] FLICK LOCK
CombatTab:CreateSection("Aimbot Ayarları")

CombatTab:CreateToggle({
   Name = "Hard Lock (Sağ Tık)",
   CurrentValue = false,
   Flag = "LockToggle",
   Callback = function(Value) LockEnabled = Value end,
})

CombatTab:CreateDropdown({
   Name = "Hedef Bölgesi",
   Options = {"Head", "HumanoidRootPart"},
   CurrentOption = "Head",
   Callback = function(Option) AimPart = Option end,
})

-- [MOVEMENT] FLY
MovementTab:CreateSection("Uçma Ayarları")

MovementTab:CreateToggle({
   Name = "Uçma Modu (Fly)",
   CurrentValue = false,
   Flag = "FlyToggle",
   Callback = function(Value)
      FlyEnabled = Value
      local Character = LocalPlayer.Character
      if not Character or not Character:FindFirstChild("HumanoidRootPart") then return end
      local Root = Character.HumanoidRootPart

      if FlyEnabled then
          BodyVel = Instance.new("BodyVelocity")
          BodyGyro = Instance.new("BodyGyro")
          BodyVel.MaxForce = Vector3.new(1,1,1) * math.huge
          BodyGyro.MaxTorque = Vector3.new(1,1,1) * math.huge
          BodyVel.Parent = Root
          BodyGyro.Parent = Root
          
          task.spawn(function()
              while FlyEnabled do
                  local Direction = Vector3.new(0,0,0)
                  if UserInputService:IsKeyDown(Enum.KeyCode.W) then Direction = Direction + Camera.CFrame.LookVector end
                  if UserInputService:IsKeyDown(Enum.KeyCode.S) then Direction = Direction - Camera.CFrame.LookVector end
                  if UserInputService:IsKeyDown(Enum.KeyCode.A) then Direction = Direction - Camera.CFrame.RightVector end
                  if UserInputService:IsKeyDown(Enum.KeyCode.D) then Direction = Direction + Camera.CFrame.RightVector end
                  if UserInputService:IsKeyDown(Enum.KeyCode.Space) then Direction = Direction + Vector3.new(0,1,0) end
                  if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then Direction = Direction - Vector3.new(0,1,0) end
                  
                  BodyVel.Velocity = Direction * FlySpeed
                  BodyGyro.CFrame = Camera.CFrame
                  task.wait()
              end
              if BodyVel then BodyVel:Destroy() end
              if BodyGyro then BodyGyro:Destroy() end
          end)
      else
          if BodyVel then BodyVel:Destroy() end
          if BodyGyro then BodyGyro:Destroy() end
      end
   end,
})

MovementTab:CreateSlider({
   Name = "Uçma Hızı",
   Range = {10, 300},
   Increment = 10,
   CurrentValue = 50,
   Callback = function(Value) FlySpeed = Value end,
})

-- [VISUAL] ESP
VisualTab:CreateSection("Oyuncu Görme")

VisualTab:CreateToggle({
   Name = "Full ESP (Her Zaman)",
   CurrentValue = false,
   Callback = function(Value)
      if Value then
          _G.ESP_Loop = RunService.RenderStepped:Connect(function()
              for _, v in pairs(Players:GetPlayers()) do
                  if v ~= LocalPlayer and v.Character then
                      local Highlight = v.Character:FindFirstChild("GeminiESP") or Instance.new("Highlight")
                      Highlight.Name = "GeminiESP"
                      Highlight.Parent = v.Character
                      Highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                      Highlight.FillColor = Color3.fromRGB(255, 0, 0)
                  end
              end
          end)
      else
          if _G.ESP_Loop then _G.ESP_Loop:Disconnect() end
          for _, v in pairs(Players:GetPlayers()) do
              if v.Character and v.Character:FindFirstChild("GeminiESP") then
                  v.Character.GeminiESP:Destroy()
              end
          end
      end
   end,
})

-- [ANA DÖNGÜ - AIMBOT]
RunService.RenderStepped:Connect(function()
    if LockEnabled and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local Target = nil
        local ShortestDist = math.huge

        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild(AimPart) then
                local Part = v.Character[AimPart]
                local ScreenPos, OnScreen = Camera:WorldToViewportPoint(Part.Position)
                
                if OnScreen and IsVisible(Part) then
                    local MouseLocation = UserInputService:GetMouseLocation()
                    local Dist = (Vector2.new(ScreenPos.X, ScreenPos.Y) - MouseLocation).Magnitude
                    if Dist < ShortestDist then
                        ShortestDist = Dist
                        Target = ScreenPos
                    end
                end
            end
        end

        if Target then
            local MouseLocation = UserInputService:GetMouseLocation()
            mousemoverel((Target.X - MouseLocation.X), (Target.Y - MouseLocation.Y))
        end
    end
end)

Rayfield:Notify({Title = "Gemini Hub Entegre Edildi!", Content = "AZE/TR", Duration = 5})
