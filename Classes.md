Classes are regular Lua tables with a defined structure.

Below are all the classes and their fields.

## Server

Represents the server in Minecraft.

### Functions:
 - getWorld() - Retrieves the dimension world by its ID.
    - **Arguments:**
       - dimensionID (*number*) - The ID of the dimension.
    - **Returns:**
       - [*World*](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#world) or *nil*