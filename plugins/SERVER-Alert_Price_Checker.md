# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/server/Alert Price Checker.conf
* Category :SERVER
* Version :1.5
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
AUTOSTART|Run server at startup|Boolean|false|true<br>false<br>|
NOTIFIER|select the notifiers where you wan't to send the information. Separated by comma. See [plugins](Plugins#notifier)|Text|Tray||
TIMEOUT_MINUTE|Timeout in minute where server will do the job|Number|120|Any value from 1<br>|
