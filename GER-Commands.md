# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Seitenzahlen fangen immer bei 0 an.

# Befehle
|Benutzung|Beschreibung|
|---------|---------|
|/sale|InfoBefehl für alle Befehle des SaLE Plugins, welche man selbst die Permission für hat.|
|/sale shop|Zwischenbefehl|
|/sale shop log [Seitenzahl] [ShopID] [Spieler] [Boolean]|Zeigt die Shop Aktivitäten des Eigentümer an. Wenn ShopID eine Zahl ist, wird nur der angegebene Shop angezeigt. Will man alles von einem Spieler sehen, so gibt man bei ShopID = 0 an. Boolean True für alle Käufe, false für Verkäufe.|
|/sale shop dailylog [Seitenzahl] [Shopid] [Spieler]|Zeigt die Shop Tagesaktivitäten. Werte sind ohne Item und ohne Währung angegeben, weil diese Zahl aus mehreren Items bzw. Währungen bestehen kann.|
|/sale shop breaktoggle|Toggelt, dass man direkt Shopschilder abschlagen kann, egal wem Sie gehören. Diese Shops werden sofort gelöscht.|
|/sale shop toggle|Toggelt, dass man fremde Shops dessen Einstellungen bedienen kann.|
|/sale shop delete &lt;xxx:yyy...&gt;|Löscht alle Shops, welche auf die angegeben Parameter hören. Parameter sind kombinierbar. Parameter sind: id:Zahl, player:Spielername, server:Servername, world: Weltenname, radius: Zahl (Setzt gleichzeitig auch den Server und die Welt) und item:item (Nimmt das Item, welches sich in der Haupthand befindet).|
|/sale client|Zwischenbefehl|
|/sale client log [Seitenzahl] [Spielername] [Boolean]|Zeigt die Shopping Aktivitäten des Spielers an. Boolean true für Kaufen, false für Verkaufen.|
|/sale client dailylog [Seitenzahl] [Spieler]|Zeigt die Shopping Tagesaktivitäten des Spielers an. Werte sind ohne Item und ohne Währung angegeben, weil diese Zahl aus mehreren Items bzw. Währungen bestehen kann.|