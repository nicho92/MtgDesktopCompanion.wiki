configuration for the MagicCardMarket Pricer Plugin : 

# Technical information
File Location : $USER_HOME/.magicDeskCompanion/pricers/MagicCardMarket.conf


# Create your app account
Connect to www.cardmarket.com, and go to your profil

Click on API Setting tab : 

Click on "Create App"

![](./img/mkmaccount.png)


# Configure the Pricer plugin
MAX=_number_ `max result to return`

IS_EXACT=_true|false_ `Change it for exact search name in mkm`

APP_TOKEN=`Fill it with APP TOKEN field`

APP_SECRET=`Fill it with APP SECRET field`

APP_ACCESS_TOKEN=`Fill it with ACCESS TOKEN field`

APP_ACCESS_TOKEN_SECRET=`Fill it with ACCESS TOKEN SECRET field`

MIN_CONDITION=_MT|NM|EX|GD|LP|PL|PO_ `minimum condition(MT for Mint > NM for Near Mint > EX for Exellent > GD for Good > LP for Light Played > PL for Played > PO for Poor)`

USER_ARTICLE=_true|false_ `Looking in user database if true, otherwise looking in Mkm products base`

COMMONCHECK=_true|false_ `if true, common cards will not be requested`

AUTOMATIC_ADD_CARD_ALERT=_true|false_ `if true, if card is lower than alert threshold, article will be add in your shopping cart`

LANGUAGE_ID=_1->11_ `will return only cards of selected language (1 for English; 2 for French; 3 for German; 4 for Spanish; 5 for Italian; 6 for Simplified Chinese; 7 for Japanese; 8 for Portuguese; 9 for Russian; 10 for Korean; 11 for Traditional Chinese)`

FILTER_COUNTRY=_2 letters country code_ `filter with card location (in ex: FR for France)`

WEBSITE=_https\://www.magiccardmarket.eu_  `website url, do not modify`

LOAD_CERTIFICATE=_true|false_ `if true, the website certificate will be updated` 

# Configure the Shopper plugin
(need to configure pricer properties before)

STATES=_bought|paid|sent|received|lost|cancelled_ `import orders from selected states`

# Configure the Import/Export plugin
(need to configure pricer properties before)

QUALITY=GD

LANGUAGES=1,2

MAX_WANTLIST_SIZE=_150_ `Max wantlist size, do not modify`

STOCK_USE=_true|false_ `export cards to stock instead of wantlist`

DEFAULT_QTE=_number_ `default quantity for stock`

