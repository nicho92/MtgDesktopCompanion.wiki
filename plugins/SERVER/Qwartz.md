# Technical information

File Location : $USER_HOME/.magicDeskCompanion/server/Qwartz.conf

Category :SERVER

Status : STABLE

Need Authenticator : No



# Configure the plugin

org.quartz.plugin.jobInitializer.failOnFileNotFound : _Boolean_ : true

org.quartz.threadPool.threadCount : _Number_ : 3

org.quartz.plugin.jobInitializer.class : _Text_ : org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin

AUTOSTART : _Boolean_ : false

org.quartz.scheduler.instanceName : _Text_ : MTGCompanion-schedule

org.quartz.plugin.jobInitializer.scanInterval : _Number_ : 60

org.quartz.plugin.jobInitializer.fileNames : _Text_ : $USER_HOME\.magicDeskCompanion\data\quartz-config.xml

org.quartz.jobStore.class : _Text_ : org.quartz.simpl.RAMJobStore

