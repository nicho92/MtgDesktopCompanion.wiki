
configuration for the Ebay Pricer Plugin : 

# Technical information
File Location : $USER_HOME/.magicDeskCompanion/pricers/ebay.conf


# Create your app account
connect to https://developer.ebay.com/

Click on "Application Access Key"

![](img/ebayaccesskey.png)

Authenticate with your ebay account

Click on "Request keyset" under "Production section"

# Configure the Pricer plugin

API_KEY= `Fill it with App ID field`	
	
COUNTRY= _EBAY-XX_ `fill XX with 2 letters country code. see http://developer.ebay.com/Devzone/finding/Concepts/SiteIDToGlobalID.html `

MAX=_number_ `Max result to return`

KEYWORD=`don't fill it`	

FIXEDPRICE_ONLY= _true|false_ `if true, will search fixed price only auctions. Otherwise, bids and fixed are request`

URL=_url_ ` do not modify it`

WEBSITE=_url_ `do not modify it`		