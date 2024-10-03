# Technical information

File Location : $USER_HOME/.magicDeskCompanion/server/Jolokia.conf

Category :SERVER

Status : STABLE

Need Authenticator : No



# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
PORT|listening port for webserver|Number|8778|Any value from 80\\|
PASS|password for the user allowed to connect to jolokia|Text|jolokia||
AUTOSTART|Run server at startup|Boolean|false|true\\false\\|
HOST|server name or ip|Text|127.0.0.1||
USER|user allowed to connect to jolokia|Text|jolokia||
CONTEXT|context page for the jolokia index|Text|/||
