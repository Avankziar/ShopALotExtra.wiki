# foreword
The command tree can be used to roughly divide the permission into 3 categories. A permission of commands, the bypass permissions and the CountPermission.<br>
Command permissions are self-explanatory. You give access to the command, so only the bypass permissions remain, which will be explained in the course.<br>
Bypass permissions are "extra" rights, e.g. to view the logs of other players.
Countpermissions are a way of defining "how much" of something the player is allowed to do. E.g. how many shops the player may own.

# Tip
If you want to use several permissions for just one group, you can change the necessary permission so that they all have the same name.
This saves a lot of work when setting permissions.

# BypassPermission
Danger! The permissions listed here are the default permissions. Remember, you can change every permission in the commands.yml!
Also note that certain permissions end with a "." (dot) end. This permission then expects a number, for example, at the end.

All permission paths in the commands.yml start with "Bypass." or a "count."

With a &lt;number&gt; means whole numbers (1 or 2 or 42).<br>
With &lt;AccountType&gt; all [account types]() are meant in lower case.<br>
With &lt;AccountCategory&gt; all [AccountCategory]() are meant in lower case.

|Path|Permission|Description|
|----------|----------|----------|
|SHOP_CREATION|sale.shop.creation|This permission gives the right to create a shop at all.|
|SHOP_GUI_BYPASS|sale.shop.gui.bypass|Gives a bypass to things in the gui. The permission from the button is attached to the back.|
|SHOP_LOG_OTHERPLAYER|sale.shop.log.otherplayer|View shop logs for other players.|
|CLIENT_LOG_OTHERPLAYER|sale.client.log.otherplayer|View customer logs for other players.|
|SHOP_CREATION_AMOUNT_|sale.shop.creation.amount.&lt;number&gt;|Defines how many shops the player can have. Counting down from 5000. If ADDUP is in the config.yml, ALL applicable permissions are added together. Otherwise only the highest permission is taken.|
|SHOP_ITEMSTORAGE_AMOUNT_|sale.shop.itemstorage.amount.&lt;Number&gt;|Defines how much storage space, in addition to the standard storage space in the shop, you can expand.|