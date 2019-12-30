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


### Benötigte Adapter

Um WLAN-Wetterstation verwenden zu können ist der Simple RESTful API Adapter zu installieren (Im ioBroker links auf "Adapter" und in Suchfeld "Filter" "simple" eingeben, den Adapter auswählen und unter "Installieren" auf das PLUS-Symbol klicken). Nach der Installation des Adapters sind keine weiteren Einstellungen nötig, zu **notieren** ist allerdings die Portnummer des Adapters. Dazu links auf "Instanzen" und den simple-api.x (x steht für eine Zahl meist 0, je nach Anzahl der Instanzen) mit einem Klick auf den Gabelschlüssel öffnen. Hieraus kann der Port entnommen werden (meist 8087). Dieser Port wird in der Datei wetterstation.conf benötigt.

### Benötigte Packages

Das Vorhandensein der Funktion "bc" ist notwendig, ist diese Funktion nicht installiert muss sie mit root-Rechten installiert werden. Dazu "sudo apt-get install bc" (sofern aktuell keine root-Rechte des Users vorliegen) ausführen.
