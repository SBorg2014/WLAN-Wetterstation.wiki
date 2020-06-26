Pauschal kann man sagen: neue Versionsnummer einer Datei = Austausch derselben<br />

Bei einem neuen Release sollte man immer alle Dateien tauschen. Die *wetterstation.sh* und die *wetterstation.sub* werden nur ersetzt und enthalten keine Einstellungen. Die *wetterstation.js* (bzw. deren Inhalt) kann man im ioBroker einfach per Cut&Paste ersetzen und kurz ausführen. Dies ist eigentlich nur im Falle von neu dazugekommenen Datenpunkten nötig. Schadet aber auch nicht wenn man es im Zweifelsfall ausführt. Bestehende Datenpunkte (und deren Werte) bleiben erhalten, neue werden ggf. angelegt.<br />
Einzig die *wetterstation.conf* muss wieder an die eigenen Gegebenheiten angepasst werden.<br /><br />
Abschließend startet man den Service mittels `systemctl restart wetterstation` neu (ggf. muss noch ein *sudo* davor).<br /><br />
***
Wer gerne die Beta-Releases testen möchte, dem empfehle ich diesbzgl. den offiziellen Thread zum Projekt zu lesen. Dort wird auch immer im Einzelnen erklärt was bei Zwischenupdates zu beachten ist: [ioBroker-Forum](https://forum.iobroker.net/topic/28384/linux-shell-skript-wlan-wetterstation) <br />Lesen kann man dort auch ohne Registrierung