How can you interact with player from scripts? Explanation here!

`player` - scope for all actions with player\n
`sendMessage("Some cool message here")` - sendMessage sends a message(lol) to a player. Argument count: 1 | Argument type: String\n
`sendNamed("Character Name", "Message")` - sendNamed sends message like it was said from some character. Argument count: 2 | Argument type: String, String\n
`sendAsPlaer("Message")` - sendAsPlayer sends message like player himself said it. Argument count: 1 | Argument type: String
`setNameVisible(true)` - setNameVisible changes player's name visibility to other players. Argument count: 1 | Argument type: Boolean
`setCustomName("New name")` - !! NOT WORKING AT THE MOMENT !! setCustomName changes player's name. Argument count: 1 | Argument type: String
`giveXPPoints(1)` - Gives player experience points. Argument count: 1 | Argument type: Integer
`getXPPoints()` - Returns count of player's experience points. Argument count: 0 | Argument type: void
`setXPPoints(1)` - Sets count of player's experience points. Argument count: 1 | Argument type: Integer
`giveXPLevels(1)` - Gives player experience levels. Argument count: 1 | Argument type: Integer
`getXPLevels()` - Returns count of player's experience levels. Argument count: 0 | Argument type: void
`setXPLevels(1)` - Sets count of player's experience levels. Argument count: 1 | Argument type: Integer
`setHeadRotation(1.0, 2.0)` - Sets player's head rotation. Argument count: 2 | Argument type: Double, Double
`setPosition(0.0, 1.0, 2.0)` - Sets player's position. Argument count: 3 | Argument type: Double, Double, Double
`setX(0.0)` - Sets player's X position. Argument count: 1 | Argument type: Double
`setY(1.0)` - Sets player's Y position. Argument count: 1 | Argument type: Double
`setZ(2.0)` - Sets player's Z position. Argument count: 1 | Argument type: Double
`teleportTo(0.0, 1.0, 2.0)` - Teleports player. Argument count: 3 | Argument type: Double, Double, Double
`hurt(1.0)` - Hurts player. Argument count: 1 | Argument type: Double
`hurt(1.0, "Source")` - Hurts player with specific source. Argument count: 2 | Argument type: Double, String
`setGameMode("Mode")` - Sets player's game mode. Argument count: 1 | Argument type: String
`setGameMode(0)` - Sets player's game mode. Argument count: 1 | Argument type: Integer
`getX()` - Returns player's X position. Argument count: 0 | Argument type: void
`getY()` - Returns player's Y position. Argument count: 0 | Argument type: void
`getZ()` - Returns player's Z position. Argument count: 0 | Argument type: void
`getPosition()` - Returns array([x, y, z]) of player's position. Argument count: 0 | Argument type: void
`getBlockPosition()` - Returns BlockPos of player's position. Argument count: 0 | Argument type: void
`kill()` - Kills player. Argument count: 0 | Argument type: void
`getUUID()` - Returns player's UUID. Argument count: 0 | Argument type: void
`getPlayerName()` - Returns player's name. Argument count: 0 | Argument type: void
`getNative()` - Returns resource native. Argument count: 0 | Argument type: void
`canFly(true)` - Changes player's ability to fly. Argument count: 1 | Argument type: Boolean
`canBuild(true)` - Changes player's ability to build. Argument count: 1 | Argument type: Boolean
`canDie(true)` - Changes player's ability to die. Argument count: 1 | Argument type: Boolean
`setFlyingSpeed(1.0)` - Changes player's flying speed. Argument count: 1 | Argument type: Double
`setWalkSpeed(1.0)` - Changes player's walking speed. Argument count: 1 | Argument type: Double
`startRiding(SomeEntity)` - Makes player start riding. Argument count: 1 | Argument type: Object
`startRiding("Entity Id")` - Makes player start riding. Argument count: 1 | Argument type: String
`stopRiding()` - Stops player from riding. Argument count: 0 | Argument type: void
`setInvisible(true)` - Makes player turn invisible. Argument count: 1 | Argument type: Boolean
`setInvulnerable(true)` - Makes player invulnerable. Argument count: 1 | Argument type: Boolean
`getPlayerEntity()` - Returns player entity. Argument count: 0 | Argument type: void
`getEntity()` - Returns another type of entity. Argument count: 0 | Argument type: void
`instantBuild(true)` - I don't know what does this function but it was in Minecraft Player functions list. Argument count: 1 | Argument type: Boolean
`setPlayerByName("Name")` - Sets another player to execute script from. Argument count: 1 | Argument type: String
`setPlayer(SomePlayerEntity)` - Sets another player to execute script from. Argument count: 1 | Argument type: Object
`getPlayer()` - Returns player. Argument count: 0 | Argument type: void
`remove()` - Kills player without items or experience drop. Argument count: 0 | Argument type: void
`tick()` - Makes player tick. Argument count: 0 | Argument type: void
`isWaterWalking()` - Returns can player walk on water or not. Argument count: 0 | Argument type: void
`setWaterWalk(true)` - Changes player ability to walk on water. Argument count: 1 | Argument type: Boolean
`getPlayerWorld()` - Returns player world. Argument count: 0 | Argument type: void


// yessss, i finally did it!!!