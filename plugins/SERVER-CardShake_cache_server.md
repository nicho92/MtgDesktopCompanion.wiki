# Technical information

File Location : $USER_HOME/.magicDeskCompanion/server/CardShake cache server.conf

Category :SERVER

Status : STABLE

Need Authenticator : No



# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
THREAD_PAUSE|Timeout in minute between each query. Used when external source block for ddos|Number|2000|Any value from 2000\\|
COLLECTION|Choose the collection for the price caching|Text|Library||
AUTOSTART|Run server at startup|Boolean|false|true\\false\\|
TIMEOUT_MINUTE|Timeout in minute when server will do the job|Number|1440|Any value from 1\\|
