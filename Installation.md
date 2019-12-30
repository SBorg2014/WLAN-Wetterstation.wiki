Die Installation bedarf zwar etwas Aufwand, stellt aber selbst für Ungeübte kein unüberwindbares Hindernis dar und sollte binnen kurzer Zeit erledigt sein.

**Vorraussetzung:** 
- ein Device auf dem Linux (welches ist nicht maßgeblich) läuft, auf dem später die Datenaufbereitung erfolgt
- ein PC zum einrichten (wir nehmen hier mal einen Rechner mit Windows)
- ein Netzwerk (Device -- Windows-PC -- WLAN-Wetterstation)
- zumindest temporär einen Internetzugang
- einen Terminal-Client zum verbinden Windows-PC <--> Linux-Device wie bspw. *Putty* oä.

Das Linux-Device kann z.B. der ioBroker-Server selbst sein (solange er unter Linux läuft), ein Raspberry PI, ein x-beliebiger Linux-Rechner usw. Wenn wir die Daten durchgängig haben möchten, muss er eben nur 24/7* laufen. Die Hardwareausstattung des Systems ist dabei nicht entscheidend. Es wird bei der Abarbeitung nur kurzfristig etwas CPU-Leistung und Arbeitsspeicher gefordert, diese sind aber minimal und nur extrem kurz. Keine Sorge, ein Uralt-PI ist dafür mehr als überdimensioniert, selbst wenn er gleichzeitig noch andere Dinge verrichten soll.

@work...
 ```
 Install: bc (apt install -y bc)<br>
 DP Broker --> JS-Skript<br>
 conf + sh in ein Verzeichnis<br>
 chmod +x wetterstation.sh<br>
 Simple-Restful Adapter installieren<br>
 crontab -e (root) erweitern @reboot /home/iobroker/wetterstation.sh &<br>
 Einstellungen in WS View vornehmen <br>
 Zeitstempel im UTC-Format <br>
```

*24/7 = 24 Stunden am Tag, 7 Tage die Woche, oder einfach ausgedrückt _immer/rund um die Uhr_