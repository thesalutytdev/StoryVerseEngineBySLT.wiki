# Static Cutscenes<br>
<br>
Types:<br>
| FULL<br>
| ROT_ONLY<br>
| POS_ONLY<br>
<br>
Syntax:<br><br>

`tickCutscene` - scope to create static cutscene. (`tickCutscene.functionName(arguments)`)<br><br>

`newCutscene("TheSALUTYT")` - Creates cutscene, pinned to player. Argument count: 1 | Argument type: String.<br>

`setType("FULL")` - Sets cutscene type. Argument count: 1 | Argument type: String.<br>

`setPosition(1.0, 0.0, 1.0)` - Sets cutscene position. Argument count: 3 | Argument type: Double.<br>

`setRotation(90, 3)` - Sets cutscene rotation. Argument count: 2 | Argument type: Double, Double.<br>

`build()` - Builds cutscene. Argument count: 0 | Argument type: void.<br>

`start()` - Starts cutscene. Argument count: 0 | Argument type: void.<br>

`finish()` - Finishes cutscene. Argument count: 0 | Argument type: void.<br><br>

Example:<br>

`var cs = tickCutscene.newCutscene(player.getPlayerName(), time.milliSeconds(6000))
.setType("FULL")
.setPosition(-345.00, 70.00, 314.15)
.setRotation(100, 9)
.build()
.start()`


***

# Moving Cutscenes<br><br>
Syntax:<br><br>

`moving` - scope to create moving cutscene. (`moving.functionName(arguments)`)<br><br>

`newMoving("TheSALUTYT", time.sec(10))` - Creates moving cutscene, pinned to player. Argument count: 1 | Argument type: String, Object(instance of Time.ITime).<br>

`startPosition(1.0, 0.0, 1.0)` - Sets cutscene's start position. Argument count: 3 | Argument type: Double.<br>

`startRot(90, 3)` - Sets cutscene's start rotation. Argument count: 2 | Argument type: Double, Double.<br>

`finishPos(1.0, 0.0, 1.0)` - Sets cutscene's finish position. Argument count: 3 | Argument type: Double.<br>

`finishRot(90, 3)` - Sets cutscene's finish rotation. Argument count: 2 | Argument type: Double, Double.<br>

`build()` - Builds cutscene. Argument count: 0 | Argument type: void.<br>

`start()` - Starts cutscene. Argument count: 0 | Argument type: void.<br>

`finish()` - Finishes cutscene. Argument count: 0 | Argument type: void.<br><br>


***
# Camera Entity<br>
!! **WARNING** !!<br>
This method works only on 5.7-Beta and higher and not optimized for multiplayer<br>
<br>
`camera.setCameraEntity('mobId')` - Sets player's camera entity to selected mob. Argument count: 1 | Argument type: String<br><br>

`camera.resetCamera()` - Resets camera. Argument count: 0 | Argument type: void.<br>