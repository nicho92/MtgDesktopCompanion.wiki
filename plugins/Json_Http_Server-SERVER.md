# Technical information

File Location : $USER_HOME/.magicDeskCompanion/server/Json Http Server.conf

Category :SERVER

Status : STABLE

Need Authenticator : No



# Configure the plugin

AUTOSTART : _Boolean_ : false

Access-Control-Allow-Origin : _Text_ : *

THREADS : _Number_ : 8

ENABLE_SSL : _Boolean_ : false

INDEX_ROUTES : _Boolean_ : true

KEYSTORE_PASS : _Text_ : changeit

Access-Control-Allow-Headers : _Text_ : Content-Type,Authorization,X-Requested-With,Content-Length,Accept,Origin

ENABLE_GZIP : _Boolean_ : true

KEYSTORE_URI : _Text_ : $USER_HOME\.magicDeskCompanion\data\jetty.jks

Access-Control-Request-Method : _Text_ : GET,PUT,POST,DELETE,OPTIONS

BLOCKED_IPS : _Text_ : 

JWT_SECRET : _Text_ : +i6vb7QnBK3Cv/K0Qt7J8IfDp/SUZDXOPfFl1I5A2XM=

SERVER-PORT : _Number_ : 8080

PRETTY_PRINT : _Boolean_ : false

TIMEOUT_CACHE_MINUTES : _Number_ : 720

JWT_EXPIRATION_MINUTES : _Number_ : 60

JWT_REFRESH_EXPIRATION_MINUTES : _Number_ : 21600

