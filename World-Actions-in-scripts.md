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