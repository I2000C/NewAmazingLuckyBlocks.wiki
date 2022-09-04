In this menu, you can select the type of the new reward.

![rewards_types](https://user-images.githubusercontent.com/29607352/188323114-8108ae93-f4b4-4b0d-8161-47e271c4ab31.png)

If you click on <u>**Back**</u>, you will return to the [rewards list menu](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Rewards-list).
<br>If you click on a reward type, you will go to the specified submenu to create a reward of that type.

Here is a description of each reward type:
### Item rewards
Uses an item from creative mode as source. Then, you can edit its amount, name, lore, durability and enchantments.
<br>Besides, if it's a potion, you can modify its effects, potion color and splash type; if it's a colorable item, you can modify its color and if it's a head, you can change its texture.
<br>Note1: Colorable items are leather armor items.
<br>Note2: In order to change the texture correctly when using a head, you need to change its durability to **3** in **legacy minecraft versions** (1.8 to 1.12).

Example with a diamond sword with custom name and enchantments:

![item_reward](https://user-images.githubusercontent.com/29607352/182363812-1cee47d0-a08d-4618-9cb1-51a356f20fae.gif)

### Command rewards
Executes a command from the player or from the Console.
<br>When you write the command, it shouldn't contain the first '/'.
<br>You can use %player% to use player's name,
<br>%x% %y% %z% to use its coordinates or %bx% %by% %bz% to use the coordinates of the LuckyBlock.

Example with the command `/say Player %player% [%x% %y% %z%] broke a LuckyBlock in [%bx% %by% %bz%]` executed from Console:

![command_reward](https://user-images.githubusercontent.com/29607352/182365724-85b971df-0584-490c-aeb8-4365913f1e38.gif)

### Entity rewards
Summons an entity with optional custom name, effects, equipment and offset.

Example with a skeleton called **Custom skeleton**,
<br>with full diamond armor (including diamond sword),
<br>with speed 5 effect and with an offset of [0, 2, 0].
<br>Besides its helmet will be a pumpkin block.

![entity_reward](https://user-images.githubusercontent.com/29607352/182369699-b806882b-edc8-4bd7-84fc-781383eeeb3b.gif)

### Entity tower rewards
Summons a tower of entities.
These entities must exist as **Entity Rewards**.
<br>You can clone entity rewards in the [rewards list menu](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Rewards-list) to create lots of entities in few seconds.

Example with 3 custom skeletons of the previous example:

![entity_tower_reward](https://user-images.githubusercontent.com/29607352/182372921-a4c998f0-ea9b-4e53-8314-b34ae2e64614.gif)

### Firework rewards
Spawns a number of fireworks with certain power,
<br>with (or without) trail, with (or without) flicker
<br>with a concrete firework type,
<br>with custom primary colors and custom fade colors.

Example with 2 fireworks, power=1, trail=true, flicker=true, type=BALL_LARGE,
<br>color_list=[0x33CC33 (light green), 0x009999 (cyan)] and fade_color_list=[0xFF0000 (red), 0x00FFFF (yellow)]:

![firework_reward](https://user-images.githubusercontent.com/29607352/182375521-8b035a5c-5eb2-4c90-aa1d-286e594e9b64.gif)

### Sound rewards
Plays a concrete sound to the player with certain volume and pitch.
<br>There is no example of this reward due to obvious reasons.

### Structure rewards
Pastes a schematic file at the location of the player (or the LuckyBlock).
<br>You can choose wether or not replace existing blocks
<br>and wether or not place the air blocks of the shematic.
<br>Note1: You need WorldEdit to use this reward type. More info in [Shematic management](https://github.com/I2000C/NewAmazingLuckyBlocks/wiki/Dependencies#schematic-management)
<br>Note2: In minecraft legacy versions (1.8 to 1.12) the schematic files have the _.schematic_ extension.
<br>In minecraft no-legacy versions (1.13 or above) the schematic files have the _.schem_ extension.
<br>Moreover, you can use _.schematic_ files in minecraft no-legacy, but you can't use _.schem_ files in minecraft legacy versions.

Example with a file called "pyramid.schematic"
<br>without placing air blocks,
<br>without replacing existing blocks
<br>and using the location of the lucky block:

![structure_reward](https://user-images.githubusercontent.com/29607352/182393082-10603db8-1d1d-4359-a29e-dbf62da67dfb.gif)

### Block rewards
Places a block of certain material around the LuckyBlock (or the player) with a concrete offset.
<br>You can specify if the block will be a falling block or not.

Example with a falling obsidian block placed 2 blocks above the LuckyBlock:

![block_reward](https://user-images.githubusercontent.com/29607352/182395235-d369fc0c-065d-4597-a62c-ceaa84f591ff.gif)

### Lightning rewards
Strikes a lightning around the LuckyBlock (or the player) with a concrete offset.
<br>You can specify if it will cause or not damage to nearby entities.

Example using the location of the LuckyBlock with an offset of 0 and without causing damage:

![lightning_reward](https://user-images.githubusercontent.com/29607352/182396703-2948dab0-b2f0-41f8-a8a4-472c36228a84.gif)

### Dark hole rewards
Generates a hole in the ground.
<br>You can modify the depth, radius and ticks between each hole layer.
<br>Besides you can choose if the hole squared or not.
<br>Note: You can choose **unlimited depth** by changing depth to a negative number.
<br>When choosing unlimited depth, the hole will stop at coordinate Y=0.

Example with a dark hole with depth=10, radius=2.0, ticks_between_blocks=5 and squared=false:

![dark_hole_reward](https://user-images.githubusercontent.com/29607352/182398324-5314e0b4-465c-4ea1-94d0-b3580eb6151f.gif)

### Mini volcano rewards
Generates a mini volcano on the ground.
<br>You can modify the height, the ticks between each volcano layer,
<br>the base material, the lava material,
<br>wether it is squared or not and wether or not to throw blocks.
<br>Note1: lava material can only be lava or water.
<br>Note2: If throw_blocks is true, the mini volcano will throw netherrack falling blocks
<br>that will convert into lava material when they touch the ground.

Example with height=4, ticks_between_blocks=20,
<br>base_material=ICE, lava_material=LAVA,
<br>squared=false, throw_blocks=false:

![mini_volcano_reward](https://user-images.githubusercontent.com/29607352/182403479-e6ed0132-cf1d-49c4-b534-30a2cfe0c6a0.gif)

### Message rewards
Sends a message to the player.
<br>You can select the title and the subtitle of the message.
<br>Besides, you can select the message type: TITLE, ACTION_BAR or CHAT.
<br>Note1: The subtitle is only used when the message type is **TITLE**.
<br>Note2: You can use the same placeholders than in command rewards.

Example with title="&eHi %player%",
<br>subtitle="&6you are in %x% %y% %z%" and
<br>message_type=TITLE:

![message_reward](https://user-images.githubusercontent.com/29607352/182405536-18687c4f-4751-4f89-9a0f-2fbd6ecdc504.gif)

### Effect rewards
Gives certain effect to player.
<br>You can choose a potion effect or **CLEAR_EFFECTS**.
<br>If you choose a potion effect, you can modify its duration, amplifier,
<br>wether or not it is ambient and wether or not to show particles.
<br>If you choose **CLEAR_EFFECTS**, all active potion effects of the player will be removed.
<br>Note: The field _is_ambient_ "Makes potion effect produce more, translucent, particles." according to the [spigot javadoc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffect.html#isAmbient()).

Example with the potion effect **SPEED**, duration=30s, is_ambient=false and show_particles=true:

![effect_reward](https://user-images.githubusercontent.com/29607352/182408941-755cc033-7ed6-473a-93e2-668b1d4b3b32.gif)

### Explosion rewards
Generates an explosion at the location of the LuckyBlock.
<br>You can choose the explosion power (4 is regular TNT),
<br>wether or not generate fire and wether or not break blocks.

Example with power=4, generate_fire=true and break_blocks=false:

![explosion_reward](https://user-images.githubusercontent.com/29607352/182410317-ccbcba15-3e84-45fb-b818-6d24c9f8f1bf.gif)

### Block Replacing Sphere (BRS) rewards
Generates a sphere that will replace any solid / liquid block by blocks in a list.
<br>You can modify the list of materials,
<br>the min radius, the max radius,
<br>the ticks between layers,
<br>wether or not replace liquid blocks and
<br>use the LuckyBlock location or the player location as source location.
<br>Note: to add materials to the list, you need to left-click on them in your inventory.
<br>You can add a material any number of times.
<br>To remove it from the list, right-click on it.

Example with sphere materials list=[COAL_OREx1, DIAMOND_OREx1, EMERALD_OREx1, GOLD_OREx1, IRON_OREx1, LAPIS_OREx1, REDSTONE_OREx1],
<br>replace_liquids=false,
<br>min_radius=0,
<br>max_radius=6 and
<br>ticks_between_layers=5:

![block_replacing_sphere_reward](https://user-images.githubusercontent.com/29607352/182423701-39421aa5-1d51-4324-b23a-8623fa430d6a.gif)

### Trap rewards
Creates a pressure plate that when a player activates it, it will execute a concrete outcome.
<br>You can choose the pressure plate material,
<br>the pressure plate item name and
<br>the outcome to execute.

Example with pressure_plate_material=STONE_PLATE,
<br>name="&8Dark hole trap" and
<br>trap_outcome=default_pack.yml/50:

![trap_reward](https://user-images.githubusercontent.com/29607352/182428576-ba488aa7-661c-4ad8-8ea3-5d3acffe1b22.gif)

### Teleport rewards
Teleports the player to a certain location.
<br>This location can be relative to Player, relative to LuckyBlock or absolute.
<br>In case of absolute location, you can configure the target world.

Example with a location above 10 blocks from the LuckyBlock location:

![teleport_reward](https://user-images.githubusercontent.com/29607352/188323426-79bcead2-45a7-47d7-911b-bb3896e46676.gif)


### SquidExplosion rewards
Spawns a squid that will explode in few seconds.
<br>When it explodes, it will give nearby entities custom potion effects.

Example with 5 seconds, radius=5 and effects=BLINDNESS with duration 5 and amplifier 10:

![squid_explosion_reward](https://user-images.githubusercontent.com/29607352/188324053-dc1cfdb6-9115-48dc-997a-8e282e1d6393.gif)


[Go to top of page](#)