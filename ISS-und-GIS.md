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

* * * [new]

dieser wert wird nur gesetzt bei [update]

* * * [host]
* * * [zone]
* * * [system]
* * * [name]
* * [data]
* * * [id]
* * * [value]
* * * [typ]
* * * [new]




