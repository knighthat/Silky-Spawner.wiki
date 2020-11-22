# _**```Description```**_
Main ability is to pick up a spawner with enchantment (**CustomEnchantment** or **SilkTouch**).\
But there are few more features that you may need below. Check it out!

# _**```How To Download/Install```**_
Please visit [**_THIS_**](https://github.com/knighthat/Silky-Spawner/wiki/Download-Install) site for more infomation

# _**```Examples```**_
+ [config.yml](https://pastebin.com/QZ58RgTe)
+ [message.yml](https://pastebin.com/bwNjpTfr)
+ [guisconfig.yml](https://pastebin.com/bwNjpTfr)
+ [mobs.yml](https://pastebin.com/4p2g7PFT)


# _**```Available Features```**_
* [Picking spawners up.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#main-ability)
* [Set/change your spawner’s name.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#setchange-spawners-name)
* [Modifying lore with 4 options: adding, setting, inserting, removing.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#modifying-lore)
* [Floating name and lore once placed, also remove when pick up.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#floating-name-and-lore)
* [Custom Enchantment to pick the spawner up.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#custom-enchantment)
* [Creating spawner with specific mob type.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#creating-spawners)
* [Changing spawn type by using spawn egg.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#changing-mob-type)
* [Changing mob’s name (supported types only).](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#mobs-name)
* [Annotation and command suggestion (most commands).](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#command-getter)
* [Replacing string with symbols.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#symbols)
* [RGB colors](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#rgb-colors)
* [Spawner's status](https://github.com/knighthat/Silky-Spawner/wiki/Available-Features#spawners-information)
* ***Special:** [Menu for each command.](https://github.com/knighthat/Silky-Spawner/wiki/Available-Feature#menus)


# _**```Commands```**_
All sub commands below must be started with either: **/silkyspawner**, **/spawner**, **/ss**\
**_List of sub commands_**:
1. **`/silkyspawner help`**: List all available commands.
2. **`/silkyspawner reload`**: Reload the plugin.
3. **`/silkyspawner enchant`**: Add custom enchantment to your pickaxe (only pickaxe).
4. **`/silkyspawner setname`**: Name your spawner.
5. **`/silkyspawner lore [add/insert/set/remove] <lore>`**: Add/insert/set/remove lore of the spawner.
6. **`/silkyspawner remove [radius]`**: Remove all the floating name and lore within the given radius.
7. **`/silkyspawner create [mob name]`**: Give you a spawner contains creature that you indicated.
8. **`/silkyspawner gui`**: Open main page of menus.
9. **`/silkyspawner status [hand/look]`**: Shows status of the spawner.


# _**```Permissions```**_
### _**1. Admin**_
* **`silkyspawner.*`** - Most powerful permission
* **`silkyspawner.admin`** - Requires to reload the plugin
* **`silkyspawner.length.bypass`** - Immune with the length limitation
### _**2. Commands**_
* **`silkyspawner.command.*`** - Can cast any commands with this permission.
* **`silkyspawner.command.setname`**
* **`silkyspawner.command.enchant`**
* **`silkyspawner.command.help`**
* **`silkyspawner.command.gui`**
* **`silkyspawner.command.remove`**
- 
* **`silkyspawner.command.create.*`** - Create spawner with any mobs.
* **`silkyspawner.command.create.getlist`**
* **`silkyspawner.command.create.[mob name]`**
- 
* **`silkyspawner.command.lore.*`** - All in one node.
* **`silkyspawner.command.lore.add`**
* **`silkyspawner.command.lore.set`**
* **`silkyspawner.command.lore.insert`**
* **`silkyspawner.command.lore.remove`**
-
* **`silkyspawner.command.changemob.[Mob type]`**
-
* **`silkyspawner.command.status`**
### _**3. Menu**_
* **`silkyspawner.menu.*`** - Access to anything in menu.
- 
* **`silkyspawner.menu.create.*`**
* **`silkyspawner.menu.create`** - Gives access to create menu.
* **`silkyspawner.menu.create.[mob name]`**
- 
* **`silkyspawner.menu.setname`**
* **`silkyspawner.menu.enchant`**
* **`silkyspawner.menu.help`**
* **`silkyspawner.menu.remove`**
- 
* **`silkyspawner.menu.lore.*`** - All in one node.
* **`silkyspawner.menu.lore`** - Gives access to lore menu.
* **`silkyspawner.menu.lore.add`**
* **`silkyspawner.menu.lore.set`**
* **`silkyspawner.menu.lore.insert`**
* **`silkyspawner.menu.lore.remove`**
### _**4. Mob Changing**_
* **`silkyspawner.changemob.*`** - Can change to any kind of mob
* **`silkyspawner.changemob.[mob name]`**

# _**```Quick Tips```**_
## Troubles with configurations? 
* No worries, move everything to another folder and let my plugin handle everything.
## [ErrorCode?](https://github.com/knighthat/SilkySpawner/wiki/Report-the-ErrorCode)
* If you receive an ErrorCode, please report it to my in the Issues tab, or send it to my Discord. Don’t forget to explain how did you triggered the error.	
