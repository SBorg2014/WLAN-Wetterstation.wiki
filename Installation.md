Die Installation bedarf zwar etwas Aufwand, stellt aber selbst für Ungeübte kein unüberwindbares Hindernis dar und sollte binnen kurzer Zeit erledigt sein.

**Voraussetzung:** 
- ein Device auf dem Linux (welches ist nicht maßgeblich) läuft, auf dem später die Datenaufbereitung erfolgt
- ein PC zum einrichten (wir nehmen hier mal einen Rechner mit Windows)
- ein Netzwerk (Device -- Windows-PC -- WLAN-Wetterstation)
- zumindest temporär einen Internetzugang
- einen Terminal-Client zum verbinden Windows-PC <--> Linux-Device wie bspw. *Putty** oä.
- der Einfachheit halber ein Datentransferprogramm wie bspw. WinSCP*
- eine WLAN fähige Wetterstation die ihre Daten im "Wunderground"-Format sendet  

\* In der Anleitung werden diese beiden Programme nun exemplarisch genannt

Das Linux-Device kann z.B. der ioBroker-Server selbst sein (solange er unter Linux läuft), ein Raspberry PI, ein x-beliebiger Linux-Rechner usw. Wenn wir die Daten durchgängig haben möchten, muss er eben nur 24/7* laufen. Die Hardwareausstattung des Systems ist dabei nicht entscheidend. Es wird bei der Abarbeitung nur kurzfristig etwas CPU-Leistung und Arbeitsspeicher gefordert, diese sind aber minimal und nur extrem kurz. Keine Sorge, ein Uralt-PI ist dafür mehr als überdimensioniert, selbst wenn er gleichzeitig noch andere Dinge verrichten soll.  

*24/7 = 24 Stunden am Tag, 7 Tage die Woche, oder einfach ausgedrückt _immer/rund um die Uhr_

### Einstellungen in der WS VIEW App 

Um die Daten der WLAN-Wetterstation einlesen zu können, sind in der App einige Einstellungen vorzunehmen. Dies kann entweder bei der Erstinstallation oder auch später erfolgen (In den App-Einstellungen unter "Device List"). Aktuelle Version der App erforderlich, damit "customized server" überhaupt erst erscheint (am Ende der möglichen Wetterdienste). 

![Relevante Einstellungen in WS View](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/WS_View_Config_Felder.png)

1) Customized Server: muss eingeschaltet sein (Enable)
2) Protocol type same as: Wunderground auswählen
3) Server IP/Hostname: IP-Adresse des Rechners der die Daten verarbeiten soll (im Format xxx.xxx.xxx.xxx), dorthin werden die Daten gesendet
4) Path: wird wie angegeben belassen
5) Station ID: Name der Wetterstation, wird derzeit nicht benötigt, kann jedoch beliebig eingegeben werden
6) Station Key: Passwort der Wetterstation, wird derzeit nicht benötigt, kann jedoch beliebig eingegeben werden
7) Port: Die Portnummer ist innerhalb des zulässigen Bereichs beliebig wählbar, muss aber frei sein. Wird später in der Datei _wetterstation.conf_ benötigt (_**WS_PORT**_)
8) Upload interval: zeitliche Schrittweite der Datensendung, wird ebenso in der Datei _wetterstation.conf_ benötigt (_**WS_POLL**_)

### Vorbereitung zur Installation
Zuerst laden wir uns das kpl. Package von GitHub herunter: auf der Hauptseite des Projektes **Clone or Download** --> __Download ZIP__, speichern und entpacken diese.


**Benötigte Adapter**

Um WLAN-Wetterstation verwenden zu können ist der **Simple RESTful API** Adapter im ioBroker zu installieren (im ioBroker links auf "Adapter" und in Suchfeld "Filter" "simple" eingeben, den Adapter auswählen und unter "Installieren" auf das PLUS-Symbol klicken). Nach der Installation des Adapters sind keine weiteren Einstellungen nötig, zu **notieren** ist allerdings die Portnummer des Adapters. Dazu links auf "Instanzen" und den simple-api.x (x steht für eine Zahl meist 0, je nach Anzahl der Instanzen) mit einem Klick auf den Gabelschlüssel öffnen. Hieraus kann der Port entnommen werden (meist 8087). Dieser Port wird in der Datei _wetterstation.conf_ unter _**IPP**_ benötigt.

**Benötigte Packages für den Linux-Client**

Das Vorhandensein der Funktion "bc" ist notwendig. Ist diese Funktion nicht installiert, muss sie mit root-Rechten installiert werden. Dazu verbinden wir uns mittels Putty mit dem Linux-Client und führen ein `sudo apt-get install -y bc` (sofern aktuell keine root-Rechte des Users vorliegen) aus.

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

