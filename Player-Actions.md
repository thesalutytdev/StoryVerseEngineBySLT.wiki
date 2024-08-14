How can you interact with player from scripts? Explanation here!<br><br>

`player` - scope for all actions with player(`player.functionName(arguments)`)<br>
`sendMessage("Some cool message here")` - sendMessage sends a message(lol) to a player. Argument count: 1 | Argument type: String<br>
`sendNamed("Character Name", "Message")` - sendNamed sends message like it was said from some character. Argument count: 2 | Argument type: String, String<br>
`sendAsPlaer("Message")` - sendAsPlayer sends message like player himself said it. Argument count: 1 | Argument type: String<br>
`setNameVisible(true)` - setNameVisible changes player's name visibility to other players. Argument count: 1 | Argument type: Boolean<br>
`setCustomName("New name")` - !! NOT WORKING AT THE MOMENT !! setCustomName changes player's name. Argument count: 1 | Argument type: String<br>
`giveXPPoints(1)` - Gives player experience points. Argument count: 1 | Argument type: Integer<br>
`getXPPoints()` - Returns count of player's experience points. Argument count: 0 | Argument type: void<br>
`setXPPoints(1)` - Sets count of player's experience points. Argument count: 1 | Argument type: Integer<br>
`giveXPLevels(1)` - Gives player experience levels. Argument count: 1 | Argument type: Integer<br>
`getXPLevels()` - Returns count of player's experience levels. Argument count: 0 | Argument type: void<br>
`setXPLevels(1)` - Sets count of player's experience levels. Argument count: 1 | Argument type: Integer<br>
`setHeadRotation(1.0, 2.0)` - Sets player's head rotation. Argument count: 2 | Argument type: Double, Double<br>
`setPosition(0.0, 1.0, 2.0)` - Sets player's position. Argument count: 3 | Argument type: Double, Double, Double<br>
`setX(0.0)` - Sets player's X position. Argument count: 1 | Argument type: Double<br>
`setY(1.0)` - Sets player's Y position. Argument count: 1 | Argument type: Double<br>
`setZ(2.0)` - Sets player's Z position. Argument count: 1 | Argument type: Double<br>
`teleportTo(0.0, 1.0, 2.0)` - Teleports player. Argument count: 3 | Argument type: Double, Double, Double<br>
`hurt(1.0)` - Hurts player. Argument count: 1 | Argument type: Double<br>
`hurt(1.0, "Source")` - Hurts player with specific source. Argument count: 2 | Argument type: Double, String<br>
`setGameMode("Mode")` - Sets player's game mode. Argument count: 1 | Argument type: String<br>
`setGameMode(0)` - Sets player's game mode. Argument count: 1 | Argument type: Integer<br>
`getX()` - Returns player's X position. Argument count: 0 | Argument type: void<br>
`getY()` - Returns player's Y position. Argument count: 0 | Argument type: void<br>
`getZ()` - Returns player's Z position. Argument count: 0 | Argument type: void<br>
`getPosition()` - Returns array([x, y, z]) of player's position. Argument count: 0 | Argument type: void<br>
`getBlockPosition()` - Returns BlockPos of player's position. Argument count: 0 | Argument type: void<br>
`kill()` - Kills player. Argument count: 0 | Argument type: void<br>
`getUUID()` - Returns player's UUID. Argument count: 0 | Argument type: void<br>
`getPlayerName()` - Returns player's name. Argument count: 0 | Argument type: void<br>
`getNative()` - Returns resource native. Argument count: 0 | Argument type: void<br>
`canFly(true)` - Changes player's ability to fly. Argument count: 1 | Argument type: Boolean<br>
`canBuild(true)` - Changes player's ability to build. Argument count: 1 | Argument type: Boolean<br>
`canDie(true)` - Changes player's ability to die. Argument count: 1 | Argument type: Boolean<br>
`setFlyingSpeed(1.0)` - Changes player's flying speed. Argument count: 1 | Argument type: Double<br>
`setWalkSpeed(1.0)` - Changes player's walking speed. Argument count: 1 | Argument type: Double<br>
`startRiding(SomeEntity)` - Makes player start riding. Argument count: 1 | Argument type: Object<br>
`startRiding("Entity Id")` - Makes player start riding. Argument count: 1 | Argument type: String<br>
`stopRiding()` - Stops player from riding. Argument count: 0 | Argument type: void<br>
`setInvisible(true)` - Makes player turn invisible. Argument count: 1 | Argument type: Boolean<br>
`setInvulnerable(true)` - Makes player invulnerable. Argument count: 1 | Argument type: Boolean<br>
`getPlayerEntity()` - Returns player entity. Argument count: 0 | Argument type: void<br>
`getEntity()` - Returns another type of entity. Argument count: 0 | Argument type: void<br>
`instantBuild(true)` - I don't know what does this function but it was in Minecraft Player functions list. Argument count: 1 | Argument type: Boolean<br>
`setPlayerByName("Name")` - Sets another player to execute script from. Argument count: 1 | Argument type: String<br>
`setPlayer(SomePlayerEntity)` - Sets another player to execute script from. Argument count: 1 | Argument type: Object<br>
`getPlayer()` - Returns player. Argument count: 0 | Argument type: void<br>
`remove()` - Kills player without items or experience drop. Argument count: 0 | Argument type: void<br>
`tick()` - Makes player tick. Argument count: 0 | Argument type: void<br>
`isWaterWalking()` - Returns can player walk on water or not. Argument count: 0 | Argument type: void<br>
`setWaterWalk(true)` - Changes player ability to walk on water. Argument count: 1 | Argument type: Boolean<br>
`getPlayerWorld()` - Returns player world. Argument count: 0 | Argument type: void<br>
<br>
`getPlayerHealth()` - Returns player health. Argument count: 0 | Argument type: void<br>
<br>
<br>
// yessss, i finally did it!!!