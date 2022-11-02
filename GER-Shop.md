Die Shops in SaLE können vieles. Das meiste ist in den Guis selbst dargestellt. Es wäre daher von Vorteil, sich als Admin damit zu beschäftigen, indem man als solcher ein Shop erstellt, herumprobiert und sich ALLES gut durchliest!

# Installation
Aber davor ist interressant zu wissen, wie man dieses System für die Spieler nun aufsetzten kann.<br>
Nachdem man das Plugin auf den Wunschserver draufgepackt hat, sowie diesen neugestartet hat, kann man nun in die config.yml gehen und die MySQL einstellen. Achtung! Das Plugin funktioniert nur mit einem [InterfaceHub](https://www.spigotmc.org/resources/interfacehub.101648/) Wirtschaftsplugin. Bspw. [AdvancedEconomyPlus](https://www.spigotmc.org/resources/advanced-economy-plus.79828/). Ein Vault basiertes System wird NICHT unterstützt.<br>
Nun nachdem alles in der config.yml zu eurer Zufriedenheit eingestellt wurde, restartet ihr nocheinmals.<br>
Der Server ist nun fertig für die Einstellungen.<br>
Nun lest ihr euch in der commands.yml die Befehle durch und nehmt euch die Permission heraus oder setzt diese alle auf eure gewünschte Permission. Diese vergebt ihr dann den Spielern/Teamler wie Ihr sie braucht. Danach seht ihr euch oben in der commands.yml an die Bypass und CountPermission an.<br>
Diese definieren bspw. wieviel Shops ein Spieler erstellen darf. Oder seht [[hier|GER-Permission]].<br>
Nach den Count-/Bypasspermission kann man nun Ingame seinen Shop erstellen. Dabei nehmt Ihr eurer Schild der Wahl und platziert es. Nun gebt Ihr in die oberste Zeile das ein was Ihr in die config.yml eingetragen habt(Standartgemäß ist das [SaleShop].<br>
Der Shop ist nun errichtet aber noch nicht bereit. Denn er verlangt nach einem Item, welches dieser Shop anbieten soll. Dazu klickt ihr auf das Item in euerer Hand und drückt darauf. Der Shop ist nun mit einem Item belegt.<br>

# Items in den Shop einfüllen oder Shop leeren
Um Items hinzugeben, so könnt ihr mit dem Item des Shops in der Hand, Rechtsklick für 1 Itemstack oder Shift-Rechtsklick für alle Items in eurem Inventar, auf das Schild klicken.
Um Items aus dem Shop zu holen, mit der leeren Hand, Linksklick für ein Itemstack oder Shift-Linksklick für alle Items im Shop, bis eurer Inventar voll ist, auf das Schild machen.

# ASH mit dem Shop verbinden
Wenn Ihr ein Lagersystem des Plugins ASH mit einem Shop verbinden wollt, so geht auf die MeisterEinstellung. Dort auf den Button ASH-LagerID eingeben. Dort gebt ihr eurer VerteilerkistenID ein. Solange Ihr Eigentümer des Lagers seit, wird das gespeichert.<br>
Ab jetzt wird, wenn der Shop unter 10% verfügbaren Items fällt, versuchen 50% des Shoplagerraums aufzufüllen, sodass er dann bei 50% bis 60% ankommt.
Sollte der Shop über 90% kommen, wird er versuchen 50% der verfügbaren Items in die Lagerkisten des Lagersystem zu füllen, sodass der Shoplagerraum bei 40% bis 50% steht.

# ItemHologram
Sobald Ihr das ItemHologram als Shopverwalter eingestellt habt, kann nun jeder Spieler mit einem Linksklick auf euren Shop ein Hologram erzeugen, was ein paar Sekunden stehen bleibt. (Als Shopverwalter müsst Ihr auf euren eigenen Shops ein Item in die Hand nehmen, was verschieden vom ShopItem ist und dann Linksklick machen).