# Commands
Here you will find every NewAmazingluckyBlocks command with its usage.
Every command can be used with `/alb` or `/nalb`. In this wiki section `/alb` will be used.

## /alb
Shows plugin info (including plugin version)

## /alb help \<page\>
Shows the plugin help page `page` (`page` is a number)

## /alb reload
Reloads the config and the language files

## /alb give
Opens the GiveMenu to give wands and objects to players

### /alb give wands [player] [amount]
Gives every wand to the player `player` with `amount` units of each one.
<br>If the player argument is not specified, the target player will be the player that executes the command.
<br>If the amount argument is not specified, an amount of 1 will be selected.

### /alb give objects [player] [amount]
Same as the previous command, but with every object.

### /alb give luckyblocks [player] [amount]
Same as the previous command, but with every LuckyBlockType.

### /alb give luckytool [player] [amount]
Same as the previous command, but with the LuckyTool.

### /alb give \<item_name\> [player] [amount]
Same as the previous command, but with the item `item_name`.
This `item_name` can be any wand, object or LuckyBlockType.
<br>For example: `/alb give hook_bow 5` gives you 5 hook bows

## /alb worlds
Opens the world configuration menu to enable or disable Lucky blocks and special items in each world.

### /alb worlds list
Shows a list with the current enabled/disabled worlds.

### /alb worlds set \<world\> \<state\>
Sets the state of the world `world` to `state`. Valid states are `enabled` and `disabled`

## /alb loadSchematic \<name\>
Loads the schematic file `name` from the schematics folder of NewAmazingLuckyBlocks into your clipboard.
<br>You need to have installed [WorldEdit](https://dev.bukkit.org/projects/worldedit) in order to use this command.

## /alb saveSchematic \<name\>
Saves your clipboard into the schematic file `name` that will be saved in the schematics folder of NewAmazingLuckyBlocks.
<br>You need to have installed [WorldEdit](https://dev.bukkit.org/projects/worldedit) in order to use this command.

## /alb removeSchematic \<name\>
Removes the schematic file `name` from the schematic folder of NewAmazingLuckyBlocks.

# Permissions
Every permission in NewAmazingLuckyBlocks starts with `amazinglb`. However, you can modify all of them.

Permission list:

* amazinglb.reload --> Reload permission
* amazinglb.update --> Updater-message permission
* amazinglb.givemenu --> Permission to open the GiveMenu
* amazinglb.give.wands --> "/alb give wands" permission
* amazinglb.give.objects --> "/alb give objects" permission
* amazinglb.give.luckyblock --> "/alb give luckyblock" permission
* amazinglb.give.luckytool --> "/alb give luckytool" permission
* amazinglb.give.otheritems --> "/alb give <item_name>" permission
* amazinglb.randomblock --> "/alb randomblock" permission
* amazinglb.menu --> "/alb menu" and "/alb return" permission
* amazinglb.tabcompleter --> Permission to use NewAmazingLuckyBlocks TAB completer
* amazinglb.worlds --> Permission to manage NewAmazingLuckyBlocks worlds
* amazinglb.schematic --> Permission to use schematic commands
* amazinglb.wands.WAND --> Permission for using the wand `WAND`. Can be enabled and disabled. Disabled by default
* amazingly.objects.OBJECT --> Permission for using the object `OBJECT`. Can be enabled and disabled. Disabled by default
* amazingly.lucky_tool --> Permission for using the LuckyTool. Can be enabled and disabled. Disabled by default