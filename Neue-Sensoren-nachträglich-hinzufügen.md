Falls im Javascript-Adapter das *wetterstation.js*-Skript (oder wie ihr es genannt hattet) zum Anlegen der Datenpunkte im ioB nicht mehr vorhanden ist, zuerst aktuelle Version von GitHub laden und wieder im Javascript-Adapter anlegen und Inhalt einfügen. <br>
Nun die Anzahl der entsprechenden Sensoren im Skript eintragen (zB. sind 3x DH50 ganz neu hinzugekommen): 
```
let DP50  = 3;  // Anzahl der DP50/WH31 Sensoren  (max. 8 Stück)
``` 
Skript speichern, starten, paar Sekunden warten und Skript stoppen (und ggf. löschen). 
   
Wurden die Sensoren bereits erfolgreich am Display/Gateway angemeldet (hier sei auf die Bedienungsanleitung der Sensoren/Display/Gateway) verwiesen, müssen wir noch die Sensoren in der *wetterstation.conf* eintragen:
```
ANZAHL_DP50=3
```
Nun genügt noch ein `systemctl restart wetterstation` im Terminal und kurze Zeit später sollten die Messwerte in den neuen Datenpunkten eintreffen.
