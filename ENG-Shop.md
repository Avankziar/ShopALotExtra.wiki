The shops in SaLE can do a lot. Most of it is shown in the guis themselves. It would therefore be an advantage to deal with it as an admin by creating a shop as such, trying it out and reading EVERYTHING carefully!

# Installation
But before that it is interesting to know how to set up this system for the players.<br>
After you have put the plugin on the desired server and restarted it, you can now go to the config.yml and set the MySQL. Danger! The plugin only works with an [InterfaceHub](https://www.spigotmc.org/resources/interfacehub.101648/) economic plugin. E.g. [AdvancedEconomyPlus](https://www.spigotmc.org/resources/advanced-economy-plus.79828/). A vault based system is NOT supported.<br>
Now that everything in the config.yml has been set to your satisfaction, you restart again.<br>
The server is now ready for settings.<br>
Now you read through the commands in the commands.yml and take out the permission or set them all to your desired permission. You then give this to the players/team members as you need them. After that, look at the Bypass and CountPermission at the top of the commands.yml.<br>
These define, for example, how many shops a player can create. Or see [[here|GER-Permission]].<br>
After the count/bypass permission you can now create your shop ingame. You take your shield of choice and place it. Now enter what you entered in the config.yml in the top line (by default this is [SaleShop].<br>
The shop is now set up but not ready yet. Because he asks for an item that this shop should offer. To do this, click on the item in your hand and press it. The shop now has an item.<br>

# Fill items into the shop or empty the shop
To add items, you can, with the shop's item in hand, right-click for 1 item stack, or shift-right-click for all items in your inventory, on the shield.
To get items from the shop, empty-hand, left-click for an item stack, or shift-left-click for all items in the shop until your inventory is full, on the shield.

# Connect ASH to the shop
If you want to connect a storage system of the ASH plugin to a shop, go to the master setting. Enter the ASH warehouse ID on the button there. There you enter your distribution box ID. It will be saved as long as you own the warehouse.<br>
From now on, when the shop falls below 10% available items, it will try to replenish 50% of the shop storage space, so it will end up at 50% to 60%.
If the shop gets over 90%, it will try to fill 50% of the available items into the storage system's storage boxes, so that the shop's storage space is at 40% to 50%.

# ItemHologram
As soon as you have set the item hologram as shop manager, any player can now left-click on your shop to create a hologram, which remains for a few seconds. (As a shop manager, you must pick up an item in your own shop that is different from the shop item and then left-click).