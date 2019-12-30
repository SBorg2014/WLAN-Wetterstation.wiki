## Willkommen im WLAN-Wetterstation Wiki!

Mit diesem Projekt ist es möglich die Wetterdaten einer WLAN-Wetterstation im ioBroker zur weiteren Verwendung darzustellen. Sie können somit zur Steuerung verschiedenster Arten benutzt werden, oder einfach nur zur Darstellung mittels bspw. VIS und Flot:

***Windgeschwindigkeit über 30km/h --> fahre Markise ein***    
  
### Bisher werden unterstützt:
* Innentemperatur
* Aussentemperatur
* Taupunkt
* Chillfaktor
* Luftfeuchtigkeit Innen
* Luftfeuchtigkeit Außen
* Windgeschwindigkeit
* Windgeschwindigkeit maximal
* Windrichtung
* Luftdruck absolut
* Luftdruck relativ
* Regenmenge aktuell
* Regenmenge Tag
* Regenmenge Woche
* Regenmenge Monat
* Sonnenstrahlung
* UV_Index
* Zeitpunkt der Messung (UTC)

### Einstellungen in der WS VIEW App 

Um die Daten der WLAN-Wetterstation einlesen zu können, sind in der App einige Einstellungen vorzunehmen. Dies kann entweder bei der Erstinstallation oder auch später erfolgen (In den App-Einstellungen unter "Device List"). Aktuelle Version der App erforderlich, damit "customized server" überhaupt erst erscheint (am Ende der möglichen Wetterdienste). 

![Relevante Einstellungen in WS View](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/WS_View_Config_Felder.png)

1) Customized Server: muss eingeschaltet sein (Enable)
2) Protocol type same as: Wunderground auswählen
3) Server IP/ Hostname: IP-Adresse des ioBroker (im Format xxx.xxx.xxx.xxx), dorthin werden die Daten gesendet
4) Path: wird wie angegeben belassen
5) Station ID: Name der Wetterstation, wird derzeit nicht benötigt, kann jedoch beliebig eingegeben werden
6) Station Key: Passwort der Wetterstation, wird derzeit nicht benötigt, kann jedoch beliebig eingegeben werden
7) Port: Die Portnummer ist innerhalb des zulässigen Bereichs beliebig wählbar, wird später in der Datei wetterstation.conf benötigt
8) Upload interval: zeitliche Schrittweite der Datensendung, wird ebenso in der Datei wetterstation.conf benötigt

### Benötigte Adapter

Um WLAN-Wetterstation verwenden zu können ist der Simple RESTful API Adapter zu installieren (Im ioBroker links auf "Adapter" und in Suchfeld "Filter" "simple" eingeben, den Adapter auswählen und unter "Installieren" auf das PLUS-Symbol klicken). Nach der Installation des Adapters sind keine weiteren Einstellungen nötig, zu **notieren** ist allerdings die Portnummer des Adapters. Dazu links auf "Instanzen" und den simple-api.x (x steht für eine Zahl meist 0, je nach Anzahl der Instanzen) mit einem Klick auf den Gabelschlüssel öffnen. Hieraus kann der Port entnommen werden (meist 8087). Dieser Port wird in der Datei wetterstation.conf benötigt.

### Benötigte Packages

Das Vorhandensein der Funktion "bc" ist notwendig, ist diese Funktion nicht installiert muss sie mit root-Rechten installiert werden. Dazu "sudo apt-get install bc" (sofern aktuell keine root-Rechte des Users vorliegen) ausführen.
