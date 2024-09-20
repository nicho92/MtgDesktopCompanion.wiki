# Technical information

File Location : $USER_HOME/.magicDeskCompanion/cache/JCS.conf

Category :CACHE

Status : STABLE

Need Authenticator : No



# Configure the plugin

jcs.default.cacheattributes.MemoryCacheName : _Text_ : org.apache.commons.jcs.engine.memory.lru.LRUMemoryCache

jcs.default.elementattributes.IsRemote : _Boolean_ : true

jcs.auxiliary.DC.attributes.DiskPath : _Text_ : $USER_HOME\.magicDeskCompanion\data/jcsCache

jcs.default.outputCache.cacheattributes.DiskUsagePatternName : _Text_ : UPDATE

jcs.default.cacheattributes.MaxMemoryIdleTimeSeconds : _Number_ : 3600

jcs.default.elementattributes.IsSpool : _Boolean_ : true

jcs.default.elementattributes.IsLateral : _Boolean_ : true

jcs.auxiliary.DC : _Text_ : org.apache.commons.jcs.auxiliary.disk.indexed.IndexedDiskCacheFactory

jcs.default : _Text_ : DC

jcs.default.cacheattributes.ShrinkerIntervalSeconds : _Number_ : 60

jcs.auxiliary.DC.attributes.MaxPurgatorySize : _Number_ : 10000

jcs.default.cacheattributes : _Text_ : org.apache.commons.jcs.engine.CompositeCacheAttributes

jcs.auxiliary.DC.attributes.MaxKeySize : _Number_ : 10000

jcs.auxiliary.DC.attributes : _Text_ : org.apache.commons.jcs.auxiliary.disk.indexed.IndexedDiskCacheAttributes

jcs.default.cacheattributes.MaxObjects : _Number_ : 200

jcs.auxiliary.DC.attributes.OptimizeAtRemoveCount : _Number_ : 300000

jcs.default.elementattributes : _Text_ : org.apache.commons.jcs.engine.ElementAttributes

jcs.default.cacheattributes.UseMemoryShrinker : _Boolean_ : true

jcs.default.elementattributes.IsEternal : _Boolean_ : false

jcs.default.elementattributes.IdleTime : _Number_ : 1800

jcs.default.elementattributes.MaxLife : _Number_ : 21600

jcs.auxiliary.DC.attributes.ShutdownSpoolTimeLimit : _Number_ : 60

