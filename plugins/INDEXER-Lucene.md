# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/indexer/Lucene.conf
* Category : INDEXER
* Version : 10.6.1
* Status : STABLE
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
DIRECTORY|Directory where are stored files|Text|$USER_HOME/\.magicDeskCompanion\data\luceneIndex||
maxResults|set max return result of similar query|Number|20|Any value > 1<br>|
boost|enable Document level field boosting|Boolean|false|true<br>false<br>|
fields|indexed fields for cards. Separated by comma|Array|cost,text,scryfallId,numbercolor,type,cmc,rarity,extraLayout,rotatedCardName,borderless,showcase,extend,timeshifted,retro|colorIdentity<br>mtgstocksId<br>PT<br>foreignNames<br>showCase<br>subtypes<br>artifact<br>number<br>id<br>text<br>toughness<br>supertypes<br>flavorName<br>productId<br>borderLess<br>loyalty<br>watermarks<br>frameVersion<br>reserved<br>cmc<br>mkmId<br>securityStamp<br>fullType<br>subsets<br>multiColor<br>artist<br>signature<br>rotatedCard<br>asciiName<br>hasContentWarning<br>mtgoCard<br>colors<br>instant<br>defense<br>flippable<br>vehicule<br>finishes<br>power<br>funny<br>colorless<br>mtgArenaId<br>side<br>gameChanger<br>scryfallIllustrationId<br>siege<br>scryfallId<br>storeId<br>url<br>token<br>hybride<br>oversized<br>enchantment<br>permanent<br>reprintedCard<br>doubleFaced<br>arenaCard<br>frameEffects<br>promotypes<br>keywords<br>onlineOnly<br>colorIndicator<br>rulings<br>basicLand<br>conspiracy<br>japanese<br>specialTokenOrExtra<br>hasAlternativeDeckLimit<br>emblem<br>saga<br>extraCard<br>border<br>timeshifted<br>ritual<br>sealed<br>gathererCode<br>legalities<br>flavor<br>typeProduct<br>snow<br>name<br>extendedArt<br>tcgPlayerId<br>edhrecRank<br>bundleCard<br>creature<br>attractionLights<br>rarity<br>multiverseid<br>planeswalker<br>rebalanced<br>companion<br>edition<br>mainFace<br>fullArt<br>legendary<br>extra<br>customMetadata<br>land<br>miracle<br>serialized<br>types<br>cost<br>alternative<br>retro<br>fullName<br>originalReleaseDate<br>classeName<br>storySpotlight<br>layout<br>editions<br>promoCard<br>category<br>producedMana<br>|
minTermFreq|Sets the frequency below which terms will be ignored in the source doc|Number|1|Any value > 1<br>|
