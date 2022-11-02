There are 21 Guis, which are divided into 4 or 5 types of Guis.<br>
There is the AdminstrationsGui, which is the main GUI for managing all settings of the shop,
the ShopGui, the Gui where you can buy and sell,<br>
The NumpadGuis where you set numbers and/or periods<br>
and the KeyboardGuis, which are responsible for naming the shop and the list function.

# How do I change something in a gui?
## slots
If a slot of a button wants to be changed, it looks like this:
```
'6':
  //xxx

to

'8th':
  //xxx
```
Thus, the slot was moved from 6 to 8. Note that buttons can be overloaded here if there are several buttons in one slot in the same GUI.

## SettlementLevel
To change the player's SettingsLevel, "the level of experience", one can do the following:
```
'6':
  Setting Level: NOLEVEL

'6':
  Setting Level: BASE

'6':
  Setting level: ADVANCED

'6':
  Setting level: EXPERT

'6':
  Setting level: MASTER
```

## materials, display name, lore
To change this you can do the following:
```
'6':
  Material: COMPOSTER
  Display name: 'Reset &cItem'
  Lore:
  - '&dResets the item of the shop.'
  - '&bOnly works if all items'
  - '&were removed from the storeroom.'
  - '&bAfter that you can set a new item.'

'6':
  Material: LAVA_BUCKET //See https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
  Display name: 'Reset &cItem here'
  Lore:
  - '&dResets the item of the shop immediately.'
  - '&bOnly works if all items'
  - '&were removed from the storeroom.'
  - '&bAfter that you can set a new item.'
```
## ClickType & ClickFunctionTypes
The ClickType describes how the button is to be pressed in order to trigger an action.<br>
Currently there are the following click functions => https://github.com/Avankziar/ShopALotExtra/blob/main/src/main/java/me/avankziar/sale/spigot/gui/events/ClickType.java. E.g. LEFT for left click. NUMPAD_X denotes the numbers ABOVE the letters. Not the actual keyboard numpad!

Depending on which action is to be triggered, other ClickFunctionTypes are to be used. These can be read here => https://github.com/Avankziar/ShopALotExtra/blob/main/src/main/java/me/avankziar/sale/spigot/objects/ClickFunctionType.java<br>
The ClickFunctionType of Administration only goes in the AdministrationGui etc.

## CanBuy & CanSell
These two values ​​convey that if the toggle function of the Buy (buy) or Sell (sell) is false, i.e. off, then these buttons will NOT be generated.

## Player Heads
To display player heads, the following must appear next to a button (the rest around it is not interesting in this example):
```
'18':
  Materials: PLAYER_HEAD
  Head Texture: https://textures.minecraft.net/texture/ff72cceb4a565478de5b0b0e727946e549834e36f6e0ec8f7dd7f6327b15a
```
The HeadTexture here is a Black Q. You can get this from the website https://minecraft-heads.com/custom-heads/alphabet/8824-black-q. Merge this URL under "Other" and then "Minecraft-URL".