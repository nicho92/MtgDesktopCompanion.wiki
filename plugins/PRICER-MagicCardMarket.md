# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/pricer/MagicCardMarket.conf
* Category : PRICER
* Version : 0.22
* Status : BETA
* Need Authenticator : Yes


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
COMMONCHECK|set to true if you want to check price of common rarity cards|Boolean|false|true<br>false<br>|
AUTOMATIC_ADD_CARD_ALERT|set to true if you want to automaticaly add product to your online cart when card is found|Boolean|false|true<br>false<br>|
MAX|Max result to return|Number|10|Any value between 1 and 20<br>|
IS_EXACT|set to 1 f you want to search with the exact cardname|Text||<br>1<br>|
LANGUAGE_ID|1 - English, 2 - French, 3 - German,4 - Spanish, 5 - Italian,6 - Simplified Chinese,7 - Japanese, 8 - Portuguese, 9 - Russian,10 - Korean,11 - Traditional Chinese|Text|1|Any value between 1 and 11<br>|
MIN_CONDITION||Text|Minimum condition for filter.  (MT for Mint > NM for Near Mint > EX for Exellent > GD for Good > LP for Light Played > PL for Played > PO for Poor). Separated by comma|MT<br>NM<br>EX<br>EX<br>GD<br>LP<br>PL<br>PO<br>|
FILTER_COUNTRY| Filter users country for results. Separated by comma|Text|EN,FR||
USER_ARTICLE|Set to true if you want to check prices from users stock. False will return average|Boolean|true|true<br>false<br>|


# Configure the authenticator

APP_TOKEN

APP_SECRET

APP_ACCESS_TOKEN

APP_ACCESS_TOKEN_SECRET

