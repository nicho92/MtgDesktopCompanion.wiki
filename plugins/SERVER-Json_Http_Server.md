# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Json Http Server.conf
* Category :SERVER
* Version :null
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
Access-Control-Allow-Origin|fill the Access-Control-Allow-Origin header|Text|*||
THREADS|Max thread to run|Number|8|Any value between 0 and 8<br>|
ENABLE_SSL|set to true if you want to set the server on https. Need to feel the Keystore fields|Boolean|false|true<br>false<br>|
INDEX_ROUTES|set to true to enable endpoints visibility on index page|Boolean|true|true<br>false<br>|
KEYSTORE_PASS|password to open the keystore|Text|changeit||
Access-Control-Allow-Headers|Fill the Access-Control-Allow-Headers header|Array|Content-Type,Authorization,X-Requested-With,Content-Length,Accept,Origin||
ENABLE_GZIP|set to true to compress stream returned by the server|Boolean|true|true<br>false<br>|
KEYSTORE_URI|File where are stored certificates|Text|$USER_HOME/\.magicDeskCompanion\data\jetty.jks||
Access-Control-Request-Method|allow http request method, separated by comma|Array|GET,PUT,POST,DELETE,OPTIONS|GET<br>PUT<br>POST<br>DELETE<br>OPTIONS<br>|
BLOCKED_IPS|blocked IP. will return 403. Separated by comma|Text|||
JWT_SECRET|JWT server secret token|Text|mOKmEpVG9+izBwvfHNgu//7dYENPzw8/K51TpHZ+FDU=||
SERVER-PORT|listening port for webserver|Number|8080|Any value from 80<br>|
PRETTY_PRINT|set to true if you want to print human readable json. Set to false in production|Boolean|false|true<br>false<br>|
TIMEOUT_CACHE_MINUTES|Timeout in minute for server cache management|Number|720|Any value from 0<br>|
JWT_EXPIRATION_MINUTES|Expiration of the user token in minute|Number|60|Any value from 1<br>|
JWT_REFRESH_EXPIRATION_MINUTES|Expiration of the user refresh token in minutes|Number|21600|Any value from 2<br>|
