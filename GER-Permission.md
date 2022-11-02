# Vorwort
Durch den Commandtree kann man die Permission grob in 3 Kategorien unterteilen. Einem Permission von Befehlen, die Bypasspermissions und die CountPermission.<br>
Die Permission von Befehlen sind selbst erklärend. Sie geben Zugang zum Befehl, somit verbleiben nur noch die Bypasspermission die im Verlauf erklärt werden.<br>
Bypasspermission sind "Extra" Rechte, bspw. um von anderen Spieler die Logs einzusehen.
Countpermission sind eine Weise um zu definierten "wieviel" von etwas darf der Spieler. Bspw. wieviele Shops darf der Spieler besitzten.

# Tipp
Falls man mehrere Permissions für nur eine Gruppe verwenden möchte, kann man nötigen Permission so ändern, dass sie alle gleich heißen.
Somit spart man sich viel Arbeit beim Permission setzten.

# BypassPermission
Achtung! Die Permission, welche hier aufgelistet werden, sind die Standartpermission. Bedenkt, man kann aber jede Permission in der commands.yml verändern!
Bedenkt auch, dass Bestimmte Permission mit einem "." (Punkt) enden. Diese Permission erwarten dann am Ende bspw. eine Zahl.

Alle Permissionpfade in der commands.yml starten mit "Bypass." oder einem "Count."

Mit einer &lt;Zahl&gt; sind ganze Zahlen (1 oder 2 oder 42) gemeint.<br>
Mit &lt;AccountType&gt; sind alle [Account Typen]() gemeint in Kleinschreibung.<br>
Mit &lt;AccountCategory&gt; sind alle [AccountCategory]() gemeint in Kleinschreibung.

|Pfad|Permission|Beschreibung|
|----------|----------|----------|
|SHOP_CREATION|sale.shop.creation|Diese Permission gibt das Recht, Shop überhaupt zu erstellen zu können.|
|SHOP_GUI_BYPASS|sale.shop.gui.bypass|Gibt einen Bypass zu den Dingen im Gui. Dabei wird die Permission vom Button hinten dran gehangen.|
|SHOP_LOG_OTHERPLAYER|sale.shop.log.otherplayer|Einsicht für andere Spieler Shopslogs.|
|CLIENT_LOG_OTHERPLAYER|sale.client.log.otherplayer|Einsicht für andere Spieler Kundenlogs.|
|SHOP_CREATION_AMOUNT_|sale.shop.creation.amount.&lt;Zahl&gt;|Definiert, wieviele Shops der Spieler haben kann. Wird von 5000 runtergezählt. Sollte ADDUP in der config.yml stehen, werden ALLE zutreffenden Permission zusammengezählt. Sonst wird nur die höhste Permission genommen.|
|SHOP_ITEMSTORAGE_AMOUNT_|sale.shop.itemstorage.amount.&lt;Zahl&gt;|Definiert, wieviel Lagerraum, neben dem Standartlagerraum im Shop, man erweitern darf.|