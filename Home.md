ein IoT-Framework,das ganze ist noch im bau 

es besteht aus zwei servern 
[IoT server](https://github.com/moppi79/iotserver/wiki/iotserver) und dem [IoT Slave](https://github.com/moppi79/iotserver/wiki/iotslave)

der IoTserver ist mehr ein proxy. er verwaltet die gesammtheit der clients und verteilt die die [ISS](https://github.com/moppi79/iotserver/wiki/ISS-und-GIS) nachrichten 

das kernstück sind eigentlich IoTslave einheiten
sie haben die kommuniktion zu der [hardware](https://github.com/moppi79/iotserver/wiki/Modul) und [umweltsensoren](https://github.com/moppi79/iotserver/wiki/sensor)
desweiteren findet auch die autonome abhandlung der [Plugins](https://github.com/moppi79/iotserver/wiki/Plugin) statt