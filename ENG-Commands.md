# Foreword
All commands and command-related permissions can be changed! All that follows are the default settings!<br>
<b>Tip: If only one permission is to be assigned for a permission group to make everything a bit easier, you can use this for all commands in commands.yml. This saves you work. Simply drag the Yaml over to the other servers.</b>

# Meaning of characters
Characters are always used for commands to describe states. So here is a list to help you understand.
* [] = argument is optional
* <> = argument must be inserted
* [<> <> []] = argument series is optional, but if used, argument 1 and 2 are mandatory, argument 3 is still optional
* <[] <>> [] [] = A series of arguments is mandatory, but if 2 arguments are specified, the 1st argument is no longer optional.
* Page numbers always start at 0.

# Commands
|Usage|Description|
|---------|---------|
|/sale|Info command for all SaLE plugin commands that you have permission for yourself.|
|/sale shop|intermediate command|
|/sale shop log [page number] [shopid] [player] [boolean]|Displays the owner's shop activities. If ShopID is a number, only the specified shop will be displayed. If you want to see everything from a player, enter ShopID = 0. Boolean True for all purchases, false for sales.|
|/sale shop dailylog [page number] [shopid] [player]|Shows the daily shop activities. Values ​​are given without item and without currency, because this number can consist of several items or currencies.|
|/sale shop breaktoggle|Toggles that you can directly knock off shop signs, no matter who owns them. These shops will be deleted immediately.|
|/sale shop toggle|Toggles that you can use the settings of other shops.|
|/sale shop delete &lt;xxx:yyy...&gt;|Deletes all shops that listen to the specified parameters. Parameters can be combined. Parameters are: id:number, player:playername, server:servername, world:worldname, radius:number (sets server and world at the same time) and item:item (takes the item that is in the main hand).|
|/sale client|intermediate command|
|/sale client log [page number] [player name] [boolean]|Displays the player's shopping activities. Boolean true for buy, false for sell.|
|/sale client dailylog [page number] [player]|Displays the player's daily shopping activities. Values ​​are given without item and without currency, because this number can consist of several items or currencies.|