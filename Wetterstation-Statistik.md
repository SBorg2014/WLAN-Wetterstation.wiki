Hierbei handelt es sich um ein Javascript für den ioBroker, welches verschiedene Werte für den Vortag, Vorjahresmonat, Jahreswerte und des aktuellen Monats liefert:<br>
![Bild mit Datenpunkten](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Wetterstatistik_DPs.png)<br><br>
**Wichtig: Das Script funktioniert *nur* mit der Default-Datenstruktur des WLAN-Shellskriptes.**<br>
Die Datenpunkte müssen also unter *javascript* oder *0_userdata* liegen. Die Instanz und die weitere Ordnerstruktur ist wahlfrei (kann im Script in den User-Einstellungen konfiguriert werden), der eigentliche Datenpunkt muss dann wieder wie die Defaultbezeichnung des Shell-Skriptes lauten. <br>Beispiele (Außentemperatur der Station):
> javascript.1.test.meinWetter.Aussentemperatur <br>
> 0_userdata.0.Daten.Wetterstation.Aussentemperatur<br>
***   
**Voraussetzung:** laufendes WLAN-Wetterstation Shellscript, laufender Javascript-Adapter im ioBroker, laufende InfluxDB [inkl. logging der benötigten Datenpunkte "Aussentemperatur", "Wind_max" und "Regen_Tag"]<br><br>
**Installation:** wir legen ein neues Javascript (siehe zB. beim [Shell-Skript](https://github.com/SBorg2014/WLAN-Wetterstation/wiki/Installation---Teil-2) *"Anlegen der Datenobjekte im ioBroker"*) im Ordner *common* an. Wie ihr es nennt, und ob ihr es ggf. in einen Unterordner packt, ist euch überlassen. Ihr kopiert nun einfach den gesamten Inhalt von `wetterstation-statistik.js` in das soeben neu angelegte Javascript und speichert es.<br><br>
**Begrifflichkeiten** 
  * **Schedule** = Der Zeitpunkt wann das Skript ausgeführt wird ("Zeitplan" im Skript). Per Default 1:03 Uhr
  * **GradTage** = Bezeichnung der *warmen-*, *kalten-*, *heißen-*, *Frost-* usw. Tage[n]<br><br>

**Konfiguration:** Diese erfolgt im Bereich der "User-Einstellungen" zu Beginn des Skriptes. Sofern man nichts an den Pfad-Einstellungen des Shell-Skriptes geändert hat kann man die Einstellungen so lassen. Andernfalls sind die Pfade anzupassen. Der "Zeitplan" (=wann das Skript läuft und seine Arbeit verrichtet) steht per Default auf 01:03 Uhr Nachts. Ab diesem Zeitpunkt liegt die Statistik bis 23:59 Uhr vom Vortag bereit.<br>
Warum nicht 0:00 Uhr oder ein paar Minuten nach Mitternacht eintragen? Nun, die wenigsten werden wirklich um paar Minuten nach Mitternacht eine aktuelle Statistik benötigen (bis zum Vortag liegt sie sowieso schon vor), aber der Hauptgrund liegt an Influx bzw. an euren Einstellungen. Wenn man viele Messwerte im RAM behält bevor man diese von Influx schreiben lässt (Stichwort "Schreibaktionen sammeln..." im Influx-Adapter), kann es u.U. sein, dass sich noch Messwerte im RAM des Systemes befinden und noch nicht in die InfluxDB geschrieben wurden. Diese würden dann in der Statistik fehlen.<br><br>
Wir können das Skript nun starten und die Datenpunkte werden im angegebenen Ordner angelegt.

![Übersicht der Datenpunkte](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Wetterstatistik_DP_Uebersicht.png)<br><br>
Die Datenpunkte im Einzelnen:
 1. **Control** - zeigt einige Informationen an und dient zur weiteren Konfiguration des Skriptes (Einstellungen die man ggf. öfters ändert oder zB. über die VIS verändern möchte). ***Änderungen werden aus Sicherheitsgründen erst zum Schedule ausgeführt!*** Sonst ein falscher Klick und die Daten wären sofort weg...<br>![Datenpunktordner Control](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Wetterstatistik_DP_Control.png)<br>
  1.1. *AutoDelete_Data* - **[Zahl: 0...n]** wann sollen Daten in **Data** (siehe Punkt 2.) gelöscht werden? (Beispiel 36 wären also nach 3 Jahren). Man sollte mindestens 12 Monate vorhalten, Erklärung warum folgt weiter unten.<br>
  1.2. *Reset_Jahresstatistik* - **[Boolean: true/false]** bei *true* wird die komplette Jahresstatistik zum Schedule resettet. Die Werte werden "genullt" und ggf. (zB. Höchst-/Tiefstwert) auf Extreme gesetzt, damit dann wieder korrekte Höchst-/Tiefstwerte oä. ermittelt werden können.<br>
  1.3. *ScriptVersion* - **[Infotext]** zeigt die aktuelle Versionsnummer des Skriptes an<br>
  1.4. *ScriptVersion_Update* - **[Infotext]** **---** = kein Update auf GitHub verfügbar / **URL** = direkte URL zu GitHub auf das Update<br>
  1.5. *ScriptVersion_UpdateCheck* - **[Boolean: true/false]** bei *false* wird der automatische Update-Check auf GitHub abgeschaltet. Bei *true* wird die Abfrage ausgeführt (nur zum Schedule).<br>
  1.6. *Statusmeldung* - **[Infotext]** Meldungen vom Skript: "Skript gestartet", "erfolgreich", *Fehlermeldung*<br>

 2. **Data**

99999 Werte...
Bitte daran denken: **Es handelt sich hierbei um eine Statistik, d.h. die Daten können immer erst mit einem Tag Verspätung angezeigt werden!** Ich kann erst bspw. eine Durchschnittstemperatur des Tages berechnen, wenn ich auch alle Messwerte von 0:00 Uhr bis 23:59 Uhr des entsprechenden Tages habe, was erst am Folgetag um 0:00 Uhr der Fall ist.
<br><br>@work ...