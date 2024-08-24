# Default GUI<br>

`gui` - scope to all gui actions(`gui.functionName(arguments)`)<br><br>


`create("id", "Name", 512, 256)` - Creates gui with width as 3-rd argument and height as 4-th. Argument count: 4 | Argument type: String, String, Integer, Integer<br>
`setPause(true)` - Changes GUI isPauseScreen setting. Argument count: 1 | Argument type: Boolean<br>
`setBackGround("texture_path")`- Sets GUI background. Argument count: 1 | Argument type: String<br>
`addMob("mobId", 100.0, 100.0, 90.0)` - Adds mob to GUI. Argument count: 4 | Argument type: String, Double, Double, Double<br>
`addButton("buttonId")` - Adds button on screen by id. Argument count: 1 | Argument type: String<br>
`addLabel("labelId")` - Adds label on screen by id. Argument count: 1 | Argument type: String<br>
`addCircleRect(10.0, 30.0, 100.0, 300.0, 4.0, 0x000000)` - Adds circle to screen. Argument explanation:<br>
1 - X<br>
2 - Y<br>
3 - X1<br>
4 - X2<br>
5 - Color<br>
Argument count: 5 | Argument type: Double, Double, Double, Double, Integer<br>
`getWidth()` - Returns GUI width. Argument count: 0 | Argument type: void<br>
`getHeight()` - Returns GUI height. Argument count: 0 | Argument type: void<br>
`getMouseX()` - Returns mouse X. Argument count: 0 | Argument type: void<br>
`getMouseY()` - Returns mouse Y. Argument count: 0 | Argument type: void<br>
`createButton("buttonId", "texture", 100.0, 100.0, 128.0, 64.0, "Button Display Name", () => {})` - Creates button. Argument explanation:<br>
1 - Id<br>
2 - Texture<br>
3 - X<br>
4 - Y<br>
5 - Width<br>
6 - Height<br>
7 - Button Text<br>
8 - On Click Actions<br>
Argument count: 8 | Argument type: String, String, Double, Double, Double, Double, String, BaseFunction<br>
`createLabel(100.0, 100.0, 100.0, 20.0, "Text", 10.0, true)` - Creates label. Argument explanation:<br>
1 - X<br>
2 - Y<br>
3 - Width<br>
4 - Height<br>
5 - Text<br>
6 - Size<br>
7 - Centred<br>
Argument count: 7 | Argument type: Double, Double, Double, Double, String, Double, Boolean<br>
`render()` - Renders current GUI. Argument count: 0 | Argument type: void<br>
`close()` - Closes all GUI's. Argument count: 0 | Argument type: void<br>
`setCloseOnEsc(true)` - Changes GUI should close on escape key setting. Argument count: 1 | Argument type: Boolean<br>
`addImage("path", 100.0, 100.0, 512.0, 256.0, true)` - Adds image. Argument explanation:<br>
1 - Image path<br>
2 - X<br>
3 - Y<br>
4 - Width<br>
5 - Height<br>
6 - Centred<br>
Argument count: 6 | Argument type: String, Double, Double, Double, Double, Boolean<br>
`renderBackground(true)` - Should we render GUI background. Argument count: 1 | Argument type: Boolean<br>
`setCursorPos(100, 100)` - Sets cursor position on X - 1-st argument, Y - 2-nd argument. Argument count: 2 | Argument type: Integer, Integer<br><br>

# Overlays<br>
(6.0-Beta+ only)<br>

`var overL = overlay.create('some_id', 1)` - Creates overlay gui builder. 2-nd argument is render mode.<br><br>

## Render mode:<br>
* 0 - Render everywhere
* 1 - Render only in world
* 2 - Render not in world<br><br>

`overL.addLabel(overL.createLabel(100.0, 100.0, 100.0, 100.0, 'Hello World!', 10, true))` - Adds label.<br><br>

`overL.addItem(item.itemStack('minecraft:diamond', 12, '{}'), 100, 200)` - Adds item to screen.<br><br>

`overL.addImage('path', 100, 100, 200, 200, true)` - Adds image. Argument explanation:<br>
1. Path - String<br>
2. X - Integer<br>
3. Y - Integer<br>
4. Width - Integer<br>
5. Height - Integer<br>
6. Centered - Boolean.<br><br>

`overL.addMob('mobId', 100.0, 100.0, 90.0)` - Adds mob to screen. Argument explanation:<br>
1. Mob Id - String<br>
2. X - Double<br>
3. Y - Double<br>
4. Size - Double.<br><br>

`overL.addCircleRect(10.0, 30.0, 100.0, 300.0, 4.0, 0x000000)` - Adds circle to screen. Argument explanation:<br>
1. X - Double<br>
2. Y - Double<br>
3. X1 - Double<br>
4. X2 - Double<br>
5. Color - Integer.<br><br>

`overL.onGuiTick(() => {/*actions on tick*/})` - Adds onTick actions.<br><br>

`overL.setOnRender(() => {/*actions on render*/})` - Adds onRender actions.<br><br>

`overL.render()` - Renders overlay.<br><br>

`overL.enable()` - Enables overlay.<br><br>

`overL.disable()` - Disables overlay.<br><br>

`overL.remove()` - Removes overlay.<br><br>

`overL.close()` - Closes overlay.<br><br>

`overL.getWidth()` - Returns screen width.<br><br>

`overL.getHeight()` - Returns screen height.<br><br>

`overL.getMouseX()` - Returns mouse X.<br><br>

`overL.getMouseY()` - Returns mouse Y.<br><br>