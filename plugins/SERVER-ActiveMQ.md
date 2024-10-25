# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/ActiveMQ.conf
* Category :SERVER
* Version :2.37.0
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
ADRESSES|defaults adresses of messaging|Text|trade,news||
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
LISTENERS_TCP|listening endoints.Separated by comma|Text|tcp://192.168.1.147:61616||
SECURITY_ENABLED|Sets whether security is enabled for this server.|Boolean|false|true<br>false<br>|
ENABLE_JMX_MNG|enable the jmx console management|Boolean|true|true<br>false<br>|
RETENTION_DAYS|retention days for the log|Number|7|Any value from 1<br>|
LOG_DIR|Directory where are stored files|Text|$USER_HOME/\.magicDeskCompanion\data\activemq||
