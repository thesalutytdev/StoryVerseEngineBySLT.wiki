# Event types<br>
 * sleep<br>
 * message<br>
 * block_break<br>
 * block_interact<br>
 * dimension_change<br>
 * block_place<br>
 * item_dropped<br>
 * player_respawned<br>
 * key_pressed<br>
 * item_pickup<br>
 * item_crafted<br>
 * item_smelted<br>
 * block_exploded<br>
***
# How To Use In Scripts<br>
`event` - scope name(`event.functionName(arguments)`)<br>
`addEventListener("sleep", () => {player.sendMessage("Good night!")` - Adds event listener. Argument count: 2 | Argument type: String, BaseFunction.<br>
`removeEventListener("sleep")` - Removes event listener. Argument count: 1 | Argument type: String.<br>
`runEvent("sleep")` - Runs event. Argument count: 1 | Argument type: String.<br>
`getLastMessage()` - Returns last chat message received. Shortcut: `getMsg()`. Argument count: 0 | Argument type: void.<br>
`getLastPlayerSlept()` - Returns last player slept. Argument count: 0 | Argument type: void.<br>
`getLastBlockBroken()` - Returns last block broken. Argument count: 0 | Argument type: void.<br>
`getLastBlockInteracted()` - Returns last block interacted. Argument count: 0 | Argument type: void.<br>
`getLastBlockInteractedName()` - Returns last block interacted name. Argument count: 0 | Argument type: void.<br>
`getLastBlockPos()` - Returns last block placed BlockPos. Argument count: 0 | Argument type: void.<br>
`getLastBlockPlaced()` - Returns last block placed. Argument count: 0 | Argument type: void.<br>
`getLastBlockPlacedName()` - Returns last block placed name. Argument count: 0 | Argument type: void.<br>
`getLastDimensionNew()` - Returns player's new dimension. Argument count: 0 | Argument type: void.<br>
`getLastDimensionOld()` - Returns last player's dimension. Argument count: 0 | Argument type: void.<br>
`getLastItemDropped()` - Returns last item dropped. Argument count: 0 | Argument type: void.<br>
`getLastPlayerRespawned()` - Returns last player respawned. Argument count: 0 | Argument type: void.<br>
`getLastKeyPressed()` - Returns last key pressed. Argument count: 0 | Argument type: void.<br>
`getLastItemPickup()` - Returns last item pickup. Argument count: 0 | Argument type: void.<br>
`getLastItemCrafted()` - Returns last item crafted. Argument count: 0 | Argument type: void.<br>
`getLastItemSmelted()` - Returns last item smelted. Argument count: 0 | Argument type: void.<br>
`clear()` - Clears event list. Argument count: 0 | Argument type: void.<br>
`getLastExplodedPos()` - Returns last explosion pos. Argument count: 0 | Argument type: void.<br>