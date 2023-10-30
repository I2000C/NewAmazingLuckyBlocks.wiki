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
Same as the previous command, but with every [LuckyBlock type](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Introduction-to-custom-outcomes-and-lucky-block-types#luckyblock-types).

### /alb give luckytool [player] [amount]
Same as the previous command, but with the LuckyTool.

### /alb give \<item_name\> [player] [amount]
Same as the previous command, but with the item `item_name`.
This `item_name` can be any wand, object or LuckyBlockType.
<br>For example: `/alb give hook_bow 5` gives you 5 hook bows.
<br>This can also be used to give concrete LuckyBlock types using their [identifier](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/LuckyBlock-types-editor).

## /alb take
Removes the items that [/alb give](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Commands-and-permissions#alb-give) gives

### /alb take all [player] [amount]
Removes _amount_ of NALB SpecialItems from player's inventory.

### /alb take wands [player] [amount]
Same as [/alb take all](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Commands-and-permissions/_edit#alb-take-all-player-amount) but with wands only.

### /alb take objects [player] [amount]
Same as [/alb take all](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Commands-and-permissions/_edit#alb-take-all-player-amount) but with objects only.

### /alb take luckyblocks [player] [amount]
Same as [/alb take all](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Commands-and-permissions/_edit#alb-take-all-player-amount) but with LuckyBlocks only.

### /alb take <special_item> [player] [amount]
Same as [/alb take all](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Commands-and-permissions/_edit#alb-take-all-player-amount) but with the SpecialItem <special_item> only.

## /alb luckyEvent [luckyBlockType] [player]
Executes a LuckyBlock event at a Player's location as if a LuckyBlock was broken by the specified player.
<br>If no lLuckyBlock type is specified, a random one will be chosen.
<br>If no player is selected, the LuckyBlock event will occur at your location.

## /alb worlds
Opens the world configuration menu to enable or disable Lucky blocks and special items in each world.
<br>![worlds_menu](https://user-images.githubusercontent.com/29607352/215266689-708c1bcf-ad15-4edc-a638-eaa1f480ba4d.png)

<br>You can click on a world to add/remove it to/from the worlds list.
<br>If you click on <u>**Add all worlds to the list**</u>, all worlds will be added to the worlds list.
<br>If you click on <u>**Remove all worlds from the list**</u>, all worlds will removed from the worlds list.
<br>If you click on <u>**Toggle all worlds**</u>, all worlds will be toggled
<br>(worlds in the list will be removed and worlds that aren't in the list will be added to it).
<br>If you click on <u>**Current list mode**</u>, you will change the list mode of the worlds list.
<br>There are 3 modes: DISABLED, WHITELIST and BLACKLIST:
<br>![worlds_menu_disabled](https://user-images.githubusercontent.com/29607352/215267019-82c469b4-328d-4dce-9ae2-0135b85bf2c9.png)
<br>![worlds_menu_whitelist](https://user-images.githubusercontent.com/29607352/215267021-77394c99-61c9-467b-83ad-9726cc1c609e.png)
<br>![worlds_menu_blacklist](https://user-images.githubusercontent.com/29607352/215267026-0919c201-9b03-4135-bb77-f3658ce03b44.png)
<br>If you click on <u>**Exit**</u>, the menu will close.
<br>NOTE: All changes in this menu are saved automatically.

### /alb worlds list
Shows a list with the current enabled/disabled worlds.

### /alb worlds add \<world\>
Adds the world `world` to the worlds list

### /alb worlds delete \<world\>
Deletes the world `world` from the worlds list

### /alb worlds changeListMode
Changes the list mode of the worlds list between DISABLED, WHITELIST and BLACKLIST.

## /alb clear
Removes all placed LuckyBlocks.
Note that this cannot remove LuckyBlocks placed with old versions of the plugin (< 3.0.0_34) or with other LuckyBlock plugins.

### /alb clear \<world\>
Removes all placed LuckyBlocks in the world `world`.

## /alb loadSchematic \<name\>
Loads the schematic file `name` from the schematics folder of NewAmazingLuckyBlocks into your clipboard.
<br>You need to have installed [WorldEdit](https://dev.bukkit.org/projects/worldedit) in order to use this command.

## /alb saveSchematic \<name\>
Saves your clipboard into the schematic file `name` that will be saved in the schematics folder of NewAmazingLuckyBlocks.
<br>You need to have installed [WorldEdit](https://dev.bukkit.org/projects/worldedit) in order to use this command.

## /alb removeSchematic \<name\>
Removes the schematic file `name` from the schematic folder of NewAmazingLuckyBlocks.

## /alb randomblocks \<rad_x\> \<rad_y\> \<rad_z\> \<number_of_blocks\> \<floating_blocks\> [player]
Places random LuckyBlocks around the player `player`.
<br>If no player is specified, the player which executes the command will be used instead.
<br>`rad_x` is the radius along the X axis.
<br>`rad_y` is the radius along the Y axis.
<br>`rad_z` is the radius along the Z axis.
<br>&nbsp;&nbsp;to delimite the area in which LuckyBlocks can be generated.
<br>`number_of_blocks` is the number of LuckyBlocks that will be generated.

`floating_blocks` is the generation mode.
<br>&nbsp;&nbsp;It can be `true`, `false` or `force`

#### floating_blocks = true
Generated LuckyBlocks will be generated and placed in any block in the selected area (including air blocks or existing blocks).

#### floating_blocks = false
Generated LuckyBlocks will be generated in any block.
<br>However, they will be moved along the Y-axis to reach a safe location (not floating and not replacing existing blocks).
<br>If you select this option, there might be a number of LuckyBlocks that will not be placed.

#### floating_blocks = force
The area is pre-scaned before generating LuckyBlocks to only generate LuckyBlocks in safe locations.
<br>This method usually places the number of blocks specified in `number_of_blocks`, but it can
<br>take more time in order to place the LuckyBlocks.
<br>Besides, this method is really interesting to generate LuckyBlocks in areas where there are lots of air blocks
<br>and few solid blocks like **SkyWars maps**.

## /alb menu
Opens the LuckyBlocks menu in which you will be able to create your own LuckyBlock types and LuckyBlock outcome packs.
More info in the [LuckyBlocks menu section](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/LuckyBlocks-menu) of the wiki.

## /alb return
Reopens the previusly opened menu without losing data.

## /alb getSkull \<skullID\>
Gives you a head with the texture `skullID`.
In order to get the `skullID` parameter, go to the [HeadTextures section](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/HeadTextures) of the Wiki.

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
* Commands.LuckyEvent-permission --> "/alb luckyEvent" permission
* amazinglb.randomblock --> "/alb randomblock" permission
* amazinglb.menu --> "/alb menu" and "/alb return" permission
* amazinglb.tabcompleter --> Permission to use NewAmazingLuckyBlocks TAB completer
* amazinglb.worlds --> Permission to manage NewAmazingLuckyBlocks worlds
* amazinglb.schematic --> Permission to use schematic commands
* amazinglb.getskull --> "/alb getSkull" permission
* amazinglb.clear --> "/alb clear" permission
* amazinglb.wands.WAND --> Permission for using the wand `WAND`. Can be enabled and disabled. Disabled by default
* amazingly.objects.OBJECT --> Permission for using the object `OBJECT`. Can be enabled and disabled. Disabled by default
* amazingly.lucky_tool --> Permission for using the LuckyTool. Can be enabled and disabled. Disabled by default