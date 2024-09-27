# Technical information

File Location : $USER_HOME/.magicDeskCompanion.test/indexer/Lucene.conf

Category :INDEXER

Status : STABLE

Need Authenticator : No



# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
| ------- | ------------------ |-------|-------|-------|
DIRECTORY|Directory where are stored files|Text|$USER_HOME\.magicDeskCompanion.test\data\luceneIndex||
maxResults|set max return result of similar query|Number|20|[Any value from 1]|
boost|enable Document level field boosting|Boolean|false|[true,false]|
fields|indexed fields for cards. Separated by comma|Text|cost,text,scryfallId,numbercolor,type,cmc,rarity,extraLayout,rotatedCardName,borderless,showcase,extend,timeshifted,retro||
minTermFreq|Sets the frequency below which terms will be ignored in the source doc|Number|1|[Any value from 1]|
