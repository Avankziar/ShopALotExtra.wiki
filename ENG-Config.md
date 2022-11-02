# config
```
useIFHAdministration: true #Use of IFH administration. Above that it gets Servername, Mysql and Language ProviderPlugin can be RootAdministration.
IFHAdministrationPath: sale #From which path it fetches MySQL.
ServerName: hub //Server name, which spigot server it is on.
MySQL:
  State: false
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
Enable:
  SignShop: true
  Auction: true
EnableMechanic:
  BonusMalus: true
CleanUpTask: //A cleanup task for the database
  Players:
    Active: true //If true then the player delete task will be activated
    DeleteAfterXDaysOffline: 365 //After this number of days without a join from the player, all data related to the player will be deleted, including
                                 // also the shops.
  ShopLog: //For the ShopLog
    Active: true
    DeleteAfterXDays: 365
  ShopDailyLog:
    Active: true
    DeleteAfterXDays: 365
  ClientLog: //Customer log
    Active: true
    DeleteAfterXDays: 365
  ClientDailyLog:
    Active: true
    DeleteAfterXDays: 365
Mechanics:
  CountPerm: ADDUP //How the permission is counted. Either ADDUP or HIGHEST
SignShop:
  SignInitializationLine: '[SaleShop]' //How to initialize the shop in the sign
  DefaultStartItemStorage: 3456 //How much shop storage space should exist when the item is created.
  CostToAdd1Storage:
  - dollar;1000.0 //How much it costs to expand the storeroom by 1 item.
  DiscountTimePattern: yyyy.MM.dd.HH:mm:ss //Enter the discount period as a time pattern
  tax:
    BuyInPercent: 1.0 //What percentage of tax to pay on purchase.
    SellInPercent: 1.1 //How much tax has to be paid as a percentage on the sale.
  sign:
    Line4CalculateInStack: false //Whether the number of items in stacks should be calculated on the sign.
  Item Hologram:
    CanSpawn: true //Whether holograms are possible for shops.
    VisibilityTimeInSeconds: 3 //Roughly how long they will be visible.
    RunTimerInSeconds: 2 //The timer to remove the hologram
  Transaction Summary:
    MessageToShopOwner:
      RunTimerInMinutes: 5 //When the summary of all purchases and sales sent to the player per player to the shop owner and members
                           //will.
    ShopLop:
      RunTimerInMinutes: 15 //When the shop log should be generated for each item.
  ShopLog:
    TimePattern: dd-MM-yyyy/HH:mm //What time format the shop log has.
  ShopDailyLog:
    TimePattern: dd-MM-yyyy //What time format the ShopDailyLog has pending.
  ForbiddenWorld: //In which worlds no shop may be created.
  - hubs
  - spawns
```

# Languages
A total of around 450 languages ​​are supported, but only German and English are included by default. If you use other languages, you are welcome to send me your translation and I will enter it.
Here is a visual indication of which languages ​​are supported:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)<br>
Everything in the language files can of course be changed.