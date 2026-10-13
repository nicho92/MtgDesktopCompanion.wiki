# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Jolokia.conf
* Category : SERVER
* Version : 1.7.3
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
PORT|listening port for webserver|Number|8778|Any value > 80<br>|
PASS|password for the user allowed to connect to jolokia|Text|jolokia||
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
HOST|server name or ip|Text|127.0.0.1||
USER|user allowed to connect to jolokia|Text|jolokia||
CONTEXT|context page for the jolokia index|Text|/||
