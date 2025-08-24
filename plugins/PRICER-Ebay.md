# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/pricer/Ebay.conf
* Category : PRICER
* Version : 1.19.7
* Status : STABLE
* Need Authenticator : Yes


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
FIXEDPRICE_ONLY|chose if you want to filter to fixed price items|Boolean|false|true<br>false<br>|
MAX|max results to return|Number|10|Any value > 5<br>|
EBAY_MARKETPLACE|choose country market place. Type EBAY_XXX where is is the country code|Text|EBAY_US|EBAY_AT<br>EBAY_AU<br>EBAY_BE<br>EBAY_CA<br>EBAY_CH<br>EBAY_DE<br>EBAY_ES<br>EBAY_FR<br>EBAY_GB<br>EBAY_HK<br>EBAY_IE<br>EBAY_IT<br>EBAY_NL<br>EBAY_PL<br>EBAY_SG<br>EBAY_US<br>|
CCG_CATEG_ID|The id of TCG ebay category|Number|183454|Any value > -1<br>|
FILTER_SET|append the set name to the query|Boolean|true|true<br>false<br>|


# Configure the authenticator

CLIENT_ID

CLIENT_SECRET

