# Technical information

File Location : $USER_HOME/.magicDeskCompanion/pool/DBCP2.conf

Category :POOL

Status : STABLE

Need Authenticator : No



# Configure the plugin

timeBetweenEvictionRunsMILLIS : _Text_ : -1

validationQuery : _Text_ : 

testOnCreate : _Boolean_ : false

rollbackOnReturn : _Boolean_ : true

logExpiredConnections : _Boolean_ : true

poolPreparedStatements : _Boolean_ : false

defaultQueryTimeoutSeconds : _Text_ : 

maxConnLifetimeMILLIS : _Number_ : -1

maxIdle : _Number_ : 8

maxWaitMILLIS : _Number_ : PT-0.001S

maxOpenPreparedStatements : _Number_ : -1

testWhileIdle : _Boolean_ : false

jmxName : _Text_ : org.magic.api:type=Pool,name=DBCP2

autoCommitOnReturn : _Boolean_ : true

defaultAutoCommit : _Boolean_ : true

minIdle : _Number_ : 0

minEvictableIdleTimeMILLIS : _Text_ : 1800000

defaultReadOnly : _Boolean_ : false

initialSize : _Number_ : 3

softMinEvictableIdleTimeMILLIS : _Text_ : -1

numTestsPerEvictionRun : _Number_ : 3

testOnBorrow : _Boolean_ : true

lifo : _Boolean_ : true

accessToUnderlyingConnectionAllowed : _Boolean_ : false

maxTotal : _Number_ : 8

testOnReturn : _Boolean_ : false

validationQueryTimeoutSeconds : _Number_ : -1

evictionPolicyClassName : _Text_ : org.apache.commons.pool2.impl.DefaultEvictionPolicy

cacheState : _Boolean_ : true

fastFailValidation : _Boolean_ : false

