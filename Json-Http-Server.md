Provide a json backend server.
This plugin is needed for [Web UI Server](https://github.com/nicho92/MtgDesktopCompanion/wiki/Web-UI-Server)
![](img/restServer.png)

# Technical information
File Location : $USER_HOME/.magicDeskCompanion/servers/Json Http Server.conf

# Configure the plugin
MIME= _string_ : default response header. Do not modify

ENABLE_GZIP= _true|false_ : if true, response will have Content-Encoding=gzip. 

AUTOSTART= _true|false_ : if true, the server will be launched when mtg companion start.

CACHE_TIMEOUT= integer : number of minute after last object reading before expiration

SERVER-PORT= _number_ : listening port for the server

Access-Control-Request-Method= _GET|PUT|POST|DELETE|OPTIONS_ : allowed request methods, separated by ,

Access-Control-Allow-Origin= _list_ : allowed domains to request, separated by ,

Access-Control-Allow-Headers= allowed header attributes, separated by ,

THREADS= _number_ : max number of threads