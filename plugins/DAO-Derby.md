# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/dao/Derby.conf
* Category : DAO
* Version : 10.17
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
PASS|password of the connected user|Text|pass||
SERVERPORT|listening port of the database|Text||Any value between 1024 and 65535<br>|
DB_NAME|database name|Text|derbyDB||
LOGIN|user allowed to connect to the database|Text|login||
PARAMS|JDBC parameters append to the url|Text|||
SERVERNAME|server name or ip where database is stored|Text|$USER_HOME/\.magicDeskCompanion\data\derbyDB||
