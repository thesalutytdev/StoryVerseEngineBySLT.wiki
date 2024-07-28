`world` - scope to all world actions(`world.functionName(arguments)`)<br><br>

`getWorld()` - Returns current world. Argument count: 0 | Argument type: void<br>
`getWorld("overworld")` - Returns world by string. Argument count: 1 | Argument type: String<br>
`item(1)` - Returns item by integer id. Argument count: 1 | Argument type: Integer<br>
`getState(0.0, 1.0, 0.0)` - Returns block state. Argument count: 3 | Argument type: Double, Double, Double<br>
`pos(0.0, 1.0, 0.0)` - Returns BlockPos. Argument count: 3 | Argument type: Double, Double, Double<br>
`toEntityType("SHEEP")` - Returns EntityType from String. Argument count: 1 | Argument type: String<br>
`checkBlock(0.0, 1.0, 0.0)` - Checks block. Argument count: 3 | Argument type: Double, Double, Double<br>
`spawnEntity(0.0, 1.0, 0.0, "SHEEP")` - Spawns entity. Argument count: 4 | Argument type: Double, Double, Double, String<br>
`selectHand(0)` - Selects hand by Integer. Argument count: 1 | Argument type: Integer<br>
`getMCWorld()` - Returns Minecraft World. Argument count: 0 | Argument type: void<br>
`toCameraType("FULL")` - Returns CameraType by String id. Argument count: 1 | Argument type: String<br>
`toEffect(1)` - Returns effect by Integer id. Argument count: 1 | Argument type: Integer<br>
`use("overworld", 0.0, 1.0, 0.0)` - Uses block. Argument count: 4 | Argument type: String, Double, Double, Double<br>
`useDoor("overworld", 0.0, 1.0, 0.0, true)` - Changes door state to 5-th argument. Argument count: 5 | Argument type: String, Double, Double, Double, Boolean<br>
`armorSlot("HELMET")` - Returns ArmorSlot by String id. Argument count: 1 | Argument type: String<br>
`key(72)` - Returns key based on first argument. Argument count: 1 | Argument type: Integer<br>
`isDay()` - Returns true or false based on is day in player's world or not. Argument count: 0 | Argument type: void<br>
`getCurrentTime()` - Returns current day time(Integer). Argument count: 0 | Argument type: void<br>
`setBlock(0.0, 1.0, 0.0, block.block("minecraft", "diamond_block"))` - Sets block in position from x: 1, y: 2, z: 3 argument and block from 4-th. Argument count: 4 | Argument type: Double, Double, Double, String<br>
`breakBlock(0.0, 1.0, 0.0)` - Destroys block. Argument count: 3 | Argument type: Double, Double, Double.<br>