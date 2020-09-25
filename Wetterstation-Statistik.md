Hierbei handelt es sich um ein Javascript für den ioBroker.<br><br>
**Wichtig: Das Script funktioniert *nur* mit der Default-Datenstruktur des WLAN-Shellscriptes.**<br><br>
Die Datenpunkte müssen also unter *javascript* oder *0_userdata* liegen. Die Instanz und die weitere Ordnerstruktur ist wahlfrei (kann im Script in den User-Einstellungen konfiguriert werden), der eigentliche Datenpunkt muss dann wieder wie die Defaultbezeichnung des Shell-Scriptes lauten. <br>Beispiele (Außentemperatur der Station):
> javascript.1.test.meinWetter.Aussentemperatur <br>
> 0_userdata.0.Daten.Wetterstation.Aussentemperatur<br>

<br><br>@work ...