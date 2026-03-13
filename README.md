local Players = game:GetService("Players")
local player = Players.LocalPlayer
local WHITELIST = {
 "LipeLovesJesus",
 "souzaaazr7",
 "tong_ton66",
 "hacjdk9",
 "exiled57",
 "gorilatortinho67",
 "Secundaria_614",
 "Roubeumbrainrot98798",
}
local autorizado = false
for _, nome in ipairs(WHITELIST) do
 if player.Name == nome then
 autorizado = true
 break
 end
end
if not autorizado then
 warn(" Acesso negado para: " .. player.Name)
 task.wait(1)
 player:Kick(" Voc no est autorizado a usar este script.")
 return
end
print(" Acesso autorizado para:", player.Name)
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")
local AG_KEY = "LacerdaHub_AG_" .. player.UserId
_G[AG_KEY] = false
local ConnectionManager = {}
ConnectionManager.__index = ConnectionManager
function ConnectionManager.new()
 local self = setmetatable({}, ConnectionManager)
 self.connections = {}
 return self
end
function ConnectionManager:Add(name, connection)
 if self.connections[name] then
 pcall(function() self.connections[name]:Disconnect() end)
 end
 self.connections[name] = connection
end
function ConnectionManager:Remove(name)
 if self.connections[name] then
 pcall(function() self.connections[name]:Disconnect() end)
 self.connections[name] = nil
 end
end
function ConnectionManager:DisconnectAll()
 for _, conn in pairs(self.connections) do
 pcall(function() conn:Disconnect() end)
 end
 self.connections = {}
end
local globalConnections = ConnectionManager.new()
local CharacterCache = {
 character = nil,
 hrp = nil,
 hum = nil,
 lastUpdate = 0,
 updateInterval = 0.5
}
local function UpdateCharacterCache(forceUpdate)
 local now = tick()
 if not forceUpdate and now - CharacterCache.lastUpdate < CharacterCache.updateInterval then
 return CharacterCache.character ~= nil
 end
 CharacterCache.lastUpdate = now
 CharacterCache.character = player.Character
 if CharacterCache.character then
 CharacterCache.hrp = CharacterCache.character:FindFirstChild("HumanoidRootPart")
 CharacterCache.hum = CharacterCache.character:FindFirstChild("Humanoid")
 return CharacterCache.hrp ~= nil and CharacterCache.hum ~= nil
 end
 CharacterCache.hrp = nil
 CharacterCache.hum = nil
 return false
end
player.CharacterAdded:Connect(function()
 task.wait(0.3)
 UpdateCharacterCache(true)
end)
local Config = {
 SpeedAutoActive = true,
 SPEED_NORMAL = 60,
 SPEED_STEAL = 30,
 Speed55Value = 60,
 Speed30Value = 30,
 NoAnimsEnabled = false,
 AutoBatEnabled = false,
 AntiRagdollEnabled = false,
 OptimizerXrayEnabled = false,
 AutoGrabEnabled = false,
 AutoGrabRange = 7,
 TrackerPlayerEnabled = false,
 GalaxyGravityPercent = 70,
 GalaxyEnabled = false,
 HopPower = 35,
 HopCooldown = 0.08,
 AutoTpOnHitEnabled = false,
}
local Values = {
 DEFAULT_GRAVITY = 196.2,
}
local ConfigFileName = "lacerda_config.json"
local function SaveConfig()
 local data = {}
 for k, v in pairs(Config) do data[k] = v end
 for k, v in pairs(Values) do data[k] = v end
 local success = false
 if writefile then
 pcall(function()
 writefile(ConfigFileName, HttpService:JSONEncode(data))
 success = true
 end)
 end
 return success
end
local configLoaded = false
pcall(function()
 if readfile and isfile and isfile(ConfigFileName) then
 local data = HttpService:JSONDecode(readfile(ConfigFileName))
 if data then
 for k, v in pairs(data) do
 if Config[k] ~= nil then Config[k] = v end
 end
 for k, v in pairs(data) do
 if Values[k] ~= nil then Values[k] = v end
 end
 configLoaded = true
 print(" Configurao carregada")
 end
 end
end)
Config.AutoGrabRange = 7
local function SetSpeedAutoEnabled(state)
 globalConnections:Remove("SpeedAuto")
 if state then
 globalConnections:Add("SpeedAuto", RunService.Heartbeat:Connect(function()
 if not UpdateCharacterCache() then return end
 local moveDir = CharacterCache.hum.MoveDirection
 if moveDir.Magnitude > 0.1 then
 local vel =(CharacterCache.hum.WalkSpeed < 25) and Config.SPEED_STEAL or Config.SPEED_NORMAL
 CharacterCache.hrp.AssemblyLinearVelocity = Vector3.new(
 moveDir.X * vel,
 CharacterCache.hrp.AssemblyLinearVelocity.Y,
 moveDir.Z * vel
)
 end
 end))
 end
 Config.SpeedAutoActive = state
 SaveConfig()
end
SetSpeedAutoEnabled(Config.SpeedAutoActive)
local galaxyVectorForce = nil
local galaxyAttachment = nil
local galaxyEnabled = false
local hopsEnabled = false
local lastHopTime = 0
local spaceHeld = false
local originalJumpPower = 50
local jumpRequestConn = nil
local function captureOriginalJumpPower()
 local c = player.Character
 if not c then return end
 local hum = c:FindFirstChildOfClass("Humanoid")
 if hum and hum.JumpPower > 0 then
 originalJumpPower = hum.JumpPower
 end
end
task.spawn(function() task.wait(1); captureOriginalJumpPower() end)
local function setupGalaxyForce()
 pcall(function()
 local c = player.Character
 if not c then return end
 local h = c:FindFirstChild("HumanoidRootPart")
 if not h then return end
 if galaxyVectorForce then galaxyVectorForce:Destroy() end
 if galaxyAttachment then galaxyAttachment:Destroy() end
 galaxyAttachment = Instance.new("Attachment")
 galaxyAttachment.Parent = h
 galaxyVectorForce = Instance.new("VectorForce")
 galaxyVectorForce.Attachment0 = galaxyAttachment
 galaxyVectorForce.ApplyAtCenterOfMass = true
 galaxyVectorForce.RelativeTo = Enum.ActuatorRelativeTo.World
 galaxyVectorForce.Force = Vector3.new(0, 0, 0)
 galaxyVectorForce.Parent = h
 end)
end
local function updateGalaxyForce()
 if not galaxyEnabled or not galaxyVectorForce then return end
 local c = player.Character
 if not c then return end
 local mass = 0
 for _, p in ipairs(c:GetDescendants()) do
 if p:IsA("BasePart") then mass = mass + p:GetMass() end
 end
 local tg = Values.DEFAULT_GRAVITY *(Config.GalaxyGravityPercent / 100)
 galaxyVectorForce.Force = Vector3.new(0, mass *(Values.DEFAULT_GRAVITY - tg) * 0.95, 0)
end
local function adjustGalaxyJump()
 pcall(function()
 local c = player.Character
 if not c then return end
 local hum = c:FindFirstChildOfClass("Humanoid")
 if not hum then return end
 if not galaxyEnabled then
 hum.JumpPower = originalJumpPower
 return
 end
 local ratio = math.sqrt((Values.DEFAULT_GRAVITY *(Config.GalaxyGravityPercent / 100)) / Values.DEFAULT_GRAVITY)
 hum.JumpPower = originalJumpPower * ratio
 end)
end
local function doMiniHop()
 if not hopsEnabled then return end
 pcall(function()
 local c = player.Character
 if not c then return end
 local h = c:FindFirstChild("HumanoidRootPart")
 local hum = c:FindFirstChildOfClass("Humanoid")
 if not h or not hum then return end
 if tick() - lastHopTime < Config.HopCooldown then return end
 lastHopTime = tick()
 h.AssemblyLinearVelocity = Vector3.new(
 h.AssemblyLinearVelocity.X,
 Config.HopPower,
 h.AssemblyLinearVelocity.Z
)
 end)
end
local function startGalaxy()
 galaxyEnabled = true
 hopsEnabled = true
 setupGalaxyForce()
 adjustGalaxyJump()
 if jumpRequestConn then jumpRequestConn:Disconnect() end
 jumpRequestConn = UserInputService.JumpRequest:Connect(function()
 if hopsEnabled then
 spaceHeld = true
 doMiniHop()
 task.delay(0.15, function() spaceHeld = false end)
 end
 end)
 print(" Galaxy ATIVADO")
end
local function stopGalaxy()
 galaxyEnabled = false
 hopsEnabled = false
 if jumpRequestConn then jumpRequestConn:Disconnect(); jumpRequestConn = nil end
 if galaxyVectorForce then galaxyVectorForce:Destroy(); galaxyVectorForce = nil end
 if galaxyAttachment then galaxyAttachment:Destroy(); galaxyAttachment = nil end
 adjustGalaxyJump()
 print(" Galaxy DESATIVADO")
end
local function SetGalaxyGravity(percent)
 Config.GalaxyGravityPercent = percent
 if galaxyEnabled then
 updateGalaxyForce()
 adjustGalaxyJump()
 end
 SaveConfig()
end
local function ToggleGalaxy(state)
 Config.GalaxyEnabled = state
 if state then startGalaxy() else stopGalaxy() end
 SaveConfig()
end
globalConnections:Add("GalaxyHeartbeat", RunService.Heartbeat:Connect(function()
 if hopsEnabled and spaceHeld then doMiniHop() end
 if galaxyEnabled then updateGalaxyForce() end
end))
UserInputService.InputBegan:Connect(function(input)
 if input.KeyCode == Enum.KeyCode.Space then
 spaceHeld = true
 if hopsEnabled then doMiniHop() end
 end
end)
UserInputService.InputEnded:Connect(function(input)
 if input.KeyCode == Enum.KeyCode.Space then spaceHeld = false end
end)
player.CharacterAdded:Connect(function()
 task.wait(1)
 captureOriginalJumpPower()
 if galaxyEnabled then
 setupGalaxyForce()
 adjustGalaxyJump()
 end
end)
local arIsRunning = false
local arConnections = {}
local arCachedChar = {}
local function arCacheCharacter()
 local char = player.Character
 if not char then return false end
 local hum = char:FindFirstChildOfClass("Humanoid")
 local root = char:FindFirstChild("HumanoidRootPart")
 if not hum or not root then return false end
 arCachedChar = { character = char, humanoid = hum, root = root }
 return true
end
local function arIsRagdolled()
 if not arCachedChar.humanoid then return false end
 local state = arCachedChar.humanoid:GetState()
 local ragdollStates = {
 [Enum.HumanoidStateType.Physics] = true,
 [Enum.HumanoidStateType.Ragdoll] = true,
 [Enum.HumanoidStateType.FallingDown] = true,
 }
 if ragdollStates[state] then return true end
 local endTime = player:GetAttribute("RagdollEndTime")
 if endTime then
 local now = workspace:GetServerTimeNow()
 if(endTime - now) > 0 then return true end
 end
 return false
end
local function arPreventRagdoll()
 if not arCachedChar.humanoid or not arCachedChar.root then return end
 local hum = arCachedChar.humanoid
 local root = arCachedChar.root
 pcall(function()
 player:SetAttribute("RagdollEndTime", workspace:GetServerTimeNow() - 1)
 end)
 if hum.Health > 0 then
 pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
 end
 pcall(function()
 if root.Anchored then root.Anchored = false end
 root.AssemblyLinearVelocity = Vector3.zero
 root.AssemblyAngularVelocity = Vector3.zero
 end)
end
local function arKeepMotors()
 if not arCachedChar.character then return end
 for _, obj in ipairs(arCachedChar.character:GetDescendants()) do
 if obj:IsA("Motor6D") and not obj.Enabled then
 pcall(function() obj.Enabled = true end)
 end
 end
end
local function arSetupCamera()
 local camConn = RunService.Heartbeat:Connect(function()
 if not arCachedChar.humanoid then return end
 local cam = workspace.CurrentCamera
 if cam and cam.CameraSubject ~= arCachedChar.humanoid then
 cam.CameraSubject = arCachedChar.humanoid
 end
 end)
 table.insert(arConnections, camConn)
end
local function arHeartbeatLoop()
 while arIsRunning do
 task.wait()
 if not Config.AntiRagdollEnabled then task.wait(0.5); continue end
 if arIsRagdolled() then
 arPreventRagdoll()
 arKeepMotors()
 end
 end
end
local function arOnCharacterAdded()
 for _, conn in ipairs(arConnections) do
 pcall(function() conn:Disconnect() end)
 end
 arConnections = {}
 task.wait(0.5)
 if arCacheCharacter() then
 arSetupCamera()
 arIsRunning = true
 task.spawn(arHeartbeatLoop)
 end
end
local function toggleAntiRagdoll(state)
 Config.AntiRagdollEnabled = state
 SaveConfig()
end
task.spawn(function()
 task.wait(1)
 if arCacheCharacter() then
 arSetupCamera()
 arIsRunning = true
 task.spawn(arHeartbeatLoop)
 end
end)
player.CharacterAdded:Connect(arOnCharacterAdded)
if Config.GalaxyEnabled then
 task.spawn(function() task.wait(1); startGalaxy() end)
end
local TrackerPlayerModule = {}
TrackerPlayerModule.ativo = false
TrackerPlayerModule.followConnection = nil
TrackerPlayerModule.lookConnection = nil
TrackerPlayerModule.align = nil
TrackerPlayerModule.attachment = nil
local TRACKER_SPEED = 60
local TRACKER_TARGET_OFFSET = Vector3.new(0, 1.5, -1.8)
local function getTrackerNearestEnemy()
 if not UpdateCharacterCache() then return nil end
 local nearest, dist = nil, math.huge
 for _, plr in ipairs(Players:GetPlayers()) do
 if plr ~= player and plr.Character then
 local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
 local hum = plr.Character:FindFirstChildOfClass("Humanoid")
 if hrp and hum and hum.Health > 0 then
 local d =(CharacterCache.hrp.Position - hrp.Position).Magnitude
 if d < dist then dist = d; nearest = hrp end
 end
 end
 end
 return nearest
end
local function startTrackerLookAt()
 if not UpdateCharacterCache() then return end
 CharacterCache.hum.AutoRotate = false
 TrackerPlayerModule.attachment = Instance.new("Attachment", CharacterCache.hrp)
 TrackerPlayerModule.align = Instance.new("AlignOrientation")
 TrackerPlayerModule.align.Attachment0 = TrackerPlayerModule.attachment
 TrackerPlayerModule.align.Mode = Enum.OrientationAlignmentMode.OneAttachment
 TrackerPlayerModule.align.Responsiveness = 200
 TrackerPlayerModule.align.MaxTorque = 4e5
 TrackerPlayerModule.align.Parent = CharacterCache.hrp
 TrackerPlayerModule.lookConnection = RunService.Heartbeat:Connect(function()
 if not TrackerPlayerModule.ativo then return end
 if not UpdateCharacterCache() then return end
 local target = getTrackerNearestEnemy()
 if not target then return end
 pcall(function()
 local lookPos = Vector3.new(target.Position.X, CharacterCache.hrp.Position.Y, target.Position.Z)
 TrackerPlayerModule.align.CFrame = CFrame.lookAt(CharacterCache.hrp.Position, lookPos)
 end)
 end)
end
local function stopTrackerLookAt()
 if UpdateCharacterCache() and CharacterCache.hum then
 CharacterCache.hum.AutoRotate = true
 end
 if TrackerPlayerModule.lookConnection then
 TrackerPlayerModule.lookConnection:Disconnect()
 TrackerPlayerModule.lookConnection = nil
 end
 if TrackerPlayerModule.align then pcall(function() TrackerPlayerModule.align:Destroy() end); TrackerPlayerModule.align = nil end
 if TrackerPlayerModule.attachment then pcall(function() TrackerPlayerModule.attachment:Destroy() end); TrackerPlayerModule.attachment = nil end
end
local function startTrackerFollow()
 if not UpdateCharacterCache() then return end
 startTrackerLookAt()
 pcall(function() CharacterCache.hrp.CFrame = CharacterCache.hrp.CFrame + Vector3.new(0, 2, 0) end)
 TrackerPlayerModule.followConnection = RunService.Heartbeat:Connect(function()
 if not TrackerPlayerModule.ativo then return end
 if not UpdateCharacterCache() then return end
 local target = getTrackerNearestEnemy()
 if not target then
 pcall(function() CharacterCache.hrp.AssemblyLinearVelocity = Vector3.new(0, CharacterCache.hrp.AssemblyLinearVelocity.Y, 0) end)
 return
 end
 pcall(function()
 local desiredPos = target.CFrame:PointToWorldSpace(TRACKER_TARGET_OFFSET)
 local dir = desiredPos - CharacterCache.hrp.Position
 if dir.Magnitude > 0.05 then
 CharacterCache.hrp.AssemblyLinearVelocity = Vector3.new(dir.Unit.X * TRACKER_SPEED, CharacterCache.hrp.AssemblyLinearVelocity.Y, dir.Unit.Z * TRACKER_SPEED)
 else
 CharacterCache.hrp.AssemblyLinearVelocity = Vector3.new(0, CharacterCache.hrp.AssemblyLinearVelocity.Y, 0)
 end
 end)
 end)
end
local function stopTrackerFollow()
 if TrackerPlayerModule.followConnection then
 TrackerPlayerModule.followConnection:Disconnect()
 TrackerPlayerModule.followConnection = nil
 end
 stopTrackerLookAt()
 if UpdateCharacterCache() and CharacterCache.hrp then
 CharacterCache.hrp.AssemblyLinearVelocity = Vector3.new(0, CharacterCache.hrp.AssemblyLinearVelocity.Y, 0)
 end
end
local function toggleTrackerPlayer(newState)
 TrackerPlayerModule.ativo = newState
 Config.TrackerPlayerEnabled = newState
 if TrackerPlayerModule.ativo then
 UpdateCharacterCache(true)
 startTrackerFollow()
 else
 stopTrackerFollow()
 end
 SaveConfig()
end
local AutoBatModule = {}
AutoBatModule.lastAttack = 0
AutoBatModule.attackInterval = 0.1
AutoBatModule.cachedTarget = nil
AutoBatModule.lastTargetSearch = 0
AutoBatModule.searchInterval = 0.3
function AutoBatModule.FindTarget()
 local now = tick()
 if now - AutoBatModule.lastTargetSearch < AutoBatModule.searchInterval and AutoBatModule.cachedTarget then
 return AutoBatModule.cachedTarget
 end
 AutoBatModule.lastTargetSearch = now
 if not UpdateCharacterCache() then AutoBatModule.cachedTarget = nil; return nil end
 local target, dist = nil, 18
 for _, v in pairs(workspace:GetChildren()) do
 if v:IsA("Model") and v ~= CharacterCache.character and v:FindFirstChild("HumanoidRootPart") then
 local d =(CharacterCache.hrp.Position - v.HumanoidRootPart.Position).Magnitude
 if d < dist then dist = d; target = v end
 end
 end
 AutoBatModule.cachedTarget = target
 return target
end
function AutoBatModule.Toggle(state)
 Config.AutoBatEnabled = state
 if state then
 globalConnections:Add("AutoBat", RunService.Heartbeat:Connect(function()
 if not Config.AutoBatEnabled or not UpdateCharacterCache() then return end
 local now = tick()
 if now - AutoBatModule.lastAttack < AutoBatModule.attackInterval then return end
 local tool = CharacterCache.character:FindFirstChild("Bat") or CharacterCache.character:FindFirstChild("Taco")
 if not tool then
 local bpTool = player.Backpack:FindFirstChild("Bat") or player.Backpack:FindFirstChild("Taco")
 if bpTool then bpTool.Parent = CharacterCache.character; tool = bpTool end
 end
 local target = AutoBatModule.FindTarget()
 if target then
 CharacterCache.hrp.CFrame = CFrame.new(
 CharacterCache.hrp.Position,
 Vector3.new(target.HumanoidRootPart.Position.X, CharacterCache.hrp.Position.Y, target.HumanoidRootPart.Position.Z)
)
 end
 if tool then tool:Activate(); AutoBatModule.lastAttack = now end
 end))
 else
 globalConnections:Remove("AutoBat")
 AutoBatModule.cachedTarget = nil
 end
 SaveConfig()
end
local AutoGrabModule = {}
AutoGrabModule.CurrentBrainrot = nil
AutoGrabModule.StealCycleStart = 0
AutoGrabModule.StealCycleDuration = 0.15
AutoGrabModule.IsStealingInProgress = false
local agLoopActive = false
local function agGetPos(prompt)
 local p = prompt.Parent
 if p:IsA("BasePart") then return p.Position end
 if p:IsA("Model") then
 local prim = p.PrimaryPart or p:FindFirstChildWhichIsA("BasePart")
 return prim and prim.Position
 end
 if p:IsA("Attachment") then return p.WorldPosition end
 local part = p:FindFirstChildWhichIsA("BasePart", true)
 return part and part.Position
end
local function agFindNearest()
 local c = player.Character
 if not c then return nil end
 local hrp = c:FindFirstChild("HumanoidRootPart") or c:FindFirstChild("UpperTorso")
 if not hrp then return nil end
 local plots = workspace:FindFirstChild("Plots")
 if not plots then return nil end
 local myPos = hrp.Position
 local nearest, nearestDist = nil, Config.AutoGrabRange
 for _, plot in ipairs(plots:GetChildren()) do
 for _, obj in ipairs(plot:GetDescendants()) do
 if obj:IsA("ProximityPrompt") and obj.Enabled and obj.ActionText == "Steal" then
 local pos = agGetPos(obj)
 if pos then
 local dist =(myPos - pos).Magnitude
 if dist <= obj.MaxActivationDistance and dist < nearestDist then
 nearest = obj
 nearestDist = dist
 end
 end
 end
 end
 end
 return nearest
end
local function agGetAnimalName(prompt)
 if not prompt then return "Procurando brainrot..." end
 local function isIgnored(text)
 if not text or text == "" then return true end
 local lower = text:lower()
 if lower:match("%$") then return true end
 if lower:match("%d+%.?%d*[kmb]") then return true end
 if lower:match("/s") then return true end
 if lower:match("^%d") then return true end
 local ignoreList = {
 "steal","coletar","epico","pico","raro","comum","lendario","lendrio",
 "secreto","incomum","especial","offline","dinheiro","grab",
 "base","plot","part","model","mesh","union","handle","hitbox",
 "platform","floor","ground","spawn","stock","projectiles",
 }
 for _, word in ipairs(ignoreList) do
 if lower == word then return true end
 end
 if lower:match("^%x+%-%x+%-%x+%-%x+%-%x+$") then return true end
 return false
 end
 local promptPos = nil
 local pp = prompt.Parent
 if pp:IsA("BasePart") then promptPos = pp.Position
 elseif pp:IsA("Model") then
 local prim = pp.PrimaryPart or pp:FindFirstChildWhichIsA("BasePart")
 if prim then promptPos = prim.Position end
 end
 local plot = prompt.Parent
 for _ = 1, 8 do
 if plot.Parent then plot = plot.Parent end
 if plot.Parent and(plot.Parent.Name == "Plots" or plot.Parent:IsA("Workspace")) then break end
 end
 local bestName, bestDist = nil, 50
 for _, child in ipairs(plot:GetDescendants()) do
 if child:IsA("BillboardGui") then
 for _, label in ipairs(child:GetDescendants()) do
 if label:IsA("TextLabel") and not isIgnored(label.Text) then
 if promptPos then
 local modelRoot = child:FindFirstAncestorWhichIsA("Model")
 if modelRoot then
 local part = modelRoot.PrimaryPart or modelRoot:FindFirstChildWhichIsA("BasePart")
 if part then
 local dist =(part.Position - promptPos).Magnitude
 if dist < bestDist then bestDist = dist; bestName = label.Text end
 end
 end
 else
 bestName = label.Text
 end
 break
 end
 end
 end
 end
 return bestName or "Animal"
end
local function agFirePrompt(prompt)
 if not prompt then return end
 task.spawn(function()
 pcall(function()
 fireproximityprompt(prompt, 10000)
 prompt:InputHoldBegin()
 task.wait(0.04)
 prompt:InputHoldEnd()
 end)
 end)
end
local function agGrabLoop()
 while _G[AG_KEY] do
 local c = player.Character
 local hum = c and c:FindFirstChildOfClass("Humanoid")
 if hum and hum.WalkSpeed > 29 then
 local nearest = agFindNearest()
 if nearest then
 AutoGrabModule.IsStealingInProgress = true
 AutoGrabModule.StealCycleStart = tick()
 AutoGrabModule.CurrentBrainrot = {
 Info = { DisplayName = agGetAnimalName(nearest), GenerationText = "$?/s" },
 Prompt = nearest
 }
 task.wait(0.07)
 agFirePrompt(nearest)
 task.wait(AutoGrabModule.StealCycleDuration)
 AutoGrabModule.IsStealingInProgress = false
 AutoGrabModule.CurrentBrainrot = nil
 end
 end
 task.wait(0.3)
 end
 agLoopActive = false
end
function AutoGrabModule.Toggle(state)
 Config.AutoGrabEnabled = state
 _G[AG_KEY] = state
 if state then
 if not agLoopActive then agLoopActive = true; task.spawn(agGrabLoop) end
 else
 AutoGrabModule.CurrentBrainrot = nil
 AutoGrabModule.IsStealingInProgress = false
 end
 SaveConfig()
end
local function ToggleNoAnims(state)
 Config.NoAnimsEnabled = state
 if state then
 local lastCheck = 0
 globalConnections:Add("NoAnims", RunService.Heartbeat:Connect(function()
 local now = tick()
 if now - lastCheck < 0.2 then return end
 lastCheck = now
 if not UpdateCharacterCache() then return end
 for _, track in pairs(CharacterCache.hum:GetPlayingAnimationTracks()) do track:Stop() end
 local animate = CharacterCache.character:FindFirstChild("Animate")
 if animate and animate.Enabled then animate.Enabled = false end
 end))
 else
 globalConnections:Remove("NoAnims")
 if UpdateCharacterCache() then
 local animate = CharacterCache.character:FindFirstChild("Animate")
 if animate then animate.Enabled = true end
 end
 end
 SaveConfig()
end
local originalTransparency = {}
local xrayEnabled = false
local function ToggleOptimizerXray(state)
 Config.OptimizerXrayEnabled = state
 if state then
 if getgenv then getgenv().OPTIMIZER_ACTIVE = true end
 pcall(function()
 settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
 Lighting.GlobalShadows = false
 Lighting.Brightness = 3
 Lighting.FogEnd = 9e9
 end)
 pcall(function()
 for _, obj in ipairs(workspace:GetDescendants()) do
 pcall(function()
 if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
 obj:Destroy()
 elseif obj:IsA("BasePart") then
 obj.CastShadow = false
 obj.Material = Enum.Material.Plastic
 end
 end)
 end
 end)
 xrayEnabled = true
 pcall(function()
 for _, obj in ipairs(workspace:GetDescendants()) do
 if obj:IsA("BasePart") and obj.Anchored and
(obj.Name:lower():find("base") or(obj.Parent and obj.Parent.Name:lower():find("base"))) then
 originalTransparency[obj] = obj.LocalTransparencyModifier
 obj.LocalTransparencyModifier = 0.85
 end
 end
 end)
 else
 if getgenv then getgenv().OPTIMIZER_ACTIVE = false end
 if xrayEnabled then
 for part, value in pairs(originalTransparency) do
 if part and part.Parent then part.LocalTransparencyModifier = value end
 end
 originalTransparency = {}
 xrayEnabled = false
 end
 end
 SaveConfig()
end
local moving = false
local loopActive = false
local currentRoute = "A"
local currentWaypoint = 1
local waypointConn = nil
local statusLabel = nil
local PathSpeed = 30
local SPEED_NORMAL_PATH = 30
local rightSpeedZone = {
 minX = math.min(-483.4, -486.5, -486.2, -482.7),
 maxX = math.max(-483.4, -486.5, -486.2, -482.7),
 minZ = math.min(25.3, 25.5, 27.2, 27.1),
 maxZ = math.max(25.3, 25.5, 27.2, 27.1),
}
local leftSpeedZone = nil
local inSpeedZone = false
local function checkSpeedZones()
 if not moving then return end
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart")
 if not hrp then return end
 local wasInZone = inSpeedZone
 local px, pz = hrp.Position.X, hrp.Position.Z
 local inRight = px >= rightSpeedZone.minX and px <= rightSpeedZone.maxX
 and pz >= rightSpeedZone.minZ and pz <= rightSpeedZone.maxZ
 local inLeft = leftSpeedZone ~= nil
 and px >= leftSpeedZone.minX and px <= leftSpeedZone.maxX
 and pz >= leftSpeedZone.minZ and pz <= leftSpeedZone.maxZ
 inSpeedZone = inRight or inLeft
 if inSpeedZone and not wasInZone then
 PathSpeed = 30
 elseif not inSpeedZone and wasInZone then
 PathSpeed = SPEED_NORMAL_PATH
 end
end
local routeA = {
 Vector3.new(-475,-7,96),
 Vector3.new(-484.9,-3.5,96.9),
 Vector3.new(-487,-5,95),
 Vector3.new(-483.6,-3.7,96.4),
 Vector3.new(-473,-7,95),
 Vector3.new(-473,-7,11),
}
local routeB = {
 Vector3.new(-474,-7,23),
 Vector3.new(-484,-5,24),
 Vector3.new(-488,-5,24),
 Vector3.new(-483.7,-3.8,25),
 Vector3.new(-473,-7,25),
 Vector3.new(-474,-7,112),
}
local function findMyPlot()
 local plots = workspace:FindFirstChild("Plots")
 if not plots then return nil end
 for _, plot in ipairs(plots:GetChildren()) do
 for _, d in ipairs(plot:GetDescendants()) do
 if d:IsA("TextLabel") and d.Text and(d.Text:find(player.DisplayName) or d.Text:find(player.Name)) then
 return plot
 end
 end
 end
 return nil
end
local function getEnemyRoute()
 local myPlot = findMyPlot()
 if myPlot then
 local plotPart = myPlot.PrimaryPart or myPlot:FindFirstChildWhichIsA("BasePart")
 if plotPart then
 return plotPart.Position.Z > 60 and "B" or "A"
 end
 end
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart")
 if hrp then
 return hrp.Position.Z > 60 and "B" or "A"
 end
 return "B"
end
local function wpMoveTo(target)
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart")
 local hum = char and char:FindFirstChildOfClass("Humanoid")
 if not hrp or not hum then return 999 end
 local dir = Vector3.new(target.X, hrp.Position.Y, target.Z) - hrp.Position
 local dist = dir.Magnitude
 if dist > 0.01 then
 hum:Move(dir.Unit, false)
 hrp.AssemblyLinearVelocity = Vector3.new(
 dir.Unit.X * PathSpeed,
 hrp.AssemblyLinearVelocity.Y,
 dir.Unit.Z * PathSpeed
)
 end
 return dist
end
local function wpStopMoving()
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart")
 local hum = char and char:FindFirstChildOfClass("Humanoid")
 if hum then hum:Move(Vector3.zero, false) end
 if hrp then hrp.AssemblyLinearVelocity = Vector3.new(0, hrp.AssemblyLinearVelocity.Y, 0) end
end
local MOVE_KEYS = {
 [Enum.KeyCode.W]=true,[Enum.KeyCode.A]=true,
 [Enum.KeyCode.S]=true,[Enum.KeyCode.D]=true,
 [Enum.KeyCode.Up]=true,[Enum.KeyCode.Down]=true,
 [Enum.KeyCode.Left]=true,[Enum.KeyCode.Right]=true,
}
local function playerIsMoving()
 for key in pairs(MOVE_KEYS) do
 if UserInputService:IsKeyDown(key) then return true end
 end
 local char = player.Character
 local hum = char and char:FindFirstChildOfClass("Humanoid")
 if hum and hum.MoveDirection.Magnitude > 0.3 then return true end
 return false
end
local waypoints = routeA
local function startWaypointLoop()
 if waypointConn then waypointConn:Disconnect() end
 waypointConn = RunService.Heartbeat:Connect(function()
 if not moving then return end
 checkSpeedZones()
 local wp = waypoints[currentWaypoint]; if not wp then return end
 if playerIsMoving() then return end
 local dist = wpMoveTo(wp)
 if dist < 5 then
 if currentWaypoint == #waypoints then
 if loopActive then
 if statusLabel then statusLabel.Text = "Trocando rota..." end
 wpStopMoving(); task.wait(0.3)
 currentRoute = currentRoute == "A" and "B" or "A"
 waypoints = currentRoute == "A" and routeA or routeB
 currentWaypoint = 1
 if statusLabel then statusLabel.Text = "Loop | " ..(currentRoute == "A" and "LEFT" or "RIGHT") end
 end
 return
 end
 currentWaypoint = currentWaypoint + 1
 if statusLabel then statusLabel.Text = "WP:" .. currentWaypoint .. " | " .. currentRoute end
 end
 end)
end
local function stopAutoPlay()
 if waypointConn then waypointConn:Disconnect(); waypointConn = nil end
 moving = false; loopActive = false
 task.spawn(function()
 for _ = 1, 5 do
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart")
 local hum = char and char:FindFirstChildOfClass("Humanoid")
 if hum then hum:Move(Vector3.zero, false) end
 if hrp then hrp.AssemblyLinearVelocity = Vector3.new(0, hrp.AssemblyLinearVelocity.Y, 0) end
 task.wait()
 end
 end)
 if statusLabel then statusLabel.Text = "" end
end
local function startAutoPlay()
 local char = player.Character
 local root = char and char:FindFirstChild("HumanoidRootPart")
 if not root then return end
 local route = getEnemyRoute()
 moving = true; loopActive = true; currentRoute = route
 waypoints = route == "A" and routeA or routeB; currentWaypoint = 1
 if statusLabel then
 statusLabel.Text = "Indo base | " ..(route == "A" and "LEFT" or "RIGHT")
 end
 startWaypointLoop()
end
local rightCoords = { Vector3.new(-464.46,-5.85,23.38), Vector3.new(-486.15,-3.50,23.85) }
local leftCoords = { Vector3.new(-469.95,-5.85,90.99), Vector3.new(-485.91,-3.55,96.77) }
local function tpToEnemyBase()
 local char = player.Character
 local hrp = char and char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
 local enemyRoute = getEnemyRoute()
 local coords = enemyRoute == "B" and rightCoords or leftCoords
 hrp.CFrame = CFrame.new(coords[1])
 task.wait(0.1)
 hrp.CFrame = CFrame.new(coords[2])
end
local AutoTpOnHit = {
 Enabled = false,
 Cooldown = false,
 CooldownTime = 1.5,
 connection = nil,
}
local function disconnectAutoTp()
 if AutoTpOnHit.connection then
 AutoTpOnHit.connection:Disconnect()
 AutoTpOnHit.connection = nil
 end
end
local function setupAutoTpOnHit()
 disconnectAutoTp()
 if not AutoTpOnHit.Enabled then return end
 AutoTpOnHit.connection = player:GetAttributeChangedSignal("RagdollEndTime"):Connect(function()
 if not AutoTpOnHit.Enabled then return end
 if AutoTpOnHit.Cooldown then return end
 local endTime = player:GetAttribute("RagdollEndTime")
 local now = workspace:GetServerTimeNow()
 if endTime and(endTime - now) > 0 then
 AutoTpOnHit.Cooldown = true
 local char = player.Character
 local hum = char and char:FindFirstChildOfClass("Humanoid")
 if hum then
 pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
 end
 task.spawn(tpToEnemyBase)
 if statusLabel then
 local prev = statusLabel.Text
 statusLabel.Text = "TP ON HIT!"
 task.wait(AutoTpOnHit.CooldownTime)
 statusLabel.Text = prev
 end
 AutoTpOnHit.Cooldown = false
 end
 end)
end
player.CharacterAdded:Connect(function()
 task.wait(0.5)
 if AutoTpOnHit.Enabled then setupAutoTpOnHit() end
 if moving then
 task.wait(1)
 startWaypointLoop()
 end
end)
local TweenService2 = game:GetService("TweenService")
local UIS2 = game:GetService("UserInputService")
local RS2 = game:GetService("RunService")
local CA = Color3.new(0, 0.784, 1)
local CAD = Color3.new(0, 0.627, 0.863)
local CF = Color3.new(0, 0.706, 1)
local CBP = Color3.new(0.039, 0.047, 0.071)
local CBR = Color3.new(0.047, 0.055, 0.078)
local CBT = Color3.new(0.137, 0.157, 0.196)
local CBK = Color3.new(0.706, 0.745, 0.784)
local CT = Color3.new(0.863, 0.902, 0.961)
local CD = Color3.new(0.314, 0.471, 0.627)
local CDIV = Color3.new(0, 0.549, 0.784)
local function SetOn(knob, track)
 TweenService2:Create(knob, TweenInfo.new(0.18), {Position=UDim2.new(1,-18,0,2), BackgroundColor3=CA}):Play()
 TweenService2:Create(track, TweenInfo.new(0.18), {BackgroundColor3=Color3.new(0,0.25,0.45)}):Play()
end
local function SetOff(knob, track)
 TweenService2:Create(knob, TweenInfo.new(0.18), {Position=UDim2.new(0,2,0,2), BackgroundColor3=CBK}):Play()
 TweenService2:Create(track, TweenInfo.new(0.18), {BackgroundColor3=CBT}):Play()
end
local _pGui = player:FindFirstChild("PlayerGui") or player:WaitForChild("PlayerGui", 10)
local HubGui = Instance.new("ScreenGui")
HubGui.Name = "LacerdaHubLemon"
HubGui.ResetOnSpawn = false
HubGui.IgnoreGuiInset = true
HubGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
HubGui.Parent = _pGui
local TogBtn = Instance.new("TextButton", HubGui)
TogBtn.Text = "LH"
TogBtn.Font = Enum.Font.GothamBold; TogBtn.TextSize = 14
TogBtn.TextColor3 = CA; TogBtn.BackgroundColor3 = CBR
TogBtn.Size = UDim2.new(0,44,0,44); TogBtn.Position = UDim2.new(0,18,0.3,0)
TogBtn.ZIndex = 999; TogBtn.BorderSizePixel = 0
Instance.new("UICorner", TogBtn).CornerRadius = UDim.new(1,0)
local tgS = Instance.new("UIStroke", TogBtn); tgS.Color = CAD; tgS.Thickness = 1.5
task.spawn(function()
 while true do
 TweenService2:Create(TogBtn, TweenInfo.new(0.8,Enum.EasingStyle.Quad,Enum.EasingDirection.InOut),{BackgroundTransparency=0.2}):Play()
 task.wait(0.8)
 TweenService2:Create(TogBtn, TweenInfo.new(0.8,Enum.EasingStyle.Quad,Enum.EasingDirection.InOut),{BackgroundTransparency=0}):Play()
 task.wait(0.8)
 end
end)
local Main = Instance.new("Frame", HubGui)
Main.Name = "Main"; Main.BackgroundColor3 = CBP; Main.BorderSizePixel = 0
Main.Size = UDim2.new(0,360,0,580)
Main.AnchorPoint = Vector2.new(0,0)
Main.Position = UDim2.new(0.5,-180,0.5,-290)
Main.Visible = true
Instance.new("UICorner", Main).CornerRadius = UDim.new(0,14)
local BStroke = Instance.new("UIStroke", Main)
BStroke.Thickness = 2; BStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
local BGrad = Instance.new("UIGradient", BStroke)
BGrad.Color = ColorSequence.new({
 ColorSequenceKeypoint.new(0, Color3.new(0,0.784,1)),
 ColorSequenceKeypoint.new(0.5, Color3.new(0,0.5,1)),
 ColorSequenceKeypoint.new(1, Color3.new(0,0.784,1)),
})
BGrad.Rotation = 0
RS2.RenderStepped:Connect(function() BGrad.Rotation =(BGrad.Rotation + 1) % 360 end)
local TitleBar = Instance.new("Frame", Main)
TitleBar.BackgroundTransparency = 1; TitleBar.Size = UDim2.new(1,0,0,52); TitleBar.ZIndex = 5
local TitleLbl = Instance.new("TextLabel", TitleBar)
TitleLbl.Text = "LACERDA HUB"; TitleLbl.Font = Enum.Font.GothamBlack; TitleLbl.TextSize = 17
TitleLbl.TextColor3 = CA; TitleLbl.BackgroundTransparency = 1
TitleLbl.Size = UDim2.new(1,0,0,26); TitleLbl.Position = UDim2.new(0,0,0,6)
TitleLbl.TextXAlignment = Enum.TextXAlignment.Center; TitleLbl.ZIndex = 6
local DiscBtn = Instance.new("TextButton", TitleBar)
DiscBtn.Text = "Discord: discord.gg/xkZh24RHYN"; DiscBtn.Font = Enum.Font.GothamMedium; DiscBtn.TextSize = 9
DiscBtn.TextColor3 = Color3.new(0.314,0.627,0.784); DiscBtn.BackgroundTransparency = 1
DiscBtn.Size = UDim2.new(1,0,0,14); DiscBtn.Position = UDim2.new(0,0,0,34)
DiscBtn.TextXAlignment = Enum.TextXAlignment.Center; DiscBtn.AutoButtonColor = false; DiscBtn.ZIndex = 6
DiscBtn.MouseButton1Click:Connect(function()
 pcall(function()
 if setclipboard then
 setclipboard("https://discord.gg/xkZh24RHYN")
 local o = DiscBtn.Text; DiscBtn.Text = "LINK COPIADO!"; task.wait(1.5); DiscBtn.Text = o
 end
 end)
end)
local CloseBtn = Instance.new("TextButton", TitleBar)
CloseBtn.Text = "X"; CloseBtn.TextSize = 15; CloseBtn.TextColor3 = Color3.new(1,0.314,0.314)
CloseBtn.BackgroundTransparency = 1; CloseBtn.Size = UDim2.new(0,44,0,44)
CloseBtn.Position = UDim2.new(1,-44,0,0); CloseBtn.ZIndex = 7
local TDiv = Instance.new("Frame", Main)
TDiv.BackgroundColor3 = CDIV; TDiv.BackgroundTransparency = 0.6
TDiv.Size = UDim2.new(0.92,0,0,1); TDiv.Position = UDim2.new(0.04,0,0,52); TDiv.BorderSizePixel = 0
local DragH = Instance.new("Frame", Main)
DragH.BackgroundTransparency = 1; DragH.Size = UDim2.new(1,0,0,52); DragH.ZIndex = 5
local Scroll = Instance.new("ScrollingFrame", Main)
Scroll.BackgroundTransparency = 1; Scroll.BorderSizePixel = 0
Scroll.Size = UDim2.new(1,-16,1,-62); Scroll.Position = UDim2.new(0,8,0,58)
Scroll.CanvasSize = UDim2.new(0,0,0,0); Scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Scroll.ScrollBarThickness = 3; Scroll.ScrollBarImageColor3 = CF; Scroll.ZIndex = 4
local SLay = Instance.new("UIListLayout", Scroll)
SLay.Padding = UDim.new(0,4); SLay.SortOrder = Enum.SortOrder.LayoutOrder
statusLabel = Instance.new("TextLabel", Main)
statusLabel.Size = UDim2.new(0,1,0,1); statusLabel.Position = UDim2.new(0,-10,0,-10)
statusLabel.BackgroundTransparency = 1; statusLabel.TextTransparency = 1
statusLabel.Text = ""; statusLabel.ZIndex = 0
local function Sep(order)
 local f = Instance.new("Frame", Scroll)
 f.Size = UDim2.new(0.92,0,0,1); f.BackgroundColor3 = CDIV
 f.BackgroundTransparency = 0.7; f.BorderSizePixel = 0; f.LayoutOrder = order
end
local function Sec(txt, order)
 local l = Instance.new("TextLabel", Scroll)
 l.Size = UDim2.new(1,0,0,18); l.BackgroundTransparency = 1
 l.Text = " " .. txt; l.Font = Enum.Font.GothamBold; l.TextSize = 10
 l.TextColor3 = CA; l.TextXAlignment = Enum.TextXAlignment.Left
 l.LayoutOrder = order; l.ZIndex = 4
end
local function Tog(lbl, sub, order)
 local Row = Instance.new("Frame", Scroll)
 Row.Size = UDim2.new(1,0,0,38); Row.BackgroundTransparency = 1
 Row.LayoutOrder = order; Row.ZIndex = 4
 local L = Instance.new("TextLabel", Row)
 L.Text = lbl; L.TextSize = 13; L.Font = Enum.Font.GothamBold
 L.TextColor3 = CT; L.BackgroundTransparency = 1
 L.Size = UDim2.new(1,-64,0,20); L.Position = UDim2.new(0,10,0,4)
 L.TextXAlignment = Enum.TextXAlignment.Left; L.ZIndex = 5
 if sub ~= "" then
 local S = Instance.new("TextLabel", Row)
 S.Text = sub; S.TextSize = 9; S.Font = Enum.Font.Gotham
 S.TextColor3 = CD; S.BackgroundTransparency = 1
 S.Size = UDim2.new(1,-64,0,12); S.Position = UDim2.new(0,10,0,22)
 S.TextXAlignment = Enum.TextXAlignment.Left; S.ZIndex = 5
 end
 local Tr = Instance.new("Frame", Row)
 Tr.Size = UDim2.new(0,38,0,20); Tr.Position = UDim2.new(1,-46,0.5,-10)
 Tr.BackgroundColor3 = CBT; Tr.BorderSizePixel = 0
 Instance.new("UICorner", Tr).CornerRadius = UDim.new(1,0)
 local Kn = Instance.new("Frame", Tr)
 Kn.Size = UDim2.new(0,16,0,16); Kn.Position = UDim2.new(0,2,0,2)
 Kn.BackgroundColor3 = CBK; Kn.BorderSizePixel = 0; Kn.ZIndex = 6
 Instance.new("UICorner", Kn).CornerRadius = UDim.new(1,0)
 local Btn = Instance.new("TextButton", Row)
 Btn.Text = ""; Btn.Size = UDim2.new(1,0,1,0)
 Btn.BackgroundTransparency = 1; Btn.ZIndex = 7
 return Row, Btn, Kn, Tr, L
end
local function Sld(lbl, mn, mx, init, order, onChange)
 local Row = Instance.new("Frame", Scroll)
 Row.Size = UDim2.new(1,0,0,44); Row.BackgroundTransparency = 1
 Row.LayoutOrder = order; Row.ZIndex = 4
 local LT = Instance.new("TextLabel", Row)
 LT.Text = lbl; LT.TextColor3 = CD; LT.Font = Enum.Font.GothamBold; LT.TextSize = 11
 LT.BackgroundTransparency = 1; LT.Size = UDim2.new(1,-60,0,16)
 LT.Position = UDim2.new(0,10,0,2); LT.TextXAlignment = Enum.TextXAlignment.Left; LT.ZIndex = 4
 local VL = Instance.new("TextLabel", Row)
 VL.Text = tostring(init); VL.TextColor3 = CA
 VL.Font = Enum.Font.GothamBold; VL.TextSize = 11; VL.BackgroundTransparency = 1
 VL.Size = UDim2.new(0,50,0,16); VL.Position = UDim2.new(1,-58,0,2)
 VL.TextXAlignment = Enum.TextXAlignment.Right; VL.ZIndex = 4
 local TB = Instance.new("Frame", Row)
 TB.Size = UDim2.new(1,-20,0,6); TB.Position = UDim2.new(0,10,0,26)
 TB.BackgroundColor3 = Color3.new(0.1,0.1,0.15); TB.BorderSizePixel = 0; TB.ZIndex = 4
 Instance.new("UICorner", TB).CornerRadius = UDim.new(1,0)
 local Fl = Instance.new("Frame", TB)
 Fl.Size = UDim2.new((init-mn)/(mx-mn),0,1,0)
 Fl.BackgroundColor3 = CF; Fl.BorderSizePixel = 0; Fl.ZIndex = 5
 Instance.new("UICorner", Fl).CornerRadius = UDim.new(1,0)
 local Th = Instance.new("Frame", TB)
 Th.Size = UDim2.new(0,14,0,14); Th.Position = UDim2.new((init-mn)/(mx-mn),0,0.5,-7)
 Th.BackgroundColor3 = CA; Th.BorderSizePixel = 0; Th.ZIndex = 6
 Instance.new("UICorner", Th).CornerRadius = UDim.new(1,0)
 local drag = false
 local function setV(ix)
 local r = math.clamp((ix - TB.AbsolutePosition.X) / TB.AbsoluteSize.X, 0, 1)
 local v = math.floor(mn +(mx - mn) * r)
 Fl.Size = UDim2.new(r,0,1,0); Th.Position = UDim2.new(r,0,0.5,-7)
 VL.Text = tostring(v); onChange(v)
 end
 Th.InputBegan:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true end
 end)
 TB.InputBegan:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true; setV(i.Position.X) end
 end)
 UIS2.InputEnded:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end
 end)
 UIS2.InputChanged:Connect(function(i)
 if drag and(i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then setV(i.Position.X) end
 end)
 return Row, VL
end
local function BindBtn(row, file)
 local b = Instance.new("TextButton", row)
 b.Size = UDim2.new(0,42,0,22); b.Position = UDim2.new(1,-94,0.5,-11)
 b.BackgroundColor3 = Color3.fromRGB(18,18,30)
 b.Text = "BIND"; b.TextColor3 = Color3.fromRGB(255,150,0)
 b.Font = Enum.Font.GothamBold; b.TextSize = 8
 b.AutoButtonColor = false; b.BorderSizePixel = 0; b.ZIndex = 9
 Instance.new("UICorner", b).CornerRadius = UDim.new(0,5)
 Instance.new("UIStroke", b).Color = Color3.fromRGB(80,40,0)
 local key = nil; local binding = false
 pcall(function()
 if readfile then
 local s = readfile(file)
 if s and s ~= "" and s ~= "NONE" then key = s; b.Text = s end
 end
 end)
 b.MouseButton1Click:Connect(function()
 binding = true; b.Text = "..."; b.TextColor3 = Color3.fromRGB(255,255,80)
 end)
 return b, function() return key end, function() return binding end,
 function(v) binding = v end, function(v) key = v end
end
local fpsRow = Instance.new("Frame", Scroll)
fpsRow.Size = UDim2.new(1,0,0,22); fpsRow.BackgroundTransparency = 1; fpsRow.LayoutOrder = 0
local fpsLbl = Instance.new("TextLabel", fpsRow)
fpsLbl.Size = UDim2.new(0.5,-4,1,0); fpsLbl.Position = UDim2.new(0,8,0,0)
fpsLbl.BackgroundTransparency = 1; fpsLbl.Text = "FPS: --"
fpsLbl.Font = Enum.Font.GothamBold; fpsLbl.TextSize = 10
fpsLbl.TextColor3 = CT; fpsLbl.TextXAlignment = Enum.TextXAlignment.Left
local pingLbl = Instance.new("TextLabel", fpsRow)
pingLbl.Size = UDim2.new(0.5,-8,1,0); pingLbl.Position = UDim2.new(0.5,4,0,0)
pingLbl.BackgroundTransparency = 1; pingLbl.Text = "PING: --"
pingLbl.Font = Enum.Font.GothamBold; pingLbl.TextSize = 10
pingLbl.TextColor3 = CT; pingLbl.TextXAlignment = Enum.TextXAlignment.Right
Sep(1)
Sec("VELOCIDADE", 2)
Sld("Normal Speed", 10, 150, Config.Speed55Value, 3, function(v)
 Config.Speed55Value = v; Config.SPEED_NORMAL = v; SaveConfig()
end)
Sld("Steal Speed", 10, 100, Config.Speed30Value, 4, function(v)
 Config.Speed30Value = v; Config.SPEED_STEAL = v; SaveConfig()
end)
local _, spBtn, spKn, spTr = Tog("Speed Auto", "Velocidade automatica por zona", 5)
if Config.SpeedAutoActive then SetOn(spKn, spTr) end
spBtn.MouseButton1Click:Connect(function()
 Config.SpeedAutoActive = not Config.SpeedAutoActive
 SetSpeedAutoEnabled(Config.SpeedAutoActive)
 if Config.SpeedAutoActive then SetOn(spKn, spTr) else SetOff(spKn, spTr) end
end)
Sep(6)
Sec("INF JUMP / GALAXY", 7)
local _, ijBtn, ijKn, ijTr = Tog("Inf Jump", "Reduz gravidade + mini-hops", 8)
if Config.GalaxyEnabled then SetOn(ijKn, ijTr) end
ijBtn.MouseButton1Click:Connect(function()
 Config.GalaxyEnabled = not Config.GalaxyEnabled
 ToggleGalaxy(Config.GalaxyEnabled)
 if Config.GalaxyEnabled then SetOn(ijKn, ijTr) else SetOff(ijKn, ijTr) end
end)
Sld("Gravity %", 10, 100, Config.GalaxyGravityPercent, 9, function(v) SetGalaxyGravity(v) end)
Sld("Jump Power", 10, 80, Config.HopPower, 10, function(v) Config.HopPower = v; SaveConfig() end)
Sep(11)
Sec("AUTO-PLAY", 12)
local apRow, apBtn, apKn, apTr, apLbl = Tog("Auto Play", "Percorre waypoints automaticamente", 13)
apLbl.Size = UDim2.new(1,-110,0,20)
local apBB, apGetKey, apGetBind, apSetBind, apSetKey = BindBtn(apRow, "LacerdaHub_AutoPlayKey.txt")
apBtn.MouseButton1Click:Connect(function()
 if moving then stopAutoPlay(); SetOff(apKn, apTr)
 else startAutoPlay(); SetOn(apKn, apTr) end
end)
Sep(14)
Sec("TELEPORTE", 15)
local _, atpBtn, atpKn, atpTr = Tog("Auto TP on Hit", "TP automatico ao tomar hit", 16)
if Config.AutoTpOnHitEnabled then SetOn(atpKn, atpTr) end
atpBtn.MouseButton1Click:Connect(function()
 AutoTpOnHit.Enabled = not AutoTpOnHit.Enabled
 Config.AutoTpOnHitEnabled = AutoTpOnHit.Enabled
 if AutoTpOnHit.Enabled then SetOn(atpKn, atpTr); setupAutoTpOnHit()
 else SetOff(atpKn, atpTr); disconnectAutoTp() end
 SaveConfig()
end)
Sep(17)
Sec("AUTO GRAB", 18)
local _, agbBtn, agbKn, agbTr = Tog("Auto Grab", "Rouba brainrots automaticamente", 19)
if Config.AutoGrabEnabled then SetOn(agbKn, agbTr) end
agbBtn.MouseButton1Click:Connect(function()
 Config.AutoGrabEnabled = not Config.AutoGrabEnabled
 AutoGrabModule.Toggle(Config.AutoGrabEnabled)
 if Config.AutoGrabEnabled then SetOn(agbKn, agbTr) else SetOff(agbKn, agbTr) end
end)
Sep(20)
Sec("COMBATE", 21)
local _, arBtn, arKn, arTr = Tog("Anti Ragdoll", "Evita ser jogado", 22)
if Config.AntiRagdollEnabled then SetOn(arKn, arTr) end
arBtn.MouseButton1Click:Connect(function()
 Config.AntiRagdollEnabled = not Config.AntiRagdollEnabled
 toggleAntiRagdoll(Config.AntiRagdollEnabled)
 if Config.AntiRagdollEnabled then SetOn(arKn, arTr) else SetOff(arKn, arTr) end
end)
local abRow, abBtn, abKn, abTr, abLbl = Tog("Auto Bat", "Ataca com Bat automaticamente", 23)
abLbl.Size = UDim2.new(1,-110,0,20)
local abBB, abGetKey, abGetBind, abSetBind, abSetKey = BindBtn(abRow, "LacerdaHub_AutoBatKey.txt")
if Config.AutoBatEnabled then SetOn(abKn, abTr) end
abBtn.MouseButton1Click:Connect(function()
 Config.AutoBatEnabled = not Config.AutoBatEnabled
 AutoBatModule.Toggle(Config.AutoBatEnabled)
 if Config.AutoBatEnabled then SetOn(abKn, abTr) else SetOff(abKn, abTr) end
end)
local tkRow, tkBtn, tkKn, tkTr, tkLbl = Tog("Tracker Player", "Segue o inimigo mais proximo", 24)
tkLbl.Size = UDim2.new(1,-110,0,20)
local tkBB, tkGetKey, tkGetBind, tkSetBind, tkSetKey = BindBtn(tkRow, "LacerdaHub_TrackerKey.txt")
if Config.TrackerPlayerEnabled then SetOn(tkKn, tkTr) end
tkBtn.MouseButton1Click:Connect(function()
 Config.TrackerPlayerEnabled = not Config.TrackerPlayerEnabled
 toggleTrackerPlayer(Config.TrackerPlayerEnabled)
 if Config.TrackerPlayerEnabled then SetOn(tkKn, tkTr) else SetOff(tkKn, tkTr) end
end)
Sep(25)
Sec("VISUAL / MISC", 26)
local _, naBtn, naKn, naTr = Tog("No Anims", "Remove animacoes do personagem", 27)
if Config.NoAnimsEnabled then SetOn(naKn, naTr) end
naBtn.MouseButton1Click:Connect(function()
 Config.NoAnimsEnabled = not Config.NoAnimsEnabled
 ToggleNoAnims(Config.NoAnimsEnabled)
 if Config.NoAnimsEnabled then SetOn(naKn, naTr) else SetOff(naKn, naTr) end
end)
local _, oxBtn, oxKn, oxTr = Tog("Optimizer + Xray", "Melhora FPS e ve as bases", 28)
if Config.OptimizerXrayEnabled then SetOn(oxKn, oxTr) end
oxBtn.MouseButton1Click:Connect(function()
 Config.OptimizerXrayEnabled = not Config.OptimizerXrayEnabled
 ToggleOptimizerXray(Config.OptimizerXrayEnabled)
 if Config.OptimizerXrayEnabled then SetOn(oxKn, oxTr) else SetOff(oxKn, oxTr) end
end)
Sep(29)
local svBtn = Instance.new("TextButton", Scroll)
svBtn.Text = "SAVE CONFIG"; svBtn.TextSize = 11; svBtn.Font = Enum.Font.GothamBold
svBtn.TextColor3 = Color3.fromRGB(0,0,0); svBtn.BackgroundColor3 = CF
svBtn.Size = UDim2.new(1,0,0,36); svBtn.LayoutOrder = 30
svBtn.ZIndex = 5; svBtn.BorderSizePixel = 0; svBtn.AutoButtonColor = false
Instance.new("UICorner", svBtn).CornerRadius = UDim.new(0,8)
svBtn.MouseButton1Click:Connect(function()
 SaveConfig(); local o = svBtn.Text; svBtn.Text = "Salvo!"; task.wait(1.5); svBtn.Text = o
end)
Sep(31)
local agGui = Instance.new("ScreenGui")
agGui.Name = "AutoStealProgressUI_" .. player.UserId
agGui.ResetOnSpawn = false; agGui.IgnoreGuiInset = true
agGui.Parent = player:WaitForChild("PlayerGui")
local agFr = Instance.new("Frame", agGui)
agFr.Size = UDim2.new(0,280,0,56); agFr.Position = UDim2.new(0.5,-140,0,20)
agFr.BackgroundColor3 = Color3.fromRGB(20,20,28); agFr.BorderSizePixel = 0; agFr.Visible = false
Instance.new("UICorner", agFr).CornerRadius = UDim.new(0,10)
local agStr = Instance.new("UIStroke", agFr); agStr.Color = CA; agStr.Thickness = 2
local agTit = Instance.new("TextLabel", agFr)
agTit.Size = UDim2.new(1,-16,0,18); agTit.Position = UDim2.new(0,8,0,4)
agTit.BackgroundTransparency = 1; agTit.Text = "Auto Grab"
agTit.TextColor3 = CA; agTit.TextSize = 12; agTit.Font = Enum.Font.GothamBlack
agTit.TextXAlignment = Enum.TextXAlignment.Left
local agNm = Instance.new("TextLabel", agFr)
agNm.Size = UDim2.new(1,-16,0,14); agNm.Position = UDim2.new(0,8,0,20)
agNm.BackgroundTransparency = 1; agNm.Text = "Procurando brainrot..."
agNm.TextColor3 = Color3.fromRGB(220,220,220); agNm.TextSize = 10; agNm.Font = Enum.Font.GothamBold
agNm.TextXAlignment = Enum.TextXAlignment.Left; agNm.TextTruncate = Enum.TextTruncate.AtEnd
local agBBg = Instance.new("Frame", agFr)
agBBg.Size = UDim2.new(1,-16,0,7); agBBg.Position = UDim2.new(0,8,1,-13)
agBBg.BackgroundColor3 = Color3.fromRGB(35,35,45); agBBg.BorderSizePixel = 0
Instance.new("UICorner", agBBg).CornerRadius = UDim.new(1,0)
local agBFl = Instance.new("Frame", agBBg)
agBFl.Size = UDim2.new(0,0,1,0); agBFl.BackgroundColor3 = CF; agBFl.BorderSizePixel = 0
Instance.new("UICorner", agBFl).CornerRadius = UDim.new(1,0)
local fpsBuf = {}
task.spawn(function()
 while true do
 local t0 = tick(); RS2.RenderStepped:Wait()
 table.insert(fpsBuf, 1/math.max(tick()-t0,0.001))
 if #fpsBuf > 20 then table.remove(fpsBuf,1) end
 local s = 0; for _,v in ipairs(fpsBuf) do s = s + v end
 local fps = math.floor(s/#fpsBuf)
 local ping = 0
 pcall(function()
 ping = math.floor(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue())
 end)
 fpsLbl.Text = "FPS: " .. fps
 fpsLbl.TextColor3 = fps>=50 and CT or fps>=30 and Color3.fromRGB(255,200,80) or Color3.fromRGB(255,80,80)
 pingLbl.Text = "PING: " .. ping
 pingLbl.TextColor3 = ping<=80 and CT or ping<=150 and Color3.fromRGB(255,200,80) or Color3.fromRGB(255,80,80)
 task.wait(0.5)
 end
end)
local agLast = false
RS2.RenderStepped:Connect(function()
 local cur = _G[AG_KEY] == true
 if cur ~= agLast then agLast = cur; agFr.Visible = cur end
 if not cur then return end
 agNm.Text = AutoGrabModule.CurrentBrainrot and AutoGrabModule.CurrentBrainrot.Info.DisplayName or "Procurando brainrot..."
 if AutoGrabModule.IsStealingInProgress then
 agBFl.Size = UDim2.new(math.clamp((tick()-AutoGrabModule.StealCycleStart)/AutoGrabModule.StealCycleDuration,0,1),0,1,0)
 else
 agBFl.Size = UDim2.new(0,0,1,0)
 end
end)
do
 local drg, ds, sa
 DragH.InputBegan:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
 drg=true; ds=Vector2.new(i.Position.X,i.Position.Y); sa=Main.AbsolutePosition
 end
 end)
 DragH.InputEnded:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drg=false end
 end)
 UIS2.InputChanged:Connect(function(i)
 if drg and(i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
 local d = Vector2.new(i.Position.X,i.Position.Y) - ds
 local vp = workspace.CurrentCamera.ViewportSize
 local nx = math.clamp(sa.X+d.X, 0, vp.X-Main.AbsoluteSize.X)
 local ny = math.clamp(sa.Y+d.Y, 0, vp.Y-Main.AbsoluteSize.Y)
 Main.Position = UDim2.new(0,nx,0,ny); Main.AnchorPoint = Vector2.new(0,0) end
 end)
end
local hubOpen = true
TogBtn.MouseButton1Click:Connect(function()
 hubOpen = not hubOpen
 if hubOpen then
 Main.AnchorPoint = Vector2.new(0,0); Main.Visible = true
 TweenService2:Create(Main, TweenInfo.new(0.25,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),
 {Position=UDim2.new(0.5,-180,0.5,-290)}):Play()
 else
 TweenService2:Create(Main, TweenInfo.new(0.2,Enum.EasingStyle.Quart,Enum.EasingDirection.In),
 {Position=UDim2.new(0.5,-180,1.5,0)}):Play()
 task.delay(0.25, function() Main.Visible=false end)
 end
end)
CloseBtn.MouseButton1Click:Connect(function()
 hubOpen = false
 TweenService2:Create(Main, TweenInfo.new(0.2,Enum.EasingStyle.Quart,Enum.EasingDirection.In),
 {Position=UDim2.new(0.5,-180,1.5,0)}):Play()
 task.delay(0.25, function() Main.Visible=false end)
end)
UIS2.InputBegan:Connect(function(input, gp)
 local apKey = apGetKey(); local apBind = apGetBind()
 local abKey = abGetKey(); local abBind = abGetBind()
 local tkKey = tkGetKey(); local tkBind = tkGetBind()
 if apBind and not gp then
 if input.KeyCode == Enum.KeyCode.Backspace then
 apSetKey(nil); apBB.Text = "BIND"; apBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_AutoPlayKey.txt","NONE") end end)
 elseif input.UserInputType == Enum.UserInputType.Keyboard then
 local k = input.KeyCode.Name; apSetKey(k); apBB.Text = k; apBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_AutoPlayKey.txt", k) end end)
 end
 apSetBind(false); return
 end
 if abBind and not gp then
 if input.KeyCode == Enum.KeyCode.Backspace then
 abSetKey(nil); abBB.Text = "BIND"; abBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_AutoBatKey.txt","NONE") end end)
 elseif input.UserInputType == Enum.UserInputType.Keyboard then
 local k = input.KeyCode.Name; abSetKey(k); abBB.Text = k; abBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_AutoBatKey.txt", k) end end)
 end
 abSetBind(false); return
 end
 if tkBind and not gp then
 if input.KeyCode == Enum.KeyCode.Backspace then
 tkSetKey(nil); tkBB.Text = "BIND"; tkBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_TrackerKey.txt","NONE") end end)
 elseif input.UserInputType == Enum.UserInputType.Keyboard then
 local k = input.KeyCode.Name; tkSetKey(k); tkBB.Text = k; tkBB.TextColor3 = Color3.fromRGB(255,150,0)
 pcall(function() if writefile then writefile("LacerdaHub_TrackerKey.txt", k) end end)
 end
 tkSetBind(false); return
 end
 if gp then return end
 if apKey and apKey ~= "NONE" and input.KeyCode.Name == apKey then
 if moving then stopAutoPlay(); SetOff(apKn, apTr)
 else startAutoPlay(); SetOn(apKn, apTr) end
 end
 if abKey and abKey ~= "NONE" and input.KeyCode.Name == abKey then
 Config.AutoBatEnabled = not Config.AutoBatEnabled
 AutoBatModule.Toggle(Config.AutoBatEnabled)
 if Config.AutoBatEnabled then SetOn(abKn, abTr) else SetOff(abKn, abTr) end
 end
 if tkKey and tkKey ~= "NONE" and input.KeyCode.Name == tkKey then
 Config.TrackerPlayerEnabled = not Config.TrackerPlayerEnabled
 toggleTrackerPlayer(Config.TrackerPlayerEnabled)
 if Config.TrackerPlayerEnabled then SetOn(tkKn, tkTr) else SetOff(tkKn, tkTr) end
 end
end)
print("LACERDA HUB V3.3 CARREGADO!")
