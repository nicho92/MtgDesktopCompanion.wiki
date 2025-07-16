# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/generator/Markov.conf
* Category : GENERATOR
* Version : 2.4
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
CACHE_FILE|File where is stored data|Text|$USER_HOME/\.magicDeskCompanion\data\markov.gen||
TAG_NAME|tagname to replace card name in the oracle text|Text|CARD_NAME||
NGEN|n-factor - the length of each n-gram stored in the model|Number|5|Any value between 2 and 10<br>|
