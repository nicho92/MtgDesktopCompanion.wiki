Plugins extend and implement various functions in MTG Companion. There are a number of different categories of plugins, each with their own configuration and purpose. Check the page for the specific plugin for information on how to configure it.



Some plugins are still under development. If a plugin is in a DEV status be aware that there could be issues with it. 

DEPRECATED one, will be removed in the future

### GRADING

Graders plugins allow you to import grading information from the serial number. Multiple can be active.

* ![](https://raw.githubusercontent.com/nicho92/MtgDesktopCompanion/refs/heads/master/src/main/resources/icons/plugins/pca.png)[PCA](GRADING-PCA)
* [PSA](GRADING-PSA) - _dev_
* [MTGGrade](GRADING-MTGGrade)
* [European Grading](GRADING-European_Grading)
* [BGS](GRADING-BGS)
* [CGC](GRADING-CGC)
* [MNT](GRADING-MNT)
* [SCG](GRADING-SCG)
* [MagicCardMarket](GRADING-MagicCardMarket)
* [CCC Grading](GRADING-CCC_Grading)
* [ACG](GRADING-ACG)
### TRACKING

Tracker plugin get parcel's tracking for your transactions. Multiple can be active.

* [La Poste](TRACKING-La_Poste)
* [DHL](TRACKING-DHL)
* [UPS](TRACKING-UPS)
* [MondialRelay](TRACKING-MondialRelay)
### GED

Store files or pictures in the app. Only one can be active at a time.

* [Memory](GED-Memory)
* [Zip](GED-Zip)
* [DAO](GED-DAO)
### TOKEN

Token plugins pull the token product data for Magic cards. Only one can be active at a time.

* [Cockatrice](TOKEN-Cockatrice) - _beta_
* [MTGJson](TOKEN-MTGJson)
### POOL

Pool will allow you to cache and manage connections to the selected DAO. Only one can be active at a time.

* [DBCP2](POOL-DBCP2)
* [Hikari](POOL-Hikari)
* [No Pool](POOL-No_Pool)
* [C3P0](POOL-C3P0)
### GENERATOR

 Help your to have right syntax card's body for your builder. Only one can be active at a time.

* [Markov](GENERATOR-Markov)
### STRATEGY

technical plugin for card recognition. Only one can be active at a time.

* [Full Scan](STRATEGY-Full_Scan)
* [Perceptual hashing](STRATEGY-Perceptual_hashing)
### SEALED

Sealed plugins pull the sealed product data for Magic cards. Only one can be active at a time.

* [MTG Companion](SEALED-MTG_Companion)
* [MTGJson](SEALED-MTGJson) - _dev_
### IA

help you to get information about cards, or build decks. Only one can be active at a time.

* [ChatGPT](IA-ChatGPT)
* [ChatSonic](IA-ChatSonic)
* [Json](IA-Json)
* [LLama](IA-LLama) - _dev_
### EXPORT

Import/Export plugins give the ability to add cards from various sites and files and export your collection to various formats. Multiple can be active.

* [Manual](EXPORT-Manual)
* [Website](EXPORT-Website)
* [ClipBoard](EXPORT-ClipBoard)
* [Price Catalog](EXPORT-Price_Catalog) - _beta_
* [Cockatrice](EXPORT-Cockatrice) - _dev_
* [CSV](EXPORT-CSV) - _beta_
* [PDF](EXPORT-PDF)
* [MTGO](EXPORT-MTGO) - _beta_
* [Json](EXPORT-Json)
* [XML](EXPORT-XML)
* [OCTGN](EXPORT-OCTGN)
* [DCI Deck Sheet](EXPORT-DCI_Deck_Sheet)
* [MKM File](EXPORT-MKM_File) - _beta_
* [Apprentice](EXPORT-Apprentice) - _beta_
* [MagicCardMarket](EXPORT-MagicCardMarket) - _beta_
* [XMage](EXPORT-XMage) - _beta_
* [MagicWorkStation](EXPORT-MagicWorkStation) - _deprecated_
* [MTGArena](EXPORT-MTGArena) - _dev_
* [MTGStocks](EXPORT-MTGStocks) - _dev_
* [DeckBox](EXPORT-DeckBox) - _beta_
* [EchoMTG](EXPORT-EchoMTG)
* [CardCastle](EXPORT-CardCastle) - _beta_
* [Archidekt](EXPORT-Archidekt) - _beta_
* [DelverLens](EXPORT-DelverLens) - _beta_
* [DeckedBuilder](EXPORT-DeckedBuilder) - _beta_
* [Webcam](EXPORT-Webcam)
* [MKM CSV File](EXPORT-MKM_CSV_File) - _beta_
* [WooCommerce](EXPORT-WooCommerce)
* [Forge](EXPORT-Forge) - _beta_
* [Magarena](EXPORT-Magarena) - _beta_
* [Image](EXPORT-Image) - _dev_
* [Card Kingdom](EXPORT-Card_Kingdom)
* [MTGArena Collection](EXPORT-MTGArena_Collection)
* [MTGStand](EXPORT-MTGStand) - _beta_
* [Personal Export](EXPORT-Personal_Export)
* [TCGPlayer](EXPORT-TCGPlayer) - _beta_
* [CardTrader](EXPORT-CardTrader)
* [CardTrader WantList](EXPORT-CardTrader_WantList)
* [MTGCompanion Announces](EXPORT-MTGCompanion_Announces) - _dev_
* [LigaMagic](EXPORT-LigaMagic)
* [UrzaGatherer](EXPORT-UrzaGatherer) - _dev_
* [Magic Album](EXPORT-Magic_Album) - _dev_
* [Card Kingdom CSV](EXPORT-Card_Kingdom_CSV) - _beta_
* [Manabox](EXPORT-Manabox) - _beta_
* [MTGO XML](EXPORT-MTGO_XML)
* [MoxField](EXPORT-MoxField) - _beta_
* [System ClipBoard](EXPORT-System_ClipBoard)
* [CardSphere](EXPORT-CardSphere) - _beta_
* [MagicManager](EXPORT-MagicManager) - _beta_
* [ZCart](EXPORT-ZCart) - _beta_
* [DragonShield](EXPORT-DragonShield) - _beta_
* [Yaml](EXPORT-Yaml)
* [TCGHome](EXPORT-TCGHome) - _dev_
### SCRIPT

Scripts engines for scripting tasks module. Multiple can be active.

* [Groovy](SCRIPT-Groovy)
* [Javascript](SCRIPT-Javascript) - _dev_
* [Python](SCRIPT-Python)
### DECKSNIFFER

DeckSniffer plugin imports decks provided in external website. Multiple can be active.

* [TappedOut](DECKSNIFFER-TappedOut)
* [MTGoldFish](DECKSNIFFER-MTGoldFish)
* [LotusNoir](DECKSNIFFER-LotusNoir)
* [DeckStats](DECKSNIFFER-DeckStats)
* [TCGPlayer](DECKSNIFFER-TCGPlayer)
* [MTGSalvation](DECKSNIFFER-MTGSalvation)
* [MTGDecks](DECKSNIFFER-MTGDecks)
* [Aetherhub](DECKSNIFFER-Aetherhub) - _dev_
* [MTGJson](DECKSNIFFER-MTGJson)
* [MTGADecks](DECKSNIFFER-MTGADecks) - _deprecated_
* [Archidekt](DECKSNIFFER-Archidekt) - _dev_
* [Magic-Ville](DECKSNIFFER-Magic-Ville)
* [MTGArena](DECKSNIFFER-MTGArena)
* [MoxField](DECKSNIFFER-MoxField)
### PROVIDER

Cards plugins pull the card data for Magic cards. Only one can be active at a time.

* [Personnal Data Set Provider](PROVIDER-Personnal_Data_Set_Provider) - _dev_
* [ScryFall](PROVIDER-ScryFall) - _beta_
* [MTGSQLive](PROVIDER-MTGSQLive)
* [MTGJson5](PROVIDER-MTGJson5) - _deprecated_
### WALLPAPER

 External wallpapers for your computer or your simulator background. Multiple can be active.

* [Art of Mtg](WALLPAPER-Art_of_Mtg)
* [File](WALLPAPER-File)
* [Imgur](WALLPAPER-Imgur)
* [DeviantArt](WALLPAPER-DeviantArt) - _dev_
### SERVER

Enable background service for your companion. Multiple can be active.

* [Json Http Server](SERVER-Json_Http_Server)
* [Web UI Server](SERVER-Web_UI_Server) - _dev_
* [Alert Trend Server](SERVER-Alert_Trend_Server)
* [Oversight Server](SERVER-Oversight_Server)
* [Alert Price Checker](SERVER-Alert_Price_Checker)
* [Discord](SERVER-Discord)
* [CardShake cache server](SERVER-CardShake_cache_server)
* [MXBean Server](SERVER-MXBean_Server)
* [Qwartz](SERVER-Qwartz)
* [WebShop](SERVER-WebShop) - _dev_
* [Price Web Server](SERVER-Price_Web_Server) - _dev_
* [Web Dashboard Monitor](SERVER-Web_Dashboard_Monitor)
* [Collections web server](SERVER-Collections_web_server)
* [WebTraders](SERVER-WebTraders) - _dev_
* [ActiveMQ](SERVER-ActiveMQ)
* [Jolokia](SERVER-Jolokia)
* [Hawtio](SERVER-Hawtio)
### EXTERNAL_SHOP

external shop can interact with your stock  and synchronisation from your onlines stores. Only one can be active at a time.

* [MagicCardMarket](EXTERNAL_SHOP-MagicCardMarket)
* [MTG Companion](EXTERNAL_SHOP-MTG_Companion)
* [WooCommerce](EXTERNAL_SHOP-WooCommerce)
* [CardTrader](EXTERNAL_SHOP-CardTrader)
* [Shopify](EXTERNAL_SHOP-Shopify)
* [CS Cart](EXTERNAL_SHOP-CS_Cart) - _dev_
### SHOPPER

Shoppers allow you to import transaction on external shop. Multiple can be active.

* [Magic-Ville](SHOPPER-Magic-Ville) - _beta_
* [Philibert](SHOPPER-Philibert) - _beta_
* [MagicCorporation](SHOPPER-MagicCorporation) - _beta_
* [PlayIn](SHOPPER-PlayIn) - _beta_
### NETWORK

Will connecte you to external MTGCompanion messaging service. Only one can be active at a time.

* [ArtemisMQ](NETWORK-ArtemisMQ)
### PICTURE

Pictures plugins will get card's images. Only one can be active at a time.

* [Gatherer](PICTURE-Gatherer)
* [Personal Set Pictures](PICTURE-Personal_Set_Pictures) - _dev_
* [ScryFall](PICTURE-ScryFall)
* [Slightlymagic](PICTURE-Slightlymagic) - _dev_
### COMBO

 Pull combo for magic cards. Multiple can be active.

* [Magic-Ville](COMBO-Magic-Ville)
* [SMF](COMBO-SMF)
### DASHBOARD

Dashboard plugin will get card trading and prices history on online plateform. Only one can be active at a time.

* [MTGoldFish](DASHBOARD-MTGoldFish)
* [MTGPrice](DASHBOARD-MTGPrice) - _dev_
* [MTGStocks](DASHBOARD-MTGStocks) - _beta_
* [EchoMTG](DASHBOARD-EchoMTG) - _dev_
### PRICER

Pricer plugins pull pricing data for cards from various sources. Multiple can be active.

* [MagicCardMarket](PRICER-MagicCardMarket) - _beta_
* [Ebay](PRICER-Ebay)
* [Magic-Ville](PRICER-Magic-Ville) - _dev_
* [TCGPlayer](PRICER-TCGPlayer) - _beta_
* [MTGPrice](PRICER-MTGPrice) - _beta_
* [Card Kingdom](PRICER-Card_Kingdom) - _beta_
* [StarCityGame](PRICER-StarCityGame)
* [Parkage](PRICER-Parkage)
* [Mypcards](PRICER-Mypcards) - _beta_
* [MagicCorporation](PRICER-MagicCorporation)
* [UnderGroundSea](PRICER-UnderGroundSea)
* [MTGStand](PRICER-MTGStand)
* [Mkm](PRICER-Mkm) - _beta_
* [BigOrBitCards](PRICER-BigOrBitCards)
* [CardTrader](PRICER-CardTrader) - _dev_
* [CardSphere](PRICER-CardSphere)
* [PlayIn](PRICER-PlayIn) - _beta_
### NEWS

Retrieves news from external MTG online websites. Multiple can be active.

* [RSS](NEWS-RSS)
* [Twitter](NEWS-Twitter) - _dev_
* [MagicCorporation](NEWS-MagicCorporation) - _dev_
### CACHE

Cache plugins will store picture in memory (or disk).. Only one can be active at a time.

* [File](CACHE-File)
* [Memory](CACHE-Memory) - _deprecated_
* [No Cache](CACHE-No_Cache)
* [JCS](CACHE-JCS)
* [Guava](CACHE-Guava)
* [Cache2k](CACHE-Cache2k)
* [Caffeine](CACHE-Caffeine)
### NOTIFIER

Notifier will allow you to forward any notifications to another plateform. Multiple can be active.

* [Console](NOTIFIER-Console)
* [email](NOTIFIER-email)
* [Tray](NOTIFIER-Tray)
* [Null](NOTIFIER-Null)
* [Swing](NOTIFIER-Swing)
* [Telegram](NOTIFIER-Telegram)
* [Discord](NOTIFIER-Discord)
* [DorkBox](NOTIFIER-DorkBox)
### INDEXER

Indexer will index the whole selected cards provider database, to enable fast search and data indexation.. Only one can be active at a time.

* [Lucene](INDEXER-Lucene)
### DAO

Database plugins select the database that will hold the information you enter into MTG Companion. Only one can be active at a time. Be very careful changing this setting. You will need to export your database to the new database in the Configuration tab if you want to change this. Only one can be active at a time.

* [Redis](DAO-Redis) - _dev_
* [MySQL](DAO-MySQL)
* [PostGreSQL](DAO-PostGreSQL)
* [MongoDB](DAO-MongoDB) - _beta_
* [hSQLdb2](DAO-hSQLdb2)
* [MariaDB](DAO-MariaDB)
* [SQLite](DAO-SQLite)
* [h2](DAO-h2) - _beta_
* [Derby](DAO-Derby)
* [Firebird](DAO-Firebird) - _dev_
* [TrinoDB](DAO-TrinoDB) - _dev_
### EDITOR

 Rendering your card's creation. Only one can be active at a time.

* [MTGCard Maker](EDITOR-MTGCard_Maker)
* [MtgDesign](EDITOR-MtgDesign) - _beta_
* [FunCardMaker](EDITOR-FunCardMaker) - _beta_
