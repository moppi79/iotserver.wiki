### ISS 
Kurz für IoT Space System
ist ein Message system 
wo mit die  Status veränderugen mitgeteilt werden.
der komplett aufbau 
***
* [10 stellige zufalls zahl]
* * [sender]
* * * [host]
* * * [zone]
* * * [system]
* * * [name]
* * [target] or [update]
* * * [new]
* * * [host]
* * * [zone]
* * * [system]
* * * [name]
* * [data]
* * * [id]
* * * [value]
* * * [typ]
* * * [new]
***

* [10 stellige zufalls zahl]

wird vom system ist system generiert

* * [sender]
* * * [host]
* * * [zone]
* * * [system]
* * * [name]

dieser block wird vollständig vom system generiert

* * [target] or [update]

wird auch vom system gesetzt

Update, wird an alle clients verteilt. es setzt neue werte im GIS oder fügt neue clients/funktionen ins GIS ein

Target, hier wird ein befehl an ein system gesendet. 
es wird vom server direkt an client weiter gegeben, und auch dort nur im ziel system verarbeitet.

* * * [host] ziel host
* * * [zone] zone auf dem Ziel host
* * * [system] target system I²C/SPI/Plugin
* * * [name] name des ziels


* * [data]
* * * [id] eindeutiger name im Ziel system
* * * [value] wert der neu ist 

diese werte wird nur gesetzt bei [update]
* * * [typ] single digit (1/0)/hex (0-255)/text 
* * * [new]

['new'] = 0

wenn nur ein Value im GIS geupdatet wird

['new'] = 1
wenn das system neu ist und auch im GIS komplett eingerichtet werden muss


### GIS

wird jedem plugin/webhost zur verfügung gestellt.

es ist ein grosses Array welches einen einen relativ einfachen aufbau hat. 

* [host]
* * [zone]
* * * [system]
* * * * [name]
* * * * * [ID]
* * * * * * [typ]
* * * * * * [name]
* * * * * * [value]

es wird vom system geplegt und benötigt keine veränderung. 