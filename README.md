-- [[ ANTI-TSUNAMI ULTIMATE SHIELD ]] --
-- مخصص للعمل في أغلب مابات التسونامي عبر Delta

local Player = game.Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Root = Character:WaitForChild("HumanoidRootPart")
local Hum = Character:WaitForChild("Humanoid")

-- 1. وظيفة لجعل الماء "شفاف" ولا يلمسك
local function AntiTouch()
    for _, v in pairs(workspace:GetDescendants()) do
        -- البحث عن أجزاء الماء أو الموجة
        if v:IsA("BasePart") and (v.Name:lower():find("water") or v.Name:lower():find("tsunami")) then
            v.CanTouch = false   -- لا يلمسك (يمنع الضرر)
            v.CanCollide = false  -- لا يصطدم بك (يمنع الدفع)
            v.CastShadow = false  -- للتقليل من اللاق
        end
    end
end

-- 2. تثبيت اللاعب (Anti-Push)
-- يمنع الموجة من سحبك حتى لو كان هناك "قوة فيزيائية"
game:GetService("RunService").Heartbeat:Connect(function()
    AntiTouch() -- تحديث مستمر لأن الموجة تتغير
    
    -- تصفير أي قوة دفع خارجية تحاول تحريكك

    
