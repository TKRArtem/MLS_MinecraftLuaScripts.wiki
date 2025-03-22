## Weather Control System
```lua
-- weather_cycle.lua
-- Cycles through different weather conditions

while true do
    world.executeCommand("weather clear")
    print("Weather set to clear")
    
    local endTime = os.time() + 30
    while os.time() < endTime do end
    
    world.executeCommand("weather rain")
    print("Weather set to rain")
    
    endTime = os.time() + 30
    while os.time() < endTime do end
    
    world.executeCommand("weather thunder")
    print("Weather set to thunder")
    
    endTime = os.time() + 30
    while os.time() < endTime do end
end
```
## Player Detection System
```lua
-- player_detector.lua
-- Detects players in a specific area and triggers actions

local corner1 = {x = 100, y = 64, z = 100}
local corner2 = {x = 120, y = 70, z = 120}

while true do
    local players = world.getPlayersInSquare(corner1, corner2)
    
    if #players > 0 then
        world.executeCommand("setblock 110 65 110 redstone_block")
        print("Players detected: " .. #players)
    else
        world.executeCommand("setblock 110 65 110 air")
        print("No players detected")
    end
    
    -- Check every second
    local endTime = os.time() + 1
    while os.time() < endTime do end
end
```
## Advanced Redstone Logic
```lua
-- redstone_monitor.lua
-- Monitors redstone power at a specific position and responds

local monitorPos = {x = 100, y = 64, z = 100}
local outputPos = {x = 102, y = 64, z = 100}

while true do
    local power = world.getRedstonePower(monitorPos)
    
    if power > 0 then
        local command = "say Redstone level: " .. power
        world.executeCommand(command)
        
        -- Create different strength signals based on input
        if power > 10 then
            world.executeCommand("setblock " .. outputPos.x .. " " .. outputPos.y .. " " .. outputPos.z .. " redstone_block")
        else
            world.executeCommand("setblock " .. outputPos.x .. " " .. outputPos.y .. " " .. outputPos.z .. " redstone_torch")
        end
    else
        world.executeCommand("setblock " .. outputPos.x .. " " .. outputPos.y .. " " .. outputPos.z .. " air")
    end
    
    -- Check every half second
    local endTime = os.time() + 0.5
    while os.time() < endTime do end
end
```