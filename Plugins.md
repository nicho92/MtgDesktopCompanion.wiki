Plugins extend and implement various functions in MTG Companion. There are a number of different categories of plugins, each with their own configuration and purpose. Check the page for the specific plugin for information on how to configure it.


 Some plugins are still under development. If a plugin is in a DEV status be aware that there could be issues with it.

 DEPRECATED one, will be removed in the future
### TOKEN

Token plugins pull the token product data for Magic cards. Only one can be active at a time.

* ![](https://raw.githubusercontent.com/nicho92/MtgDesktopCompanion/refs/heads/master/src/main/resources/icons/plugins/cockatrice.png)[Cockatrice](TOKEN-Cockatrice) - _beta_
* ![](https://raw.githubusercontent.com/nicho92/MtgDesktopCompanion/refs/heads/master/src/main/resources/icons/plugins/mtgjson.png)[MTGJson](TOKEN-MTGJson)
### INDEXER

Indexer will index the whole selected cards provider database, to enable fast search and data indexation.. Only one can be active at a time.

* [Lucene](INDEXER-Lucene)
### WALLPAPER

 External wallpapers for your computer or your simulator background. Multiple can be active.

* [Art of Mtg](WALLPAPER-Art_of_Mtg)
* [DeviantArt](WALLPAPER-DeviantArt) - _dev_
* [File](WALLPAPER-File)
* [Imgur](WALLPAPER-Imgur)
### GED

Store files or pictures in the app. Only one can be active at a time.

* [DAO](GED-DAO)
* [Memory](GED-Memory)
* [Zip](GED-Zip)
### IA

help you to get information about cards, or build decks. Only one can be active at a time.

* [ChatGPT](IA-ChatGPT)
* [ChatSonic](IA-ChatSonic)
* [Json](IA-Json)
* [LLama](IA-LLama) - _dev_
### NETWORK

Will connecte you to external MTGCompanion messaging service. Only one can be active at a time.

* [ArtemisMQ](NETWORK-ArtemisMQ)
### EXPORT

Import/Export plugins give the ability to add cards from various sites and files and export your collection to various formats. Multiple can be active.

* [Apprentice](EXPORT-Apprentice) - _beta_
* [Archidekt](EXPORT-Archidekt) - _beta_
* [CSV](EXPORT-CSV) - _beta_
* [Card Kingdom](EXPORT-Card_Kingdom)
* [Card Kingdom CSV](EXPORT-Card_Kingdom_CSV) - _beta_
* [CardCastle](EXPORT-CardCastle) - _beta_
* [CardSphere](EXPORT-CardSphere) - _beta_
* [CardTrader](EXPORT-CardTrader)
* [CardTrader WantList](EXPORT-CardTrader_WantList)
* [ClipBoard](EXPORT-ClipBoard)
* [Cockatrice](EXPORT-Cockatrice) - _dev_
* [DCI Deck Sheet](EXPORT-DCI_Deck_Sheet)
* [DeckBox](EXPORT-DeckBox) - _beta_
* [DeckStats](EXPORT-DeckStats) - _dev_
* [DeckedBuilder](EXPORT-DeckedBuilder) - _beta_
* [DelverLens](EXPORT-DelverLens) - _beta_
* [DragonShield](EXPORT-DragonShield) - _beta_
* [EchoMTG](EXPORT-EchoMTG)
* [Forge](EXPORT-Forge) - _beta_
* [Image](EXPORT-Image) - _dev_
* [Json](EXPORT-Json)
* [LigaMagic](EXPORT-LigaMagic)
* [MKM CSV File](EXPORT-MKM_CSV_File) - _beta_
* [MKM File](EXPORT-MKM_File) - _beta_
* [MTGArena](EXPORT-MTGArena) - _dev_
* [MTGArena Collection](EXPORT-MTGArena_Collection)
* [MTGCompanion Announces](EXPORT-MTGCompanion_Announces) - _dev_
* [MTGO](EXPORT-MTGO) - _beta_
* [MTGO XML](EXPORT-MTGO_XML)
* [MTGStand](EXPORT-MTGStand) - _beta_
* [MTGStocks](EXPORT-MTGStocks) - _dev_
* [Magarena](EXPORT-Magarena) - _beta_
* [Magic Album](EXPORT-Magic_Album) - _dev_
* [MagicCardMarket](EXPORT-MagicCardMarket) - _deprecated_
* [MagicManager](EXPORT-MagicManager) - _beta_
* [MagicWorkStation](EXPORT-MagicWorkStation) - _deprecated_
* [Manabox](EXPORT-Manabox) - _beta_
* [Manual](EXPORT-Manual)
* [MoxField](EXPORT-MoxField) - _beta_
* [OCTGN](EXPORT-OCTGN)
* [PDF](EXPORT-PDF)
* [Personal Export](EXPORT-Personal_Export)
* [Price Catalog](EXPORT-Price_Catalog) - _beta_
* [System ClipBoard](EXPORT-System_ClipBoard)
* [TCGHome](EXPORT-TCGHome) - _dev_
* [TCGPlayer](EXPORT-TCGPlayer) - _beta_
* [UrzaGatherer](EXPORT-UrzaGatherer) - _dev_
* [Webcam](EXPORT-Webcam)
* [Website](EXPORT-Website)
* [WooCommerce](EXPORT-WooCommerce)
* [XML](EXPORT-XML)
* [XMage](EXPORT-XMage) - _beta_
* [Yaml](EXPORT-Yaml)
* [ZCart](EXPORT-ZCart) - _beta_
### SERVER

Enable background service for your companion. Multiple can be active.

* [ActiveMQ](SERVER-ActiveMQ)
* [Alert Price Checker](SERVER-Alert_Price_Checker)
* [Alert Trend Server](SERVER-Alert_Trend_Server)
* [CardShake cache server](SERVER-CardShake_cache_server)
* [Collections web server](SERVER-Collections_web_server)
* [Discord](SERVER-Discord)
* [Hawtio](SERVER-Hawtio)
* [Jolokia](SERVER-Jolokia)
* [Json Http Server](SERVER-Json_Http_Server)
* [MXBean Server](SERVER-MXBean_Server)
* [Oversight Server](SERVER-Oversight_Server)
* [Price Web Server](SERVER-Price_Web_Server) - _dev_
* [Qwartz](SERVER-Qwartz)
* [Web Dashboard Monitor](SERVER-Web_Dashboard_Monitor)
* [Web UI Server](SERVER-Web_UI_Server) - _dev_
* [WebShop](SERVER-WebShop) - _dev_
* [WebTraders](SERVER-WebTraders) - _dev_
### PRICER

Pricer plugins pull pricing data for cards from various sources. Multiple can be active.

* [BigOrBitCards](PRICER-BigOrBitCards)
* [Card Kingdom](PRICER-Card_Kingdom) - _beta_
* [CardSphere](PRICER-CardSphere)
* [CardTrader](PRICER-CardTrader) - _dev_
* [Ebay](PRICER-Ebay)
* [MTGStand](PRICER-MTGStand)
* [Magic-Ville](PRICER-Magic-Ville) - _dev_
* [MagicCardMarket](PRICER-MagicCardMarket) - _beta_
* [MagicCorporation](PRICER-MagicCorporation)
* [Mkm](PRICER-Mkm) - _beta_
* [Mypcards](PRICER-Mypcards) - _beta_
* [Parkage](PRICER-Parkage)
* [PlayIn](PRICER-PlayIn) - _beta_
* [StarCityGame](PRICER-StarCityGame)
* [TCGPlayer](PRICER-TCGPlayer) - _beta_
* [UnderGroundSea](PRICER-UnderGroundSea)
### EDITOR

 Rendering your card's creation. Only one can be active at a time.

* [FunCardMaker](EDITOR-FunCardMaker) - _beta_
* [MTGCard Maker](EDITOR-MTGCard_Maker)
* [MtgDesign](EDITOR-MtgDesign) - _beta_
### POOL

Pool will allow you to cache and manage connections to the selected DAO. Only one can be active at a time.

* [C3P0](POOL-C3P0)
* [DBCP2](POOL-DBCP2)
* [Hikari](POOL-Hikari)
* [No Pool](POOL-No_Pool)
### SCRIPT

Scripts engines for scripting tasks module. Multiple can be active.

* [Groovy](SCRIPT-Groovy)
* [Javascript](SCRIPT-Javascript) - _dev_
* [Python](SCRIPT-Python)
### EXTERNAL_SHOP

external shop can interact with your stock  and synchronisation from your onlines stores. Only one can be active at a time.

* [CS Cart](EXTERNAL_SHOP-CS_Cart) - _dev_
* [CardTrader](EXTERNAL_SHOP-CardTrader)
* [MTG Companion](EXTERNAL_SHOP-MTG_Companion)
* [MagicCardMarket](EXTERNAL_SHOP-MagicCardMarket)
* [Shopify](EXTERNAL_SHOP-Shopify)
* [WooCommerce](EXTERNAL_SHOP-WooCommerce)
### STRATEGY

technical plugin for card recognition. Only one can be active at a time.

* [Full Scan](STRATEGY-Full_Scan)
* [Perceptual hashing](STRATEGY-Perceptual_hashing)
### PROVIDER

Cards plugins pull the card data for Magic cards. Only one can be active at a time.

* [MTGJson5](PROVIDER-MTGJson5) - _deprecated_
* [MTGSQLive](PROVIDER-MTGSQLive)
* [Personnal Data Set Provider](PROVIDER-Personnal_Data_Set_Provider) - _dev_
* [ScryFall](PROVIDER-ScryFall) - _beta_
### DAO

Database plugins select the database that will hold the information you enter into MTG Companion. Only one can be active at a time. Be very careful changing this setting. You will need to export your database to the new database in the Configuration tab if you want to change this. Only one can be active at a time.

* [Derby](DAO-Derby)
* [Firebird](DAO-Firebird) - _dev_
* [MariaDB](DAO-MariaDB)
* [MongoDB](DAO-MongoDB) - _beta_
* [MySQL](DAO-MySQL)
* [PostGreSQL](DAO-PostGreSQL)
* [Redis](DAO-Redis) - _dev_
* [SQLite](DAO-SQLite)
* [TrinoDB](DAO-TrinoDB) - _dev_
* [h2](DAO-h2) - _beta_
* [hSQLdb2](DAO-hSQLdb2)
### NEWS

Retrieves news from external MTG online websites. Multiple can be active.

* [MagicCorporation](NEWS-MagicCorporation) - _dev_
* [RSS](NEWS-RSS)
* [Twitter](NEWS-Twitter) - _bugged_
### DASHBOARD

Dashboard plugin will get card trading and prices history on online plateform. Only one can be active at a time.

* [EchoMTG](DASHBOARD-EchoMTG) - _dev_
* [MTGPrice](DASHBOARD-MTGPrice) - _dev_
* [MTGStocks](DASHBOARD-MTGStocks) - _beta_
* [MTGoldFish](DASHBOARD-MTGoldFish)
### GENERATOR

 Help your to have right syntax card's body for your builder. Only one can be active at a time.

* [Markov](GENERATOR-Markov)
### DECKSNIFFER

DeckSniffer plugin imports decks provided in external website. Multiple can be active.

* [Aetherhub](DECKSNIFFER-Aetherhub) - _dev_
* [Archidekt](DECKSNIFFER-Archidekt) - _dev_
* [DeckStats](DECKSNIFFER-DeckStats)
* [LotusNoir](DECKSNIFFER-LotusNoir)
* [MTGADecks](DECKSNIFFER-MTGADecks) - _deprecated_
* [MTGArena](DECKSNIFFER-MTGArena)
* [MTGDecks](DECKSNIFFER-MTGDecks)
* [MTGJson](DECKSNIFFER-MTGJson)
* [MTGSalvation](DECKSNIFFER-MTGSalvation)
* [MTGoldFish](DECKSNIFFER-MTGoldFish)
* [Magic-Ville](DECKSNIFFER-Magic-Ville)
* [MoxField](DECKSNIFFER-MoxField)
* [TCGPlayer](DECKSNIFFER-TCGPlayer)
* [TappedOut](DECKSNIFFER-TappedOut)
### COMBO

 Pull combo for magic cards. Multiple can be active.

* [Magic-Ville](COMBO-Magic-Ville)
* [SMF](COMBO-SMF)
### TRACKING

Tracker plugin get parcel's tracking for your transactions. Multiple can be active.

* [DHL](TRACKING-DHL)
* [La Poste](TRACKING-La_Poste)
* [MondialRelay](TRACKING-MondialRelay)
* [UPS](TRACKING-UPS)
### SEALED

Sealed plugins pull the sealed product data for Magic cards. Only one can be active at a time.

* [MTG Companion](SEALED-MTG_Companion)
* [MTGJson](SEALED-MTGJson) - _dev_
### SHOPPER

Shoppers allow you to import transaction on external shop. Multiple can be active.

* [Magic-Ville](SHOPPER-Magic-Ville) - _beta_
* [MagicCorporation](SHOPPER-MagicCorporation) - _beta_
* [Philibert](SHOPPER-Philibert) - _beta_
* [PlayIn](SHOPPER-PlayIn) - _beta_
### NOTIFIER

Notifier will allow you to forward any notifications to another plateform. Multiple can be active.

* [Console](NOTIFIER-Console)
* [Discord](NOTIFIER-Discord)
* [DorkBox](NOTIFIER-DorkBox)
* [Null](NOTIFIER-Null)
* [Swing](NOTIFIER-Swing)
* [Telegram](NOTIFIER-Telegram)
* [Tray](NOTIFIER-Tray)
* [email](NOTIFIER-email)
### PICTURE

Pictures plugins will get card's images. Only one can be active at a time.

* [Gatherer](PICTURE-Gatherer)
* [Personal Set Pictures](PICTURE-Personal_Set_Pictures) - _dev_
* [ScryFall](PICTURE-ScryFall)
* [Slightlymagic](PICTURE-Slightlymagic) - _dev_
### CACHE

Cache plugins will store picture in memory (or disk).. Only one can be active at a time.

* [Cache2k](CACHE-Cache2k)
* [Caffeine](CACHE-Caffeine)
* [File](CACHE-File)
* [Guava](CACHE-Guava)
* [JCS](CACHE-JCS)
* [Memory](CACHE-Memory) - _deprecated_
* [No Cache](CACHE-No_Cache)
### GRADING

Graders plugins allow you to import grading information from the serial number. Multiple can be active.

* [ACG](GRADING-ACG)
* [BGS](GRADING-BGS)
* [CCC Grading](GRADING-CCC_Grading)
* [CGC](GRADING-CGC)
* [European Grading](GRADING-European_Grading)
* [MNT](GRADING-MNT)
* [MTGGrade](GRADING-MTGGrade)
* [MagicCardMarket](GRADING-MagicCardMarket)
* [PCA](GRADING-PCA)
* [PSA](GRADING-PSA) - _dev_
* [SCG](GRADING-SCG)
