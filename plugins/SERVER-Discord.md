# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Discord.conf
* Category : SERVER
* Version : 6.0.0-preview_DEV
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
THUMBNAIL_IMAGE|how is integrate the card picture in the response|Text|THUMBNAIL|THUMBNAIL<br>IMAGE<br>|
BLOCKED_USERS|enter here the usernames that are blocked by the bot. The bot will not respond to their queries. Separated by a comma.|Text|||
AUTOSTART|Run bot at startup|Boolean|false|true<br>false<br>|
ACTIVITY_TYPE|The current activity of the bot|Text|WATCHING|PLAYING<br>STREAMING<br>LISTENING<br>WATCHING<br>CUSTOM_STATUS<br>COMPETING<br>|
RESULTS_SHAKES|the number of max results returned by the bot on cardshakes query|Number|10|Any value > 1<br>|
SHOW_COLLECTIONS|return the collections where the searched card is present|Boolean|true|true<br>false<br>|
EXTERNAL_LINK|if you want to redirect the response with a external link. Bot will complete the url with scryfallID|Url|https://my.mtgcompanion.org/prices-ui/pages/index.html?id=||
ACTIVITY|textual complement of the bot activity|Text|bees flying||
PRICE_KEYWORDS|keywords parsed in query message that will activate price search|Array|price,prix,how much,cost||
