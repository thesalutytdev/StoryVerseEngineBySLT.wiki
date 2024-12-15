# How to add trades?
Firstly create mob. Then<br>
`trader.init('mobId')`<br>
To add trade items you need to:<br>
`var trader_npc = trader.init('mobId')`<br>
`trader_npc.addTrade(item.itemStack("minecraft:diamond", 12, "{}"), item.itemStack("minecraft:diamond", 12, "{}"), item.itemStack("minecraft:diamond", 12, "{}"), 100, 100)` - Argument explanation:<br>
1 - First cost item<br>
2 - Second cost item<br>
3 - Sell item<br>
4 - Max uses
5 - Xp<br>

# Other settings
`var trader_npc = trader.init('mobId')`<br>
`trader_npc.showProgressBar(true)` - This will show progress bar<br>
`trader_npc.setName('Mysterious trader!')` - This will set trader name<br>
`trader_npc.open('player')` - This would open trades to player