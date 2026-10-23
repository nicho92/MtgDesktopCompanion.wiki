# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/dao/MySQL.conf
* Category : DAO
* Version : 26.10
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
PASS|password of the connected user|Text|pass||
SERVERPORT|listening port of the database|Number|3306|Any value between 1024 and 65535<br>|
DB_NAME|database name|Text|mtgdesktopclient||
LOGIN|user allowed to connect to the database|Text|login||
PARAMS|JDBC parameters append to the url|Text|?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC&autoReconnect=true&useServerPrepStmts=TRUE||
SERVERNAME|server name or ip where database is stored|Text|localhost||
