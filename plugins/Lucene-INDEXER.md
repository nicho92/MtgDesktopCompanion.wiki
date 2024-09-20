# Technical information

File Location : $USER_HOME/.magicDeskCompanion/indexer/Lucene.conf

Category :INDEXER

Status : STABLE

Need Authenticator : No



# Configure the plugin

fields : _Text_ : cost,text,scryfallId,numbercolor,type,cmc,rarity,extraLayout,rotatedCardName,borderless,showcase,extend,timeshifted,retro

DIRECTORY : _Text_ : $USER_HOME\.magicDeskCompanion\data\luceneIndex

boost : _Boolean_ : false

minTermFreq : _Number_ : 1

maxResults : _Number_ : 20

