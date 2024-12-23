# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Collections web server.conf
* Category : SERVER
* Version : 12.0.15
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
KEYSTORE_URI|location of certificates keystore file|Text|$USER_HOME/\.magicDeskCompanion\data\jetty.jks||
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
SERVER-SSL-PORT|listening port for https|Number|443|Any value > 443<br>|
SERVER-PORT|listening port for webserver|Number|80|Any value > 80<br>|
REST_BACKEND_URI|frontal endpoint of Json Http Server|Url|http://localhost:8080||
KEYSTORE_PASS|password for the keystore|Text|changeit||
ALLOW_LIST_DIR|alow root directory listing|Boolean|false|true<br>false<br>|
JSONSERVER_START|Run Json Http server on startup.|Boolean|true|true<br>false<br>|
SSL_ENABLED|Run server with ssl|Boolean|false|true<br>false<br>|
