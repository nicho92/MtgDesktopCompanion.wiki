# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/dao/TrinoDB.conf
* Category : DAO
* Version : 463.0
* Status : DEV
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
PASS|password of the connected user|Text|||
SERVERPORT|listening port of the database|Number|8080|Any value between 1024 and 65535<br>|
DB_NAME|database name|Text|catalog/schema||
LOGIN|user allowed to connect to the database|Text|trino||
PARAMS|JDBC parameters append to the url|Text|||
SERVERNAME|server name or ip where database is stored|Text|localhost||
