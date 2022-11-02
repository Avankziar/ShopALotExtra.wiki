# Config
```
useIFHAdministration: true #Benutzung des IFH-Administration. Darüber holt es sich Servername, Mysql und Sprache ProviderPlugin kann RootAdministration sein.
IFHAdministrationPath: sale #Über welchen Pfad es sich die MySQL holt.
ServerName: hub //Servername, auf welchem Spigot Server er sich befindet.
Mysql:
  Status: false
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
CleanUpTask: //Ein Aufräumtask für die Datenbank
  Player:
    Active: true //Wenn true dann wird der Löschungtask für Spieler aktiviert
    DeleteAfterXDaysOffline: 365 //Nach diesen Anzahl an Tagen ohne einen Join vom Spieler werden alle Daten bezüglich des Spielers gelöscht, darunter      
                                 //auch die Shops.
  ShopLog: //Für den ShopLog
    Active: true
    DeleteAfterXDays: 365
  ShopDailyLog:
    Active: true
    DeleteAfterXDays: 365
  ClientLog: //Kundenlog
    Active: true
    DeleteAfterXDays: 365
  ClientDailyLog:
    Active: true
    DeleteAfterXDays: 365
Mechanic:
  CountPerm: ADDUP //Wie die Permission gezählt wird. Entweder ADDUP oder HIGHEST
SignShop:
  SignInitializationLine: '[SaleShop]' //Wie der Shop in dem Schild initialisiert wird
  DefaultStartItemStorage: 3456 //Wieviel Shoplagerraum bei der Erstellung von vorneherein existieren soll.
  CostToAdd1Storage:
  - dollar;1000.0 //Wieviel die Erweiterung des Shoplageraums um 1 Item kostet.
  DiscountTimePattern: yyyy.MM.dd.HH:mm:ss //Eingabe des Rabattaktionszeitraum als Zeitmuster
  Tax:
    BuyInPercent: 1.0 //Wieviel Steuern als Prozent beim Kauf gezahlt werden muss.
    SellInPercent: 1.1 //Wieviel Steuern als Prozent beim Verkauf gezahlt werden muss.
  Sign:
    Line4CalculateInStack: false //Ob auf dem Schild die Anzahl an Items in Stacks kalkuliert werden soll.
  ItemHologram:
    CanSpawn: true //Ob Holograme für Shops möglich sind.
    VisibilityTimeInSeconds: 3 //Wie lange sie in etwa sichtbar sind.
    RunTimerInSeconds: 2 //Der Timer zum entfernen des Holograms
  TransactionSummary:
    MessageToShopOwner:
      RunTimerInMinutes: 5 //Wann die Zusammenfassung aller Käufe und Verkäufe dem Spieler pro Spieler dem Shopeigentümer und den Mitglieder geschickt 
                           //werden.
    ShopLop:
      RunTimerInMinutes: 15 //Wann der Shoplog zusammengefasst pro Item generiert werden soll.
  ShopLog:
    TimePattern: dd-MM-yyyy/HH:mm //Welches Zeitformat der Shoplog anstehen hat.
  ShopDailyLog:
    TimePattern: dd-MM-yyyy //Weöches Zeitformat der ShopDailyLog anstehen hat.
  ForbiddenWorld: //In welche Welten darf kein Shop erstellt werden.
  - hubs
  - spawns
```

# Sprachen
Insgesamt werden etwa 450 Sprachen unterstützt aber nur Deutsch und Englisch sind von Haus aus dabei. Wenn Ihr andere Sprachen nutzt, so könnt ihr mir gerne eure Übersetztung zukommen lassen, dann pflege ich sie ein.
Hier eine bildliche Angabe, welche Sprachen unterstützt werden:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)<br>
Alles in den Sprachdateien, kann natürlicherweise geändert werden.