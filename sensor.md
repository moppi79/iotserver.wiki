in dem ordner /sensor/ werden alle sensoren abgelegt die man benötigt 

der standart aufbau ist:

Klassen name ist der gleiche wie der datei name 

und es benötigt nur eine funktion

def out (self,adress,options)

der output ist ein einzelnes array return({'name':value,'name2':value (etc.)})

## in der konfig
ist ein diktronary was die standart konfig in einem Tuppel speichert 
sensordic = {running-nummber:[adress,'your own options',class name()]

bsp: sensordic = {1:[0x23,'options',bh1750()]}