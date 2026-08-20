# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Discord.conf
* Category : SERVER
* Version : 6.5.0_d89f24a
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
AUTOCOMPLETE_START|Start autocomplete cardname search when user typed x character|Number|3|Any value > 1<br>|
THUMBNAIL_IMAGE|how is integrate the card picture in the response|Text|THUMBNAIL|THUMBNAIL<br>IMAGE<br>|
AUTOSTART|Run bot at startup|Boolean|false|true<br>false<br>|
ACTIVITY_TYPE|The current activity of the bot|Text|WATCHING|PLAYING<br>STREAMING<br>LISTENING<br>WATCHING<br>CUSTOM_STATUS<br>COMPETING<br>|
SHOW_COLLECTIONS|return the collections where the searched card is present|Boolean|false|true<br>false<br>|
CARD_SHAKE_LIMIT|number of results to return when calling for shakers|Number|5|Any value between 1 and 10<br>|
EXTERNAL_LINK|if you want to redirect the response with a external link. Bot will complete the url with scryfallID|Url|https://my.mtgcompanion.org/prices-ui/pages/index.html?id=||
ACTIVITY|textual complement of the bot activity|Text|bees flying||
