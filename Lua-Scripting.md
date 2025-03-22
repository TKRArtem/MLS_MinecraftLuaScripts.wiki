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