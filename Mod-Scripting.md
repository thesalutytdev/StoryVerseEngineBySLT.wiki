# Tabs<br>
`tab.create('script_tab', 'minecraft:diamond', true, true)` - Creates tab with name as first argument, icon as second, hasSearch attribute as third and canScroll as fourth argument. Argument count: 4 | Argument type: String, String, Boolean, Boolean<br><br>
`tab.create('script_tab', true, true)` - Creates tab with name as first argument, hasSearch attribute as second and canScroll as third argument. Argument count: 3 | Argument type: String, Boolean, Boolean<br><br>
`tab.setBackGroundImage('script_tab', 'image_in_mod_path')` - Sets image background image with tab as first and image as second argument. Argument count: 2 | Argument type: String, String<br><br>
`tab.hideScroll('script_tab')` - Hides scroll widget from tab. Argument count: 1 | Argument type: String<br>

***
# Blocks<br>
`block.create('block_name', 'script_tab', 'stone', 2, true, 'PICKAXE', 1, 1)` - Creates block. Argument explanation:<br>
1. Name - String<br>
2. Tab ID - String<br>
3. Material - String<br>
4. Harvest Level - Integer<br>
5. Requires tool - Boolean<br>
6. Tool Type - String<br>
7. Hardness And Resistance - Double<br>
8. Light Level - Integer<br>
Argument count: 8 | Argument type: String, String, String, Integer, Boolean, String, Double, Integer<br><br>

`block.create('block_name', 'stone', 2, true, 'PICKAXE', 1, 1)` - Creates block. Argument explanation:<br>
1. Name - String<br>
2. Material - String<br>
3. Harvest Level - Integer<br>
4. Requires tool - Boolean<br>
5. Tool Type - String<br>
6. Hardness And Resistance - Double<br>
7. Light Level - Integer<br>
Argument count: 7 | Argument type: String, String, Integer, Boolean, String, Double, Integer<br><br>

## Example: <br>


***
# Items<br>

`item.create('cool_item', 16, 'script_tab')` - Creates item with name as first, max stack size as second and tab as third argument. Argument count: 3 | Argument type: String, Integer, String<br><br>

`item.foodItem('cool_food_item', 16, 'script_tab', true, 1, true, true, 1.0)` - Creates food item. Argument explanation:<br>
1. Name - String<br>
2. Max Stack Size - Integer<br>
3. Tab - String<br>
4. Is Fast - Boolean<br>
5. Nutrition - Integer<br>
6. Always Eat - Boolean<br>
7. Is Meat - Boolean<br>
8. Saturation Modifier - Double<br>
Argument count: 8 | Argument type: String, Integer, String, Boolean, Integer, Boolean, Boolean, Double<br><br>

`item.usableItem('cool_usable_item', 16, true, 'RARE', 'script_tab', () => {})` - Creates usable item. Argument explanation:<br>
1. Name - String<br>
2. Max Stack Size - Integer<br>
3. Is Fire Resistant - Boolean<br>
4. Rarity - String<br>
5. Tab - String<br>
6. Action On Use - BaseFunction<br>
Argument count: 6 | Argument type: String, Integer, Boolean, String, String, BaseFunction<br><br>

`item.armorItem('cool_armor_item', 1, 'diamond', 'script_tab', 'chest', true, true)` - Creates armor item. Argument explanation:<br>
1. Name - String<br>
2. Max Stack Size - Integer<br>
3. Armor material - String<br>
4. Tab - String<br>
5. Slot - String<br>
6. Is Fire Resistant - Boolean<br>
7. Set No Repair - Boolean<br>
Argument count: 7 | Argument type: String, Integer, String, String, String, Boolean, Boolean<br><br>

`item.register("cool_item")` - Registers the item. Argument count: 1 | Argument type: String<br>

***
# Armor materials<br>
`var material = armorMaterial.create('cool_armor_material') // Creates material`<br>
`material.setDurabilityForSlot('chest', 2000) // Sets durability for slot`<br>
`material.setDefenseForSlot('chest', 8) // Sets defense for slot`<br>
`material.setEnchantmentValue(10) // Changes enchantment value`<br>
`material.setEquipSound('storyverse:fire-in-the-hole') // Sets equip sound`<br>
`material.setToughness(1.0) // Sets toughness`<br>
`material.setKnockbackResistance(1.0) // Sets knockback resistance`<br>
`material.setRepairIngredient(item.itemStack('minecraft:diamond', 1, '{}')) // Sets repair ingredient`<br>
`material.build() // Builds material`<br><br>


***
# Commands<br>
<br>
!! **WARINING** !!<br>
This feature is only accessible from 5.8-Beta or higher.<br><br>

`commands.createGeneralCommand('command-name', () => {/*actions on command execution*/})` - Crates command. Argument count: 2 | Argument type: String, BaseFunction<br><br>

`commands.addNested('general-command-name', 'nest-name', () => {/*actions on command execution*/})` - Adds an command argument to general command. Argument count: 3 | Argument type: String, String, BaseFunction<br><br>

`command.execute()` - Executes command. This function was made for using in Java code(like one bellow), but you can use them too. Argument count: 0 | Argument type: void<br><br>

`command.executeNested()` - Executes nested command. Argument count: 0 | Argument type: void<br><br>

`command.addPermissionLevel(4)` - Adds permission level to **current** command. Argument count: 1 | Argument type: Integer<br><br>

## Example: <br>

`command.createGeneralCommand("nice", () => {sound.playSound('storyverse:fire-in-the-hole', 1, 1)}).addPermissionLevel(4)` <br><br>

***
# KeyBinds <br>

(6.0-Beta+)<br>

`bind.create('name', 75, 'keylist.storyverse', 'keyboard', () => {/*on press*/})` - Creates keybind. Argument explanation:<br>
1. Name - String<br>
2. Key Code - Integer<br>
3. Key List - String<br>
4. Type - String(Types: 'keyboard', 'mouse' - Not Work!)<br>
5. On Press - BaseFunction.<br>
Argument count: 5 | Argument type: String, Integer, String, String, String, BaseFunction<br><br>

## Example:<br>

`bind.create('eee', 44, 'keylist.storyverse', 'keyboard', () => {sound.playSound('storyverse:fire-in-the-hole', 1, 1)})`<br><br>


***
# Enchantments:<br>

(6.0-Beta+)<br>

`var ench = enchant.create('cool_enchant')` - Creates enchantment builder instance and puts into variable to continue interaction with it<br><br>

`ench.setMaxLevel(3)` - Sets previously created enchantment max level<br><br>

`ench.setRarity('common')` - Sets enchantment rarity.<br><br>

## Rarities:<br>
* common
* uncommon
* rare
* epic (or very-rare)<br><br>


`ench.setType('trident')` - Sets enchantment type.<br><br>

## Types:<br>
* weapon
* armor
* armor-feet
* armor-legs
* armor-chest
* armor-head
* crossbow
* bow
* fishing-rod
* trident
* vanishing
* breakable
* digger
* wearable<br><br>

`ench.setSlots(["off-hand"])` - Sets enchantment slots.<br><br>

## Slots:<br>
* head
* chest
* legs
* feet
* off-hand (or offhand)<br><br>

`ench.setOnAttack((attacker, target, level) => {})` - Not necessary. Sets on attack actions. BaseFunction Arguments explanation:<br>
1. Attacker - MobController<br>
2. Target - MobController<br>
3. Enchantment Level - Integer<br><br>

`ench.setOnHurt((target, attacker, level) => {})` - Not necessary. Sets on hurt actions. BaseFunction Arguments explanation:<br>
1. Targer - MobController<br>
2. Attacker - MobController<br>
3. Damage - Integer<br><br>

`ench.setOnTick((level) => {})` - Not necessary. Sets on attack actions. BaseFunction Argument explanation:<br>
1. Enchantment Level - Integer<br><br>

`ench.addIncompatible('minecraft', 'efficiency')` - Not necessary. Adds incompatible enchantment.<br><br>

`ench.build()` - Builds and registers enchantment.