# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/CardShake cache server.conf
* Category : SERVER
* Version : 1.5
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
THREAD_PAUSE|Timeout in minute between each query. Used when external source block for ddos|Number|2000|Any value > 2000<br>|
COLLECTION|Choose the collection for the price caching|Text|Library||
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
TIMEOUT_MINUTE|Timeout in minute when server will do the job|Number|1440|Any value > 1<br>|
