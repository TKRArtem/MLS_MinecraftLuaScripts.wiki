Classes are regular Lua tables with a defined structure.

Below are all the classes and their fields.

## Server

Represents the server in Minecraft.

### Functions:
 - #### getWorld()
    - Retrieves the dimension world by its ID.
    - **Arguments:**
       - dimensionID (`number`) - The ID of the dimension.
    - **Returns:** [`World`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#world) or `nil`

## World
Represents the Minecraft dimension world.

### Functions:

 - #### executeCommand() 
    - Executes a command on the server.
    - **Arguments:**
       - `command` (`string`) - The Minecraft command to execute (without the '/').
       - `blockPos` ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos), optional) - The position where the command will be executed (Default: 0, 0, 0).
    - **Returns**: `nil`
 - #### createExplosion()
    - Creates an explosion in the world.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The world position where the explosion occurs.
       - strength (`number`, optional) - The strength of the explosion (Default: 4.0).
       - mode (`"break", "destroy", "none"`, optional) - Defines the explosion's effect on blocks:
          - `break` - Destroys blocks and drops loot.
          - `destroy` - Destroys blocks without dropping loot.
          - `none` - Only triggers the explosion effect, no block destruction.
    - **Returns**: `nil`
 - #### canBlockSeeSky()
    - Checks if the block has a clear line of sight to the sky.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The position of the block.
    - **Returns**: `boolean`
 - #### getSpawnPosition()
    - Retrieves the spawn position.
    - **Returns**: [`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)
 - #### getCurrentTime()
    - Gets the current time in the world.
    - **Returns**: `number`
 - #### getWorldID()
    - Retrieves the world ID.
    - **Returns**: `number` or `nil`
 - #### getGameRuleValue()
    - Retrieves the value of a specified game rule.
    - **Arguments:**
       - gameRule (`string`) - The name of the game rule whose value is being retrieved.
    - **Returns**: `number`, `boolean`, `string`, or `nil`
 - #### getMoonPhaseFactor()
    - Retrieves the current moon phase factor.
    - **Returns**: `number`
 - #### getRedstonePower()
    - Retrieves the redstone power level of a given block.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The position of the block for which the redstone power is being retrieved.
       - direction (`"up", "down", "north", "south", "east", "west"`, optional) - The direction of the redstone signal. If not specified, the maximum power will be returned.
          - `up` - The upward side of the block.
          - `down` - The downward side of the block.
          - `north` - The northern side of the block.
          - `south` - The southern side of the block.
          - `east` - The eastern side of the block.
          - `west` - The western side of the block.
    - **Returns**: `number`
 - #### getRedstonePowerFromNeighbors()
    - Retrieves the redstone power level from neighboring blocks.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The position of the block from which redstone power will be retrieved.
    - **Returns**: `number`
 - #### isBlockPowered()
    - Checks if the specified block is powered.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of the block to check.
    - **Returns**: `boolean`
 - #### getLight()
    - Retrieves the light level at the specified block position.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of the block to check.
    - **Returns**: `number`
 - #### isBlockAir()
    - Checks if the specified block is air.
    - **Arguments:**
       - blockPos ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of the block to check.
    - **Returns**: `boolean`
 - #### isDaytime()
    - Determines whether it is currently daytime in the world.
    - **Returns**: `boolean`
 - #### getDifficulty()
    - Gets the current difficulty level of the game.
    - **Returns**: `string`
 - #### isRaining()
    - Checks if it is currently raining in the world.
    - **Returns**: `boolean`
 - #### isThundering()
    - Determines whether there is a thunderstorm in the world.
    - **Returns**: `boolean`
 - #### getPlayersCountOnServer()
    - Retrieves the total number of players currently connected to the server.
    - **Returns**: `number`
 - #### getPlayersCountInWorld()
    - Retrieves the number of players currently present in the world.
    - **Returns**: `number`
 - #### getPlayers()
    - Gets a list of all players in the current context.
    - **Returns**: table{<[`Player`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#player)>}
 - #### getEntitiesInSquare()
    - Retrieves a list of all entities within the specified square area.
    - **Arguments:**
       - blockPos1 ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of one corner of the square.
       - blockPos2 ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of the opposite corner of the square.
    - **Returns**: table{<[`Entity`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#entity)>}
 - #### getPlayersInSquare()
    - Retrieves a list of all players within the specified square area.
    - **Arguments:**
       - blockPos1 ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of one corner of the square.
       - blockPos2 ([`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)) - The coordinates of the opposite corner of the square.
    - **Returns**: table{<[`Player`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#player)>}

## BlockPos
Represents the position of a block in the world.

### Fields:
 - #### x (`number`)
    - The x-coordinate of the block's position.
 - #### y (`number`)
    - The y-coordinate of the block's position.
 - #### z (`number`)
    - The z-coordinate of the block's position.

## Entity
Represents an entity in the game.

### Functions:
 - #### getDisplayName() - Retrieves the display name of the entity.
    - **Returns**: `string`
 - #### getId() - Retrieves the unique UUID of the entity.
    - **Returns**: `string`
 - #### getPosition() - Gets the current position of the entity in the world.
    - **Returns**: [`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)
 - #### getLookingBlockPosition() - Determines the position of the block the entity is currently looking at.
    - **Arguments**:
       - distance (`number`, optional) - The maximum distance to check for the block being looked at. Defaults to 512 if not specified.
    - **Returns**: [`BlockPos`](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#blockpos)

## Player
 - *extends* [Entity](https://github.com/TKRArtem/MLS_MinecraftLuaScripts/wiki/Classes#entity)

Represents a player in the game.