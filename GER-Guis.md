Es gibt 21 Guis, welches sich auf 4 bzw 5 Arten von Guis aufteilen.<br>
Da gibt es das AdminstrationsGui, welche das HauptGui für die Verwaltung aller Einstellungen des Shop ist,
das ShopGui, das Gui wo man Kaufen und Verkaufen kann,<br>
Die NumpadGuis, wo man Zahlen und/oder Zeiträume festlegt<br>
und die KeyboardGuis, welche für die Benennung des Shops und die Listenfunktion zuständig sind.

# Wie ändere ich etwas in einer Gui?
## Slots
Wenn ein Slot eines Button geändert werden möchte sieht das folgender Maßen aus:
```
'6':
  //xxx

zu 

'8':
  //xxx
```
Somit wurde der Slot von 6 auf 8 versetzt. Beachtet, dass hier Buttons überladen werden kann, sollte sich im gleichen Gui mehrere Buttons auf einem Slot befinden.

## SettungsLevel
Um das SettingsLevel, "das Level der Erfahrung" des Spieler zu ändern, kann man folgendes tun:
```
'6':
  SettingLevel: NOLEVEL

'6':
  SettingLevel: BASE

'6':
  SettingLevel: ADVANCED

'6':
  SettingLevel: EXPERT

'6':
  SettingLevel: MASTER
```

## Materialien, Displayname, Lore
Um dies zu ändern kann man folgendes tun:
```
'6':
  Material: COMPOSTER
  Displayname: '&cItem zurücksetzen'
  Lore:
  - '&dSetzt das Item des Shop zurück.'
  - '&bFunktioniert nur, wenn alle Items'
  - '&baus dem Lagerraum entfernt worden sind.'
  - '&bDanach kann man ein neues Item setzen.'

'6':
  Material: LAVA_BUCKET //Siehe https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
  Displayname: '&cItem hier zurücksetzen'
  Lore:
  - '&dSetzt das Item des Shop sofort zurück.'
  - '&bFunktioniert nur, wenn alle Items'
  - '&baus dem Lagerraum entfernt worden sind.'
  - '&bDanach kann man ein neues Item gesetzen werden.'
```
## ClickType & ClickFunctionTypes
Die ClickType bezeichnet, wie der Button zu drücken ist um eine Aktion auszulösen.<br>
Momentan gibt es folgende ClickFunktionen => https://github.com/Avankziar/ShopALotExtra/blob/main/src/main/java/me/avankziar/sale/spigot/gui/events/ClickType.java. Bspw. LEFT für Linksklick. NUMPAD_X bezeichnet die Zahlen ÜBER den Buchstaben. Nicht das eigentliche Tastatur Numpad!

Je nach dem welche Aktion ausgelöst werden soll, sind andere ClickFunctionType zu nutzen. Diese können hier nachgelesen werden => https://github.com/Avankziar/ShopALotExtra/blob/main/src/main/java/me/avankziar/sale/spigot/objects/ClickFunctionType.java<br>
Dabei gehen die ClickFunctionType von Administration nur im AdministrationsGui etc.

## CanBuy & CanSell
Diese beiden Werte vermitteln, dass wenn die ToggleFunktion des Buy(Kauf) oder Sell(Verkauf) auf false, also aus ist, dann werden diese Button NICHT generiert.

## Spielerköpfe
Um Spielerköpfe darzustellen, muss folgendes bei einem Button stehen (Der Rest drum herum ist in diesem Beispiel nicht interessant):
```
'18':
  Material: PLAYER_HEAD
  HeadTexture: https://textures.minecraft.net/texture/ff72cceb4a565478de5b0b0e727946e549834e36f6e0ec8f7dd7f6327b15a
```
Die HeadTexture ist hier ein Schwarzes Q. Dies könnt ihr euch über die Webseite https://minecraft-heads.com/custom-heads/alphabet/8824-black-q holen. Unter "Other" und dann "Minecraft-URL" diese URL zusammenfügen.