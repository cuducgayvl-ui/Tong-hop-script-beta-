-- Tải thư viện Rayfield UI chính thức (Link RAW Github ổn định)
local Rayfield = loadstring(game:HttpGet('https://raw.githubusercontent.com/SiriusSoftwareLtd/Rayfield/main/source.lua'))()

-- Biến lưu trữ phe mặc định
getgenv().team = "Pirates"

-- Biến lưu trữ Instance của màn hình để bật/tắt
local BlackScreenInstance = nil
local WhiteScreenInstance = nil

-- ==================== CẤU HÌNH CỬA SỔ CHÍNH (XÓA HỆ THỐNG KEY) ====================
local Window = Rayfield:CreateWindow({
   Name = "Cuduc Hub",
   LoadingTitle = "Cuduc Hub Loading...",
   LoadingSubtitle = "by cuduc",
   ConfigurationSaving = {
      Enabled = false,
      FolderName = "CuducHubConfig",
      FileName = "MainConfig"
   },
   Discord = {
      Enabled = false,
      Invite = "pcppJdrdG",
      RememberJoins = true
   },
   KeySystem = false,
})

-- ==================== TẠO CÁC TAB ====================
local MainTab = Window:CreateTab("Tính Năng", "home")
local ScriptsTab = Window:CreateTab("Danh Sách Script", "code")
local UtilityTab = Window:CreateTab("Tiện Ích (Hop)", "globe")
local KeyTab = Window:CreateTab("Lấy Key / Hỗ Trợ", "link")

-- Hàm tiện ích để thông báo khi đang load script
local function NotifyLoading(scriptName)
   Rayfield:Notify({
      Title = "Đang Tải Script",
      Content = "Đang khởi chạy " .. scriptName .. "... Vui lòng đợi!",
      Duration = 3,
      Image = "download"
   })
end

-- ==================== PHẦN MỚI: HỆ THỐNG FIX LAG ĐẦU TIÊN CỦA MAIN TAB ====================
MainTab:CreateSection("⚡ Hệ Thống Fix Lag Nâng Cao ⚡")

-- CHUYỂN ĐỔI THÀNH NÚT BẬT TẮT MÀN HÌNH ĐEN
MainTab:CreateToggle({
   Name = "🖤 Màn hình Đen (Black Screen AFK)",
   CurrentValue = false,
   Flag = "BlackScreenToggle",
   Callback = function(Value)
      if Value then
         -- Nếu bật: Tạo màn hình đen phủ lên
         if not BlackScreenInstance then
            BlackScreenInstance = Instance.new("Frame")
            BlackScreenInstance.Size = UDim2.new(1, 0, 1, 0)
            BlackScreenInstance.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            BlackScreenInstance.ZIndex = 9999999
            BlackScreenInstance.Parent = game:GetService("CoreGui").RobloxGui
         end
         Rayfield:Notify({Title = "Fix Lag", Content = "Đã bật màn hình đen để treo máy!", Duration = 3, Image = "eye-off"})
      else
         -- Nếu tắt: Xóa màn hình đen đi
         if BlackScreenInstance then
            BlackScreenInstance:Destroy()
            BlackScreenInstance = nil
         end
         Rayfield:Notify({Title = "Fix Lag", Content = "Đã tắt màn hình đen!", Duration = 3, Image = "eye"})
      end
   end,
})

-- CHUYỂN ĐỔI THÀNH NÚT BẬT TẮT MÀN HÌNH TRẮNG
MainTab:CreateToggle({
   Name = "🤍 Màn hình Trắng (White Screen AFK)",
   CurrentValue = false,
   Flag = "WhiteScreenToggle",
   Callback = function(Value)
      if Value then
         -- Nếu bật: Tạo màn hình trắng phủ lên
         if not WhiteScreenInstance then
            WhiteScreenInstance = Instance.new("Frame")
            WhiteScreenInstance.Size = UDim2.new(1, 0, 1, 0)
            WhiteScreenInstance.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            WhiteScreenInstance.ZIndex = 9999999
            WhiteScreenInstance.Parent = game:GetService("CoreGui").RobloxGui
         end
         Rayfield:Notify({Title = "Fix Lag", Content = "Đã bật màn hình trắng!", Duration = 3, Image = "eye"})
      else
         -- Nếu tắt: Xóa màn hình trắng đi
         if WhiteScreenInstance then
            WhiteScreenInstance:Destroy()
            WhiteScreenInstance = nil
         end
         Rayfield:Notify({Title = "Fix Lag", Content = "Đã tắt màn hình trắng!", Duration = 3, Image = "eye"})
      end
   end,
})

MainTab:CreateButton({
   Name = "🗑️ Xóa Đồ Họa (Remove Textures/Materials)",
   Info = "Xóa toàn bộ vật liệu bề mặt của đất, đá, nước để game mượt hơn.",
   Callback = function()
      local workspace = game:GetService("Workspace")
      for _, v in pairs(workspace:GetDescendants()) do
         if v:IsA("MeshPart") or v:IsA("Part") or v:IsA("CornerWedgePart") or v:IsA("WedgePart") then
            v.Material = Enum.Material.SmoothPlastic
         elseif v:IsA("Texture") or v:IsA("Decal") then
            v:Destroy()
         end
      end
      Rayfield:Notify({Title = "Fix Lag", Content = "Đã làm mịn vật liệu và xóa chất lượng đồ họa!", Duration = 3, Image = "zap"})
   end,
})

MainTab:CreateButton({
   Name = "❌ Xóa Tất Cả (Full Optimization/Low Render)",
   Info = "Xóa hiệu ứng bụi, sương mù, bóng đổ, hiệu ứng kỹ năng của game để tăng FPS tối đa.",
   Callback = function()
      local Lighting = game:GetService("Lighting")
      local Terrain = game:GetService("Workspace").Terrain
      
      Lighting.GlobalShadows = false
      Lighting.FogEnd = 9e9
      settings().Rendering.QualityLevel = 1
      
      Terrain.WaterWaveSize = 0
      Terrain.WaterWaveSpeed = 0
      Terrain.WaterReflectance = 0
      Terrain.WaterTransparency = 0
      
      for _, effect in pairs(Lighting:GetChildren()) do
         if effect:IsA("PostEffect") or effect:IsA("BloomEffect") or effect:IsA("BlurEffect") or effect:IsA("ColorCorrectionEffect") or effect:IsA("SunRaysEffect") then
            effect.Enabled = false
         end
      end
      
      Rayfield:Notify({Title = "Fix Lag", Content = "Đã giảm tải và xóa bỏ tất cả hiệu ứng nặng!", Duration = 3, Image = "trash"})
   end,
})

-- ==================== CÁC PHẦN CÒN LẠI CỦA MAIN TAB ====================
MainTab:CreateSection("✨ Liên Kết Mới Cập Nhật ✨")
MainTab:CreateButton({
   Name = "📢 THAM GIA DISCORD CUDUC HUB 📢",
   Callback = function()
      setclipboard("https://discord.gg/pcppJdrdG")
      Rayfield:Notify({ Title = "Đã Sao Chép Link", Content = "Đã sao chép link Discord vào bộ nhớ tạm!", Duration = 5, Image = "message-square" })
   end,
})

MainTab:CreateSection("Chọn Phe Vào Game (Auto Join Team)")
MainTab:CreateDropdown({
   Name = "Chọn Phe Nhân Vật",
   Options = {"Pirates (Hải Tặc)", "Marines (Hải Quân)"},
   CurrentOption = {"Pirates (Hải Tặc)"},
   MultipleOptions = false,
   Flag = "TeamSelectorDropdown",
   Callback = function(Option)
      if Option[1] == "Pirates (Hải Tặc)" then getgenv().team = "Pirates" else getgenv().team = "Marines" end
   end,
})

MainTab:CreateSection("Cài Đặt Nhân Vật")
MainTab:CreateSlider({ Name = "Tốc độ chạy", Range = {16, 500}, Increment = 1, Suffix = "Speed", CurrentValue = 16, Flag = "WalkSpeedSlider", Callback = function(Value) pcall(function() game:GetService("Players").LocalPlayer.Character.Humanoid.WalkSpeed = Value end) end })
MainTab:CreateSlider({ Name = "Độ cao nhảy", Range = {50, 1000}, Increment = 1, Suffix = "Power", CurrentValue = 50, Flag = "JumpPowerSlider", Callback = function(Value) pcall(function() game:GetService("Players").LocalPlayer.Character.Humanoid.JumpPower = Value end) end })

-- ==================== TAB TIỆN ÍCH (HOP SERVER & BOSS) ====================
local Http = game:GetService("HttpService")
local TPS = game:GetService("TeleportService")
local Api = "https://games.roblox.com/v1/games/"
local _place = game.PlaceId

local function HopServerLogic()
   local _servers = Api..tostring(_place).."/servers/Public?sortOrder=Asc&limit=100"
   local Server, Next; repeat
      local pcallSuccess, Servers = pcall(function() return Http:JSONDecode(game:HttpGet(_servers .. ((Next and "&cursor="..Next) or ""))) end)
      if pcallSuccess and Servers and Servers.data then
         for _, v in pairs(Servers.data) do if v.playing and v.playing > 0 and v.playing < v.maxPlayers then Server = v break end end
         Next = Servers.nextPageCursor
      else break end
   until Server or not Next
   if Server then TPS:TeleportToPlaceInstance(_place, Server.id, game:GetService("Players").LocalPlayer) end
end

UtilityTab:CreateButton({ Name = "Hop Server (Thường)", Callback = function() NotifyLoading("Hop Server") loadstring(game:HttpGet("https://raw.githubusercontent.com/fakekuri/Okhubhere/refs/heads/main/Hopserver.lua"))() end })
UtilityTab:CreateButton({ Name = "Hop Server Ít Người (Low Players)", Callback = function() HopServerLogic() end })

-- ==================== TAB DANH SÁCH SCRIPT ====================
ScriptsTab:CreateSection("Scripts Free (Không Key)")
ScriptsTab:CreateButton({ Name = "Kid Hub Kaitun (Mới)", Callback = function() NotifyLoading("Kid Hub Kaitun") loadstring(game:HttpGet("https://raw.githubusercontent.com/realkidhub/realkid/refs/heads/main/kaitun.lua"))() end })
ScriptsTab:CreateButton({ Name = "Panda Hub", Callback = function() NotifyLoading("Panda Hub") loadstring(game:HttpGet("https://raw.githubusercontent.com/nvb201112/the_real_Panda-Hub/refs/heads/main/BloxFruits.luau"))() end })
ScriptsTab:CreateButton({ Name = "Speed Hub X", Callback = function() NotifyLoading("Speed Hub X") loadstring(game:HttpGet("https://raw.githubusercontent.com/AhmadV99/Speed-Hub-X/main/SpeedHubX.lua", true))() end })
ScriptsTab:CreateButton({ Name = "Mukuro Hub", Callback = function() NotifyLoading("Mukuro Hub") loadstring(game:HttpGet"https://raw.githubusercontent.com/xQuartyx/DonateMe/main/ScriptLoader")() end })
ScriptsTab:CreateButton({ Name = "Dragon Hub", Callback = function() NotifyLoading("Dragon Hub") loadstring(game:HttpGet("https://raw.githubusercontent.com/dragonhubdev/dragonwitheveryone/refs/heads/main/Main-BF.lua"))() end })
ScriptsTab:CreateButton({ Name = "Redz Hub", Callback = function() NotifyLoading("Redz Hub") loadstring(game:HttpGet("https://raw.githubusercontent.com/fakekuri/idk-hub/refs/heads/main/RedzHub.luau"))() end })
ScriptsTab:CreateButton({ Name = "Fix Lag Cực Mạnh", Callback = function() NotifyLoading("Fix Lag Cực Mạnh") loadstring(game:HttpGet("https://raw.githubusercontent.com/TurboLite/Script/main/FixLag.lua"))() end })
ScriptsTab:CreateButton({ Name = "Banana Hub", Callback = function() NotifyLoading("Banana Hub") loadstring(game:HttpGet("https://raw.githubusercontent.com/longhihilonghihi-hub/BananaHub/refs/heads/main/CombackVersion"))() end })

ScriptsTab:CreateSection("Scripts VIP (YÊU CẦU KEY RIÊNG)")
ScriptsTab:CreateButton({ Name = "W-Azure (Cần Key)", Callback = function() NotifyLoading("W-Azure") loadstring(game:HttpGet("https://api.luarmor.net/files/v3/loaders/3b2169cf53bc6104dabe8e19562e5cc2.lua"))() end })
ScriptsTab:CreateButton({ Name = "HoHo Hub (Cần Key)", Callback = function() NotifyLoading("HoHo Hub") loadstring(game:HttpGet("https://raw.githubusercontent.com/acsu123/HOHO_H/main/Loading_UI"))() end })

Rayfield:Notify({
   Title = "Thành Công!",
   Content = "Cuduc Hub đã nạp hoàn tất.",
   Duration = 5,
   Image = "check",
})
