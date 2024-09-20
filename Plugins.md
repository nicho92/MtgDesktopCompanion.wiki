Plugins extend and implement various functions in MTG Companion. There are a number of different categories of plugins, each with their own configuration and purpose. Check the page for the specific plugin for information on how to configure it.

Some plugins are still under development. If a plugin is in a DEV status be aware that there could be issues with it. 
DEPRECATED one, will be removed in the future

### Cards
Cards plugins pull the card data for Magic cards. Only one can be active at a time.

* [MTGJson5](plugins/PROVIDER-MTGJson5)
* [[MTGSQLive]]
* [[Personnal Data Set Provider]]
* [[Scryfall]]


### Pictures
Pictures plugins get card images. Only one can be active at a time.

* [[Deck Master]]
* [[Gatherer]]
* [[MagiDex]] - Deprecated
* [[MythicSpoiler]]
* [[Personal Set Pictures]]
* [[ScryFall]]
* [[Slightlymagic]]

### Caches
cache plugins will store picture in memory (or disk).

* [[File]]
* [[Memory]]
* [[No Cache]]
* [[JCS]]
* [[Guava]]
* [[Cache2k]]
* [[Caffeine]]


### Pricers
Pricer plugins pull pricing data for cards from various sources. Multiple can be active.

* [[BigOrBitCards]]
* [[Card Kingdom]]
* [[CardTrader]]
* [[Channel Fireball]]
* [[Ebay]]
* [[MTGPrice]]
* [[MTGStand]]
* [[Magic Traders]] - Deprecated
* [[Magic-ville]]
* [[PlayIn]]
* [[MagicCardMarket]]
* [[MagicCorporation]]
* [[Mkm]]
* [[Mypcards]]
* [[Parkage]]
* [[StarCityGame]]
* [[TCGPlayer]]
* [[UndergroundSea]]


### Databases
Database plugins select the database that will hold the information you enter into MTG Companion. Only one can be active at a time. Be very careful changing this setting. You will need to export your database to the new database in the Configuration tab if you want to change this.

* [[Derby]]
* [[Firebird]]
* [[MariaDB]]
* [[MongoDB]]
* [[MySQL]]
* [[PostGreSQL]]
* [[SQLite]]
* [[h2]]
* [[hSQLdb2]]
* [[Trino]] - Beta
* [[Redis]] - Dev


### Pools
Pool will allow you to cache and manage connections to the selected DAO. Only one can be active at a time.

* [[DBCP2]]
* [[Hikari]]
* [[No Pool]]
* [[C3P0]]

### Indexer
Indexer will index the whole selected cards provider database, to enable fast search and data indexation. Only one can be active at a time.

* [[Lucene]]


### Pricers

will check online shops prices.  Multiple can be active.

* [[MagicCardMarket]]
* [[Ebay]]
* [[Magic-Ville]]
* [[TCGPlayer]]
* [[MTGPrice]]
* [[Card Kingdom]]
* [[StarCityGame]]
* [[Parkage]]
* [[Mypcards]]
* [[MagicCorporation]]
* [[UnderGroundSea]]
* [[MTGStand]]
* [[Mkm]]
* [[BigOrBitCards]]
* [[CardTrader]]
* [[CardSphere]]
* [[PlayIn]]

### Dashboard
Dashboard plugin will get card trading and prices history on online plateform. Only one can be active at a time.

* [[MTGoldFish]]
* [[MTGPrice]]
* [[MTGStocks]]
* [[EchoMTG]]

### Deck Sniffer

will import decks provided in external website

* [[Aetherhub]]
* [[Archidekt]]
* [[DeckStats]]
* [[LotusNoir]]
* [[MTGADecks]] - deprecated
* [[MTGArena]]
* [[MTGDecks]]
* [[MTGJson]]
* [[MTGSalvation]]
* [[MTGoldFish]]
* [[Magic-Ville]]
* [[MoxField]]
* [[TCGPlayer]]
* [[TappedOut]]

### Shoppers

will allow you to import transaction on external shop

* [[CardTrader]]
* [[Magic-ville]]
* [[PlayIn]]
* [[MagicCardMarket]]
* [[MagicCorporation]]
* [[Philibert]]
* [[WooCommerce]]


### Cards Import/Export
Import/Export plugins give the ability to add cards from various sites and files and export your collection to various formats.

* [[Apprentice]]
* [[Archidekt]]
* [[CSV]]
* [[Card Kingdom]]
* [[Card Kingdom CSV]]
* [[Card Castle]]
* [[Card Trader]]
* [[Card Trader Wantlist]]
* [[Clipboard]]
* [[Cockatrice]]
* [[DCI Deck Sheet]]
* [[DeckBox]]
* [[DeckedBuilder]]
* [[DelverLens]]
* [[EchoMTG]]
* [[Forge]]
* [[Image]]
* [[Json]]
* [[LigaMagic]]
* [[MKM CSV File]]
* [[MKM File]]
* [[MTGArena]]
* [[MTGArena Collection]]
* [[MTGO]]
* [[MTGStand]]
* [[MTGStocks]]
* [[Magarena]]
* [[[MagicCardMarket]]](https://github.com/nicho92/MtgDesktopCompanion/wiki/MagicCardMarket#configure-the-importexport-plugin)
* [[MagicWorkStation]] - Deprecated
* [[Manual]]
* [[OCTGN]]
* [[PDF]]
* [[Personal Export]]
* [[Price Catalog]]
* [[TCGPlayer]]
* [[Webcam]]
* [[Website]]
* [[WooCommerce]]
* [[XML]]
* [[XMage]]
* [[Yaml]]
* [[ZCart]]


### External Shops
Enable external shop for stock management and synchronisation

* [[MagicCardMarket]]
* [[MTG Companion]]
* [[WooCommerce]]
* [[CardTrader]]
* [[Shopify]]
* [[CS Cart]]


### Notifiers

Notifier will allow you to forward any notifications to another plateform 

* [[Console]]
* [[email]]
* [[Tray]]
* [[Null]]
* [[Swing]]
* [[Telegram]]
* [[Discord]]
* [[DorkBox]]


### Graders

Allow you to import grading information from the serial number

* [[PCA]]
* [[PSA]]
* [[MTGGrade]]
* [[European Grading]]
* [[BGS]]
* [[CGC]]
* [[MNT]]
* [[SCG]]
* [[MagicCardMarket]]
* [[CCC Grading]]
* [[ACG]]

### Tracking Service 

Get tracking data for your transaction

* [[La Poste]]
* [[DHL]]
* [[UPS]]
* [[MondialRelay]]


### File Storage

Store file or picture in the app

* [[Memory]]
* [[Zip]]
* [[DAO]]





