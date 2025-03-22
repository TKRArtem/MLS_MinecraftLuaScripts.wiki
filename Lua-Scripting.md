## Environment Variables
Each script executed via command is provided with the following built-in variables:
 - **server** ([*Server*](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#server)) - Represents the server instance.
 - **world** ([*World*](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#world) or *nil*) - The world instance from which the script is triggered.
 - **entity** ([*Entity*](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#entity) or *nil*) - The entity that initiated the script.
 - **position** ([*BlockPos*](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos) or *nil*) - The position at which the script is executed.
## MLS-Specific Rules
### Function Calls
**IMPORTANT**: When calling methods on objects in the MLS framework, always use the dot `.` notation, not the colon `:` notation.
```lua
-- CORRECT way to call methods
world.executeCommand("time set day")
local pos = entity.getPosition()

-- INCORRECT way (will cause errors)
-- world:executeCommand("time set day")
-- local pos = entity:getPosition()
```
### Timing and Delays
To create delays in your scripts, use os.time() to measure elapsed time:
```lua
-- Basic timer script for a 10 second countdown
local endTime = os.time() + 10
local lastSecond = 10

while os.time() < endTime do
    local remainingSeconds = endTime - os.time()
    
    if remainingSeconds < lastSecond then
        lastSecond = remainingSeconds
        world.executeCommand("title @a actionbar {\"text\":\"" .. lastSecond .. "\"}")
    end
end
world.executeCommand("title @a title {\"text\":\"Go!\"}")
```
##
### Best Practices for MLS:
 - Use descriptive thread names when starting scripts via /script run to easily identify and manage running scripts.
 - Clean up after yourself - if your script creates entities or blocks, consider removing them when the script stops.
 - Avoid high-frequency polling of world state when possible, as this can impact server performance.
 - Use error handling to gracefully handle issues in your scripts.
 - Plan for Script Termination - since /script stop now immediately stops scripts, ensure your script includes proper cleanup logic to handle unexpected termination.
### Limitations:
 - Scripts run with operator (OP) permissions regardless of the permissions of the player who executed them.
 - Resource-intensive scripts may impact server performance.
 - Scripts cannot directly access the Minecraft code or modify the game's core behavior.
 - Each script runs in its own thread, which means global variables are not shared between scripts.
 - World operations are limited to the API methods provided; not all Minecraft features are accessible.