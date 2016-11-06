# General Info
Items consist of icon and a number of fields in items data files. 

Icons could be anywhere in the game folder since you have to set the path manually anyway, though we have a special folder for them, game/content/items. We only support pngs and jpgs, though pngs are better since they have transparency which is very useful for icons.

Items data files located in game/content/db, must start with "items_" part and have json extension.
We have several jsons to separate items of various types, but in fact it doesn't matter where you add them.

Most items can only be equipped. Consumables can be used once and then disappear. Misc items can be equipped but will work once per mtemp days (turns), with other effects based on items fields.

## General Fields
- id: a unique identifier that also serves as item name shown in the gui.
- desc: a short arbitrary description.
- icon: path to the icon used by item, including icon name and extension. Should be inside the game folder.
- price: item's price in gold. Even if you can't buy it anywhere, it still used as a base value when you sell it.
- sex: could be male, female or unisex. Shows whether only MC (main character), girls or anyone could use or equip the item.
- chance: the chance to find this item in shops or during exploration.
- badness: the higher the value, the less the chance that characters will buy this item in shops when they see it. Goes from 0 to 100.
- eqchance: the higher, the more chance that the item will be equipped or used by character if she has it in her inventory.
- hidden: whether item's properties are visible in gui or not. Can be true or false.
- infinite: whether the item is infinite in stock when you find it in shops or not. Can be true or false.
- slot: where this item could be equipped (or used). Can be body, wrist, weapon, smallweapon, ring, misc, loot, resources, head, feet, consumable, cape or amulet.
- type: field helps to sort out items based on their options. More info will be there once we will have autoequipment/autobuying systems again.
- mod/min/max: bonus or penalty to the current/min/max stat value.
- mod_skills: bonus or penalty to skills.
- addtraits: adds traits.
- removetraits: removes them.
- locations: places (like shops) where you can find the item.
- goodtraits/badtraits: good and bad traits for AI when it decides if it wants the item or not.

## Special Fields
Consumables and miscs have special fields.



Consumables:
- cblock: how many days (turns) should pass before you can use such an item again after you used it once.
- add_be_spells: adds spells to character spellbook.


Miscs:
- statmax: the max value of stat (ANY stat) which you can achieve using the item.
- mreusable: whether the same character can use the item more than once.
- mdestruct: whether the item will be destroyed after used once or it can be used infinitely.
- mtemp: the number of turns that have to pass before the item will work.

## Gifts and Loot
Special items that cannot be used directly. You can only sell loot, and you can sell gifts or give them to characters to increase disposition.
Gifts have special fields.
- dismod: base disposition change without any modifiers.
- traits: list of modifiers for traits.
- occupations: list of modifiers for general occupations.
