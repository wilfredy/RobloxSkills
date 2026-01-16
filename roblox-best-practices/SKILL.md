---
name: Roblox Best Practices
description: Comprehensive performance optimization and best practices guide for Roblox Luau development, designed for AI agents and LLMs.
---

# Roblox Best Practices

**Version 0.1.0**  
January 2026

> **Note:**  
> This document is mainly for agents and LLMs to follow when maintaining,  
> generating, or refactoring Roblox Luau codebases. Humans  
> may also find it useful, but guidance here is optimized for automation  
> and consistency by AI-assisted workflows.

---

## Abstract
Comprehensive performance optimization guide for Roblox game development using Luau, designed for AI agents and LLMs. Contains 40+ rules across 8 categories, prioritized by impact from critical (eliminating network overhead, memory management) to incremental (advanced patterns). Each rule includes detailed explanations, real-world examples comparing incorrect vs. correct implementations, and specific impact metrics to guide automated refactoring and code generation.

---

## Table of Contents
1. [Network Optimization](#1-network-optimization) — **CRITICAL**
   - 1.1 [Minimize RemoteEvent Calls](#11-minimize-remoteevent-calls)
   - 1.2 [Batch Data in Remote Calls](#12-batch-data-in-remote-calls)
   - 1.3 [Use UnreliableRemoteEvent for Non-Critical Data](#13-use-unreliableremoteevent-for-non-critical-data)
   - 1.4 [Debounce Rapid Remote Calls](#14-debounce-rapid-remote-calls)
   - 1.5 [Compress Large Data Payloads](#15-compress-large-data-payloads)
2. [Memory Management](#2-memory-management) — **CRITICAL**
   - 2.1 [Clean Up Connections on Destroy](#21-clean-up-connections-on-destroy)
   - 2.2 [Use Object Pooling for Frequent Spawning](#22-use-object-pooling-for-frequent-spawning)
   - 2.3 [Avoid Storing References to Destroyed Instances](#23-avoid-storing-references-to-destroyed-instances)
   - 2.4 [Use Weak Tables for Caches](#24-use-weak-tables-for-caches)
   - 2.5 [Profile Memory with Developer Console](#25-profile-memory-with-developer-console)
3. [Rendering Performance](#3-rendering-performance) — **HIGH**
   - 3.1 [Use StreamingEnabled](#31-use-streamingenabled)
   - 3.2 [Set Appropriate ModelStreamingBehavior](#32-set-appropriate-modelstreamingbehavior)
   - 3.3 [Reduce Part Count with Unions and MeshParts](#33-reduce-part-count-with-unions-and-meshparts)
   - 3.4 [Use Level of Detail (LOD)](#34-use-level-of-detail-lod)
   - 3.5 [Minimize Transparency Overdraw](#35-minimize-transparency-overdraw)
4. [Physics Optimization](#4-physics-optimization) — **HIGH**
   - 4.1 [Anchor Static Parts](#41-anchor-static-parts)
   - 4.2 [Use Massless for Accessories](#42-use-massless-for-accessories)
   - 4.3 [Disable CanCollide When Not Needed](#43-disable-cancollide-when-not-needed)
   - 4.4 [Use CollisionGroups Efficiently](#44-use-collisiongroups-efficiently)
   - 4.5 [Prefer Constraints Over BodyMovers](#45-prefer-constraints-over-bodymovers)
5. [Script Performance](#5-script-performance) — **MEDIUM-HIGH**
   - 5.1 [Cache Global Functions and Services](#51-cache-global-functions-and-services)
   - 5.2 [Avoid wait() Use task.wait()](#52-avoid-wait-use-taskwait)
   - 5.3 [Use Parallel Luau for Heavy Computation](#53-use-parallel-luau-for-heavy-computation)
   - 5.4 [Minimize GetChildren/GetDescendants Calls](#54-minimize-getchildrengetdescendants-calls)
   - 5.5 [Prefer ipairs for Arrays, pairs for Dictionaries](#55-prefer-ipairs-for-arrays-pairs-for-dictionaries)
6. [UI Performance](#6-ui-performance) — **MEDIUM**
   - 6.1 [Use Viewport Culling for ScrollingFrames](#61-use-viewport-culling-for-scrollingframes)
   - 6.2 [Batch UI Updates](#62-batch-ui-updates)
   - 6.3 [Use TextService for Text Calculations](#63-use-textservice-for-text-calculations)
   - 6.4 [Avoid Frequent Property Changes on UI Elements](#64-avoid-frequent-property-changes-on-ui-elements)
   - 6.5 [Use ImageLabels Instead of Decals for UI](#65-use-imagelabels-instead-of-decals-for-ui)
7. [Data Store Best Practices](#7-data-store-best-practices) — **MEDIUM**
   - 7.1 [Implement Session Locking](#71-implement-session-locking)
   - 7.2 [Batch DataStore Requests](#72-batch-datastore-requests)
   - 7.3 [Cache Data Locally](#73-cache-data-locally)
   - 7.4 [Handle DataStore Failures Gracefully](#74-handle-datastore-failures-gracefully)
   - 7.5 [Use UpdateAsync for Atomic Operations](#75-use-updateasync-for-atomic-operations)
8. [Code Organization](#8-code-organization) — **LOW-MEDIUM**
   - 8.1 [Use ModuleScripts for Shared Logic](#81-use-modulescripts-for-shared-logic)
   - 8.2 [Separate Server and Client Code](#82-separate-server-and-client-code)
   - 8.3 [Use Proper Service Patterns](#83-use-proper-service-patterns)
   - 8.4 [Implement Type Annotations](#84-implement-type-annotations)
   - 8.5 [Follow Naming Conventions](#85-follow-naming-conventions)

---

## 1. Network Optimization
**Impact: CRITICAL**

Network calls are the #1 performance killer in Roblox games. Each RemoteEvent/RemoteFunction call has latency overhead. Minimizing network traffic yields the largest gains.

### 1.1 Minimize RemoteEvent Calls
Avoid firing RemoteEvents in tight loops or on every frame. Aggregate updates where possible.

**Incorrect: fires every frame**

```lua
-- Server
game:GetService("RunService").Heartbeat:Connect(function()
    for _, player in pairs(game.Players:GetPlayers()) do
        remoteEvent:FireClient(player, someData)
    end
end)
```

**Correct: fires at controlled intervals**

```lua
-- Server
local UPDATE_RATE = 0.1 -- 10 times per second
local lastUpdate = 0

game:GetService("RunService").Heartbeat:Connect(function()
    local now = tick()
    if now - lastUpdate >= UPDATE_RATE then
        lastUpdate = now
        for _, player in pairs(game.Players:GetPlayers()) do
            remoteEvent:FireClient(player, someData)
        end
    end
end)
```

### 1.2 Batch Data in Remote Calls
Instead of multiple remote calls, batch data into a single call.

**Incorrect: multiple calls for each piece of data**

```lua
-- Server: 3 separate network calls
remoteEvent:FireClient(player, "health", 100)
remoteEvent:FireClient(player, "mana", 50)
remoteEvent:FireClient(player, "stamina", 75)
```

**Correct: single call with batched data**

```lua
-- Server: 1 network call
remoteEvent:FireClient(player, {
    health = 100,
    mana = 50,
    stamina = 75
})
```

### 1.3 Use UnreliableRemoteEvent for Non-Critical Data
For data that can be lost (like position updates), use UnreliableRemoteEvent to reduce bandwidth.

**Incorrect: using reliable remote for position updates**

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local positionRemote = ReplicatedStorage:WaitForChild("PositionUpdate") -- RemoteEvent

-- Fires reliably, guarantees delivery, uses more bandwidth
positionRemote:FireServer(character.PrimaryPart.Position)
```

**Correct: using unreliable remote for position updates**

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local positionRemote = ReplicatedStorage:WaitForChild("PositionUpdate") -- UnreliableRemoteEvent

-- Fires unreliably, may drop packets, uses less bandwidth
positionRemote:FireServer(character.PrimaryPart.Position)
```

### 1.4 Debounce Rapid Remote Calls
Prevent players from spamming server with rapid remote calls.

**Incorrect: no debounce, vulnerable to spam**

```lua
-- Server
remoteEvent.OnServerEvent:Connect(function(player, action)
    performAction(player, action) -- Called every time player fires
end)
```

**Correct: debounced with cooldown**

```lua
-- Server
local cooldowns = {}
local COOLDOWN_TIME = 0.5

remoteEvent.OnServerEvent:Connect(function(player, action)
    local now = tick()
    if cooldowns[player] and now - cooldowns[player] < COOLDOWN_TIME then
        return -- Ignore, still in cooldown
    end
    cooldowns[player] = now
    performAction(player, action)
end)

-- Clean up on player leave
game.Players.PlayerRemoving:Connect(function(player)
    cooldowns[player] = nil
end)
```

### 1.5 Compress Large Data Payloads
For large data transfers, consider compression or delta updates.

**Incorrect: sending full inventory every update**

```lua
-- Server
local function updateInventory(player)
    local fullInventory = getPlayerInventory(player) -- Could be 100+ items
    inventoryRemote:FireClient(player, fullInventory)
end
```

**Correct: sending only changes**

```lua
-- Server
local previousInventories = {}

local function updateInventory(player)
    local currentInventory = getPlayerInventory(player)
    local previous = previousInventories[player] or {}
    local changes = {}
    
    -- Only send what changed
    for itemId, count in pairs(currentInventory) do
        if previous[itemId] ~= count then
            changes[itemId] = count
        end
    end
    
    -- Send removed items as nil
    for itemId in pairs(previous) do
        if not currentInventory[itemId] then
            changes[itemId] = 0 -- or use a special "removed" marker
        end
    end
    
    if next(changes) then
        inventoryRemote:FireClient(player, changes)
        previousInventories[player] = currentInventory
    end
end
```

---

## 2. Memory Management
**Impact: CRITICAL**

Memory leaks cause gradual performance degradation and can crash servers. Proper cleanup is essential.

### 2.1 Clean Up Connections on Destroy
Always disconnect event connections when objects are destroyed.

**Incorrect: connection persists after destroy**

```lua
local part = Instance.new("Part")
part.Parent = workspace

local connection = game:GetService("RunService").Heartbeat:Connect(function()
    part.Position = part.Position + Vector3.new(0, 0.1, 0)
end)

-- Later, part is destroyed but connection remains!
part:Destroy()
-- Memory leak: Heartbeat connection still fires, references dead part
```

**Correct: clean up connections**

```lua
local part = Instance.new("Part")
part.Parent = workspace

local connection

connection = game:GetService("RunService").Heartbeat:Connect(function()
    if not part or not part.Parent then
        connection:Disconnect()
        return
    end
    part.Position = part.Position + Vector3.new(0, 0.1, 0)
end)

-- Or use a Maid/Janitor pattern
local maid = Maid.new()
maid:GiveTask(connection)
maid:GiveTask(part)

-- Later: cleans up everything
maid:Destroy()
```

### 2.2 Use Object Pooling for Frequent Spawning
Reuse objects instead of creating/destroying them frequently.

**Incorrect: creating new projectiles constantly**

```lua
local function fireProjectile(origin, direction)
    local projectile = Instance.new("Part")
    projectile.Size = Vector3.new(1, 1, 1)
    projectile.Position = origin
    projectile.Parent = workspace
    
    -- Move projectile...
    
    task.delay(5, function()
        projectile:Destroy() -- Creates garbage constantly
    end)
end
```

**Correct: using object pooling**

```lua
local ProjectilePool = {}
ProjectilePool.available = {}
ProjectilePool.inUse = {}

function ProjectilePool.get()
    local projectile = table.remove(ProjectilePool.available)
    if not projectile then
        projectile = Instance.new("Part")
        projectile.Size = Vector3.new(1, 1, 1)
    end
    projectile.Parent = workspace
    ProjectilePool.inUse[projectile] = true
    return projectile
end

function ProjectilePool.release(projectile)
    ProjectilePool.inUse[projectile] = nil
    projectile.Parent = nil -- Remove from workspace but don't destroy
    projectile.CFrame = CFrame.new(0, -1000, 0) -- Move out of way
    table.insert(ProjectilePool.available, projectile)
end

local function fireProjectile(origin, direction)
    local projectile = ProjectilePool.get()
    projectile.Position = origin
    
    task.delay(5, function()
        ProjectilePool.release(projectile) -- Reuse instead of destroy
    end)
end
```

### 2.3 Avoid Storing References to Destroyed Instances
Clear references when instances are destroyed to allow garbage collection.

**Incorrect: holding dead references**

```lua
local trackedParts = {}

local function trackPart(part)
    table.insert(trackedParts, part)
end

-- Parts get destroyed but references remain in trackedParts
-- Memory leak!
```

**Correct: clean up references**

```lua
local trackedParts = {}

local function trackPart(part)
    table.insert(trackedParts, part)
    
    part.Destroying:Connect(function()
        local index = table.find(trackedParts, part)
        if index then
            table.remove(trackedParts, index)
        end
    end)
end
```

### 2.4 Use Weak Tables for Caches
For caches that shouldn't prevent garbage collection, use weak tables.

**Incorrect: strong references prevent GC**

```lua
local playerDataCache = {}

local function cachePlayerData(player, data)
    playerDataCache[player] = data
    -- Even after player leaves, reference persists
end
```

**Correct: weak keys allow GC**

```lua
local playerDataCache = setmetatable({}, { __mode = "k" })

local function cachePlayerData(player, data)
    playerDataCache[player] = data
    -- When player is garbage collected, entry is auto-removed
end
```

### 2.5 Profile Memory with Developer Console
Regularly check memory usage with the Developer Console (F9).

```lua
-- Add debug command to print memory stats
local function printMemoryStats()
    local stats = game:GetService("Stats")
    print("Memory Usage:", stats:GetTotalMemoryUsageMb(), "MB")
    
    -- Check for common leaks
    print("Workspace children:", #workspace:GetChildren())
    print("Active connections:", #getconnections and "N/A" or "Use debug tools")
end
```

---

## 3. Rendering Performance
**Impact: HIGH**

Reducing render load improves FPS and allows lower-end devices to run your game.

### 3.1 Use StreamingEnabled
Enable instance streaming to only load parts of the map near the player.

**Correct: in StarterPlayer or via script**

```lua
-- Set in Workspace properties, or via script at game start
workspace.StreamingEnabled = true
workspace.StreamingMinRadius = 64 -- Minimum area always loaded
workspace.StreamingTargetRadius = 256 -- Target area to stream
```

### 3.2 Set Appropriate ModelStreamingBehavior
Control how models stream in based on importance.

```lua
-- Critical gameplay elements
importantModel.ModelStreamingMode = Enum.ModelStreamingMode.Persistent

-- Decorative elements that can stream
decorativeModel.ModelStreamingMode = Enum.ModelStreamingMode.Default

-- Elements that should stream atomically (all parts together)
complexMachine.ModelStreamingMode = Enum.ModelStreamingMode.Atomic
```

### 3.3 Reduce Part Count with Unions and MeshParts
Combine multiple parts into single meshes where possible.

**Incorrect: many individual parts**

```lua
-- Building made of 200 individual Part instances
-- Each part is a separate draw call
```

**Correct: use MeshParts or Unions**

```lua
-- In Studio: Select multiple parts > Right-click > Union
-- Or export as mesh and import as MeshPart

-- For runtime: use prebuilt MeshParts
local building = ReplicatedStorage.Buildings.Office:Clone()
building.Parent = workspace
```

### 3.4 Use Level of Detail (LOD)
Implement different detail levels based on distance.

```lua
local function setupLOD(model, distances)
    local highDetail = model:FindFirstChild("HighDetail")
    local lowDetail = model:FindFirstChild("LowDetail")
    
    local function updateLOD()
        local camera = workspace.CurrentCamera
        if not camera then return end
        
        local distance = (model.PrimaryPart.Position - camera.CFrame.Position).Magnitude
        
        if distance < distances.high then
            highDetail.Parent = model
            lowDetail.Parent = nil
        else
            highDetail.Parent = nil
            lowDetail.Parent = model
        end
    end
    
    game:GetService("RunService").Heartbeat:Connect(updateLOD)
end
```

### 3.5 Minimize Transparency Overdraw
Overlapping transparent objects are expensive to render.

**Incorrect: many overlapping transparent parts**

```lua
-- Stack of 10 transparent glass panes
for i = 1, 10 do
    local glass = Instance.new("Part")
    glass.Transparency = 0.5
    glass.Position = Vector3.new(0, i, 0)
    glass.Parent = workspace
end
-- GPU renders each layer, very expensive!
```

**Correct: minimize transparency layers**

```lua
-- Single glass pane with appropriate visual
local glass = Instance.new("Part")
glass.Transparency = 0.7 -- Slightly more transparent to compensate
glass.Position = Vector3.new(0, 5, 0)
glass.Parent = workspace
```

---

## 4. Physics Optimization
**Impact: HIGH**

Physics calculations are expensive. Reduce unnecessary physics simulation.

### 4.1 Anchor Static Parts
Parts that don't need to move should be anchored.

**Incorrect: unanchored static scenery**

```lua
local rock = Instance.new("Part")
rock.Position = Vector3.new(0, 5, 0)
rock.Parent = workspace
-- Rock falls and physics engine simulates it continuously
```

**Correct: anchor static objects**

```lua
local rock = Instance.new("Part")
rock.Position = Vector3.new(0, 5, 0)
rock.Anchored = true -- No physics simulation needed
rock.Parent = workspace
```

### 4.2 Use Massless for Accessories
Parts attached to characters that shouldn't affect physics should be massless.

```lua
local accessory = Instance.new("Part")
accessory.Massless = true -- Won't affect character physics
accessory.CanCollide = false

local weld = Instance.new("WeldConstraint")
weld.Part0 = character.HumanoidRootPart
weld.Part1 = accessory
weld.Parent = accessory

accessory.Parent = character
```

### 4.3 Disable CanCollide When Not Needed
Parts that don't need collision should have it disabled.

```lua
-- Visual effects don't need collision
local effectPart = Instance.new("Part")
effectPart.CanCollide = false
effectPart.CanQuery = false -- Also disable raycasting if not needed
effectPart.CanTouch = false -- Disable touch events if not needed
effectPart.Anchored = true
effectPart.Parent = workspace
```

### 4.4 Use CollisionGroups Efficiently
Use collision groups to prevent unnecessary collision checks.

```lua
local PhysicsService = game:GetService("PhysicsService")

-- Create groups
PhysicsService:RegisterCollisionGroup("Players")
PhysicsService:RegisterCollisionGroup("Projectiles")
PhysicsService:RegisterCollisionGroup("Effects")

-- Disable collisions between groups that don't need to interact
PhysicsService:CollisionGroupSetCollidable("Effects", "Effects", false)
PhysicsService:CollisionGroupSetCollidable("Effects", "Projectiles", false)
PhysicsService:CollisionGroupSetCollidable("Projectiles", "Projectiles", false)

-- Assign parts to groups
local function setCollisionGroup(part, groupName)
    part.CollisionGroup = groupName
end
```

### 4.5 Prefer Constraints Over BodyMovers
BodyMovers are deprecated. Use constraints for better performance.

**Incorrect: using deprecated BodyMovers**

```lua
local bodyVelocity = Instance.new("BodyVelocity")
bodyVelocity.Velocity = Vector3.new(0, 50, 0)
bodyVelocity.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
bodyVelocity.Parent = part
```

**Correct: using constraints**

```lua
local attachment = Instance.new("Attachment")
attachment.Parent = part

local linearVelocity = Instance.new("LinearVelocity")
linearVelocity.Attachment0 = attachment
linearVelocity.VectorVelocity = Vector3.new(0, 50, 0)
linearVelocity.MaxForce = math.huge
linearVelocity.RelativeTo = Enum.ActuatorRelativeTo.World
linearVelocity.Parent = part
```

---

## 5. Script Performance
**Impact: MEDIUM-HIGH**

Efficient Luau code reduces CPU usage and improves server tick rate.

### 5.1 Cache Global Functions and Services
Accessing globals repeatedly is slower than local references.

**Incorrect: repeated global access**

```lua
game:GetService("RunService").Heartbeat:Connect(function()
    local position = game:GetService("Players").LocalPlayer.Character.PrimaryPart.Position
    -- game:GetService called every frame!
end)
```

**Correct: cache at top of script**

```lua
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer

RunService.Heartbeat:Connect(function()
    local character = player.Character
    if character and character.PrimaryPart then
        local position = character.PrimaryPart.Position
    end
end)
```

### 5.2 Avoid wait() Use task.wait()
`task.wait()` is more efficient and reliable than legacy `wait()`.

**Incorrect: using legacy wait()**

```lua
while true do
    wait(0.1) -- Deprecated, less accurate, can be throttled
    doSomething()
end
```

**Correct: using task library**

```lua
while true do
    task.wait(0.1) -- Modern, accurate, proper scheduling
    doSomething()
end

-- Other task functions
task.spawn(function() end) -- Instead of spawn()
task.delay(1, function() end) -- Instead of delay()
task.defer(function() end) -- Run next resumption cycle
```

### 5.3 Use Parallel Luau for Heavy Computation
Offload expensive calculations to parallel threads.

```lua
-- ModuleScript in a parallel-safe Actor
local HttpService = game:GetService("HttpService")

local function heavyCalculation(data)
    -- This runs in parallel, won't block main thread
    local result = {}
    for i = 1, 10000 do
        result[i] = math.sin(i) * math.cos(i)
    end
    return result
end

-- Main script
local actor = script.Parent -- Actor instance
local parallelModule = require(actor.ParallelModule)

task.desynchronize() -- Enter parallel execution
local result = parallelModule.heavyCalculation(data)
task.synchronize() -- Return to serial execution for Instance access
```

### 5.4 Minimize GetChildren/GetDescendants Calls
These methods allocate new tables every call.

**Incorrect: repeated calls**

```lua
game:GetService("RunService").Heartbeat:Connect(function()
    for _, part in pairs(workspace:GetDescendants()) do -- Allocates every frame!
        if part:IsA("Part") then
            -- process
        end
    end
end)
```

**Correct: cache and maintain list**

```lua
local trackedParts = {}

-- Initial population
for _, descendant in pairs(workspace:GetDescendants()) do
    if descendant:IsA("Part") then
        trackedParts[descendant] = true
    end
end

-- Keep updated with events
workspace.DescendantAdded:Connect(function(descendant)
    if descendant:IsA("Part") then
        trackedParts[descendant] = true
    end
end)

workspace.DescendantRemoving:Connect(function(descendant)
    trackedParts[descendant] = nil
end)

-- Now iterate cached table
game:GetService("RunService").Heartbeat:Connect(function()
    for part in pairs(trackedParts) do
        -- process
    end
end)
```

### 5.5 Prefer ipairs for Arrays, pairs for Dictionaries
`ipairs` is optimized for sequential integer keys.

```lua
-- Array (sequential integer keys starting at 1)
local array = {"a", "b", "c", "d"}
for i, v in ipairs(array) do -- Faster for arrays
    print(i, v)
end

-- Dictionary (non-sequential or non-integer keys)
local dict = {name = "John", age = 25}
for k, v in pairs(dict) do -- Required for dictionaries
    print(k, v)
end

-- Modern Luau: generalized iteration (often fastest)
for i, v in array do
    print(i, v)
end
```

---

## 6. UI Performance
**Impact: MEDIUM**

Efficient UI reduces client CPU load and improves responsiveness.

### 6.1 Use Viewport Culling for ScrollingFrames
Only render visible UI elements in long lists.

```lua
local function createVirtualList(scrollingFrame, itemHeight, items, createItem)
    local visibleItems = {}
    local contentSize = #items * itemHeight
    
    scrollingFrame.CanvasSize = UDim2.new(0, 0, 0, contentSize)
    
    local function updateVisibleItems()
        local scrollPos = scrollingFrame.CanvasPosition.Y
        local viewHeight = scrollingFrame.AbsoluteSize.Y
        
        local startIndex = math.floor(scrollPos / itemHeight) + 1
        local endIndex = math.ceil((scrollPos + viewHeight) / itemHeight)
        
        -- Remove items outside view
        for index, item in pairs(visibleItems) do
            if index < startIndex or index > endIndex then
                item:Destroy()
                visibleItems[index] = nil
            end
        end
        
        -- Add items in view
        for i = startIndex, math.min(endIndex, #items) do
            if not visibleItems[i] then
                local item = createItem(items[i])
                item.Position = UDim2.new(0, 0, 0, (i - 1) * itemHeight)
                item.Parent = scrollingFrame
                visibleItems[i] = item
            end
        end
    end
    
    scrollingFrame:GetPropertyChangedSignal("CanvasPosition"):Connect(updateVisibleItems)
    updateVisibleItems()
end
```

### 6.2 Batch UI Updates
Avoid updating UI every frame when not necessary.

**Incorrect: updates every frame**

```lua
game:GetService("RunService").RenderStepped:Connect(function()
    healthLabel.Text = tostring(math.floor(humanoid.Health))
    -- Updates 60+ times per second even if health hasn't changed!
end)
```

**Correct: only update on change**

```lua
humanoid:GetPropertyChangedSignal("Health"):Connect(function()
    healthLabel.Text = tostring(math.floor(humanoid.Health))
end)
```

### 6.3 Use TextService for Text Calculations
Pre-calculate text sizes instead of creating invisible labels.

```lua
local TextService = game:GetService("TextService")

local function getTextSize(text, fontSize, font, maxWidth)
    local params = Instance.new("GetTextBoundsParams")
    params.Text = text
    params.Size = fontSize
    params.Font = font
    params.Width = maxWidth
    
    return TextService:GetTextBoundsAsync(params)
end
```

### 6.4 Avoid Frequent Property Changes on UI Elements
Batch property changes together.

**Incorrect: multiple separate changes**

```lua
local function updateButton(button, data)
    button.Text = data.text -- Triggers layout
    button.TextColor3 = data.color -- Triggers layout again
    button.Size = data.size -- Triggers layout again
    button.Position = data.position -- Triggers layout again
end
```

**Correct: use bulk method or minimize changes**

```lua
local function updateButton(button, data)
    -- If possible, create a new button with all properties set,
    -- or batch changes in a single frame
    button.Visible = false -- Hide during updates
    button.Text = data.text
    button.TextColor3 = data.color
    button.Size = data.size
    button.Position = data.position
    button.Visible = true -- Show once complete
end
```

### 6.5 Use ImageLabels Instead of Decals for UI
ImageLabels are optimized for 2D rendering.

```lua
-- Good: ImageLabel for UI
local icon = Instance.new("ImageLabel")
icon.Image = "rbxassetid://123456"
icon.BackgroundTransparency = 1
icon.Parent = screenGui

-- Avoid: Part with Decal in viewport for UI purposes
-- Use SurfaceGuis only when 3D interaction is needed
```

---

## 7. Data Store Best Practices
**Impact: MEDIUM**

Proper DataStore usage prevents data loss and reduces API costs.

### 7.1 Implement Session Locking
Prevent data corruption from multiple servers writing simultaneously.

```lua
local DataStoreService = game:GetService("DataStoreService")
local playerStore = DataStoreService:GetDataStore("PlayerData")

local SESSION_LOCK_KEY = "SessionLock"
local SESSION_TIMEOUT = 1800 -- 30 minutes

local function acquireSessionLock(player)
    local key = "Player_" .. player.UserId
    
    local success, result = pcall(function()
        return playerStore:UpdateAsync(key, function(oldData)
            oldData = oldData or {}
            local now = os.time()
            
            -- Check if locked by another session
            if oldData[SESSION_LOCK_KEY] and 
               now - oldData[SESSION_LOCK_KEY].time < SESSION_TIMEOUT and
               oldData[SESSION_LOCK_KEY].jobId ~= game.JobId then
                return nil -- Abort, locked by another server
            end
            
            -- Acquire lock
            oldData[SESSION_LOCK_KEY] = {
                jobId = game.JobId,
                time = now
            }
            
            return oldData
        end)
    end)
    
    return success and result ~= nil
end
```

### 7.2 Batch DataStore Requests
Combine multiple save operations.

**Incorrect: saving each change individually**

```lua
local function updatePlayerStat(player, stat, value)
    local key = "Player_" .. player.UserId
    playerStore:SetAsync(key .. "_" .. stat, value) -- One call per stat!
end
```

**Correct: save all data together**

```lua
local playerDataCache = {}

local function updatePlayerStat(player, stat, value)
    playerDataCache[player] = playerDataCache[player] or {}
    playerDataCache[player][stat] = value
    -- Mark for save, don't save immediately
end

local function savePlayerData(player)
    local key = "Player_" .. player.UserId
    local data = playerDataCache[player]
    if data then
        playerStore:SetAsync(key, data) -- Single call for all stats
    end
end

-- Auto-save periodically and on leave
```

### 7.3 Cache Data Locally
Don't fetch from DataStore repeatedly.

```lua
local playerData = {} -- Local cache

local function getPlayerData(player)
    if playerData[player] then
        return playerData[player] -- Return cached version
    end
    
    -- Only fetch once
    local key = "Player_" .. player.UserId
    local success, data = pcall(function()
        return playerStore:GetAsync(key)
    end)
    
    if success then
        playerData[player] = data or {}
        return playerData[player]
    end
    
    return nil
end
```

### 7.4 Handle DataStore Failures Gracefully
Always wrap DataStore calls in pcall and retry on failure.

```lua
local function saveWithRetry(key, data, maxRetries)
    maxRetries = maxRetries or 3
    
    for attempt = 1, maxRetries do
        local success, err = pcall(function()
            playerStore:SetAsync(key, data)
        end)
        
        if success then
            return true
        end
        
        warn("DataStore save failed (attempt " .. attempt .. "):", err)
        
        if attempt < maxRetries then
            task.wait(2 ^ attempt) -- Exponential backoff
        end
    end
    
    return false
end
```

### 7.5 Use UpdateAsync for Atomic Operations
Prevent race conditions with UpdateAsync.

**Incorrect: GetAsync then SetAsync race condition**

```lua
local function addCoins(player, amount)
    local key = "Player_" .. player.UserId
    local data = playerStore:GetAsync(key) -- Another server might read here too
    data.coins = (data.coins or 0) + amount
    playerStore:SetAsync(key, data) -- Data from other server gets overwritten!
end
```

**Correct: atomic UpdateAsync**

```lua
local function addCoins(player, amount)
    local key = "Player_" .. player.UserId
    playerStore:UpdateAsync(key, function(oldData)
        oldData = oldData or {}
        oldData.coins = (oldData.coins or 0) + amount
        return oldData
    end)
end
```

---

## 8. Code Organization
**Impact: LOW-MEDIUM**

Good organization improves maintainability and reduces bugs.

### 8.1 Use ModuleScripts for Shared Logic
Don't duplicate code across scripts.

```lua
-- ReplicatedStorage/Modules/MathUtils.lua
local MathUtils = {}

function MathUtils.lerp(a, b, t)
    return a + (b - a) * t
end

function MathUtils.clamp(value, min, max)
    return math.max(min, math.min(max, value))
end

return MathUtils

-- Usage in any script
local MathUtils = require(game.ReplicatedStorage.Modules.MathUtils)
local result = MathUtils.lerp(0, 100, 0.5)
```

### 8.2 Separate Server and Client Code
Keep server code in ServerScriptService, client code in StarterPlayerScripts.

```
game
├── ServerScriptService/
│   ├── GameManager.server.lua
│   └── DataManager.server.lua
├── StarterPlayer/
│   └── StarterPlayerScripts/
│       ├── ClientController.client.lua
│       └── UIManager.client.lua
└── ReplicatedStorage/
    └── Shared/
        ├── Constants.lua
        └── Utilities.lua
```

### 8.3 Use Proper Service Patterns
Create organized service modules.

```lua
-- ServerScriptService/Services/CoinService.lua
local CoinService = {}

local coins = {}

function CoinService:Init()
    -- Setup code
end

function CoinService:GetCoins(player)
    return coins[player] or 0
end

function CoinService:AddCoins(player, amount)
    coins[player] = self:GetCoins(player) + amount
end

return CoinService

-- Main loader
local Services = {
    require(script.Services.CoinService),
    require(script.Services.InventoryService),
}

for _, service in ipairs(Services) do
    if service.Init then
        service:Init()
    end
end
```

### 8.4 Implement Type Annotations
Use Luau's type system for better code quality.

```lua
type PlayerData = {
    coins: number,
    inventory: {string},
    lastLogin: number,
}

local function createPlayerData(): PlayerData
    return {
        coins = 0,
        inventory = {},
        lastLogin = os.time(),
    }
end

local function processData(data: PlayerData): boolean
    if data.coins < 0 then
        return false
    end
    return true
end
```

### 8.5 Follow Naming Conventions
Use consistent naming throughout your codebase.

```lua
-- Services: PascalCase
local PlayerService = {}

-- Functions: camelCase or PascalCase (be consistent)
function PlayerService:getPlayerData(player)
end

-- Constants: SCREAMING_SNAKE_CASE
local MAX_PLAYERS = 50
local DEFAULT_SPAWN_LOCATION = Vector3.new(0, 10, 0)

-- Private functions/variables: prefix with underscore
local function _internalHelper()
end

-- Events: past tense verbs
PlayerService.PlayerDied = Signal.new()
PlayerService.DataLoaded = Signal.new()

-- Boolean variables: prefix with is/has/can
local isReady = false
local hasPermission = true
local canJump = player.Character and player.Character.Humanoid
```

---

## References
1. [Roblox Creator Documentation](https://create.roblox.com/docs)
2. [Luau Documentation](https://luau-lang.org/)
3. [Roblox Performance Guidelines](https://create.roblox.com/docs/performance)
4. [DataStore Best Practices](https://create.roblox.com/docs/cloud-services/data-stores)
5. [Parallel Luau](https://create.roblox.com/docs/scripting/multithreading)
6. [Memory Usage](https://create.roblox.com/docs/optimization/memory-usage)
7. [Instance Streaming](https://create.roblox.com/docs/workspace/streaming)
