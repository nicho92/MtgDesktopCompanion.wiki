# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Oversight Server.conf
* Category :SERVER
* Version :1.5
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
SORT_FILTER|Select how are sort results to return|Text|DAY_PRICE_CHANGE|DAY_PRICE_CHANGE<br>DAY_PERCENT_CHANGE<br>PRICE<br>|
NOTIFIER|select the notifiers to push information. Separated by comma. See  [Notifiers](Plugins#notifier)|Array|Tray,Console||
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
ALERT_MIN_PERCENT|Percentage threshold of the price variation where notification will be send|Number|40|Any value between 1 and 100<br>|
TIMEOUT_MINUTE|Timeout in minute when server will do the job|Number|120|Any value from 1<br>|
