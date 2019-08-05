configuration for the MagicCardMarket Pricer Plugin : 

# Create your app account
Connect to www.cardmarket.com, and go to your profil

Click on API Setting tab : 

Click on "Create App"

![](img/mkmaccount.png)


# Configure the plugin

MAX=number `max result to return`

IS_EXACT=true|false `Change it for exact search name in mkm`

APP_TOKEN=`Fill it with APP TOKEN field`

APP_SECRET=`Fill it with APP SECRET field`

APP_ACCESS_TOKEN=`Fill it with ACCESS TOKEN field`

APP_ACCESS_TOKEN_SECRET=`Fill it with ACCESS TOKEN SECRET field`

MIN_CONDITION=MT|NM|EX|GD|LP|PL|PO `minimum condition(MT for Mint > NM for Near Mint > EX for Exellent > GD for Good > LP for Light Played > PL for Played > PO for Poor)`

USER_ARTICLE=true|false `Looking in user database if true, otherwise looking in Mkm products base`

COMMONCHECK=true|false `if true, common cards will not be requested`

AUTOMATIC_ADD_CARD_ALERT=true|false `if true, if card is lower than alert threshold, article will be add in your shopping cart`

LANGUAGE_ID=1->11 will return only cards of selected language (1 for English; 2 for French; 3 for German; 4 for Spanish; 5 for Italian; 6 for Simplified Chinese; 7 for Japanese; 8 for Portuguese; 9 for Russian; 10 for Korean; 11 for Traditional Chinese)

FILTER_COUNTRY=<2 letter country code> `filter with card location`

WEBSITE=https\://www.magiccardmarket.eu  `website url, do not modify`

LOAD_CERTIFICATE=true|false `if true, the website certificate will be updated` 
