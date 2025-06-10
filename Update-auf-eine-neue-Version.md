Im Installationsverzeichnis `./ws_updater.sh` ausführen.   
Alternativ (falls die aktuell installierte Version kleiner als V2.12.0 ist): im Installationsverzeichnis `bash <(curl -s https://raw.githubusercontent.com/SBorg2014/WLAN-Wetterstation/master/ws_updater.sh)` ausführen.

Die Einstellungen bleiben dabei erhalten. Versionssprünge sind so nicht möglich! Es wird immer bis zum aktuellen Release geupdatet.
 > Falls man ein bestimmte Version installieren möchte, muss diese manuell aus dem Repo geladen werden und die Dateien im Installationsverzeichnis ersetzt werden. Danach muss die **wetterstation.conf** wieder konfiguriert werden (⚠️ *alle* vorherigen Einstellungen gehen bei dieser Methode verloren!). 
       
Die *wetterstation.js* (bzw. deren Inhalt) kann man im ioBroker einfach per Cut&Paste ersetzen und kurz ausführen. Dies ist eigentlich nur im Falle von neu dazugekommenen Datenpunkten nötig. Schadet aber auch nicht wenn man es im Zweifelsfall ausführt. Bestehende Datenpunkte (und deren Werte) bleiben erhalten, neue werden ggf. angelegt.<br />
Einzig die *wetterstation.conf* muss wieder an die eigenen Gegebenheiten angepasst werden falls beim Patchen neue Einstellmöglichkeiten hinzukamen  (**Hinweistexte nach Ausführung beachten**).
  
(Eine Beschreibung zum hinzufügen neuer/weiterer Sensoren findet man hier: [Neue/zusätzliche Sensoren hinzufügen](https://github.com/SBorg2014/WLAN-Wetterstation/wiki/Neue--bzw.-zus%C3%A4tzliche-Sensoren-nachtr%C3%A4glich-hinzuf%C3%BCgen))
<br /><br />
***
Wer gerne die Beta-Releases testen möchte, dem empfehle ich diesbzgl. den offiziellen Thread zum Projekt zu lesen. Dort wird auch immer im Einzelnen erklärt was bei Zwischenupdates zu beachten ist: [ioBroker-Forum](https://forum.iobroker.net/topic/28384/linux-shell-skript-wlan-wetterstation) <br />Lesen kann man dort auch ohne Registrierung