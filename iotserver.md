Der Iot Server reagiert standart mässig auf port 5050

wird mit einem JSON string gesteuert 

das erste was er immer brauch ist funktion:x

* [funktion]
* * [add]

ein neuer iot slave wird angemeldet

* * [stop]

löscht den IoT client aus seinem speicher und gibt den client den stop befehl

* * [check]

gibt den IotSlave standart werte wieder unterschiedliche standart werte wieder 

1. ['sensor'] er soll sensor daten ausgeben
1. ['update'] wenn sich mehr daten im server befinden
1. ['tsupdate'] wenn der timeslot sich updaten soll
1. ['stop'] jegliche ausführung unterbinden
1. ['kill'] programm terminiern

* * [timeslice]

gibt array mit den verfügbaren zeiten wieder

* * [sensor]

neue variable (sensor:x)

* [sensor]
* * [new]

gibt als rückwert einen 10 stelligen schlüssel wieder

* * [start]

gibt dem iotslave ein Start signal wenn ein multiplexer installiert ist 

* * [deliver]

wenn der iotslave daten von den sensoren sendet

* * [return]

gibt ein array mit allen daten wieder 

* [iot]
Befindet sich noch im aufbau 
