**Static Cutscenes**<br>
<br>
Types:<br>
 - FULL<br>
 - ROT_ONLY<br>
 - POS_ONLY<br>
<br>
Syntax:<br>
<br>
`tickCutscene` - scope to create static cutscene. (`tickCutscene.functionName(arguments)`)<br>
<br>
`newCutscene("TheSALUTYT")` - Creates cutscene, pinned to player. Argument count: 1 | Argument type: String.<br>
`setType("FULL")` - Sets cutscene type. Argument count: 1 | Argument type: String.<br>
`setPosition(1.0, 0.0, 1.0)` - Sets cutscene position. Argument count: 3 | Argument type: Double.<br>
`setRotation(90, 3)` - Sets cutscene rotation. Argument count: 2 | Argument type: Double, Double.<br>
`build()` - Builds cutscene. Argument count: 0 | Argument type: void.<br>
`start()` - Starts cutscene. Argument count: 0 | Argument type: void.<br>
`finish()` - Finishes cutscene. Argument count: 0 | Argument type: void.<br>
***
