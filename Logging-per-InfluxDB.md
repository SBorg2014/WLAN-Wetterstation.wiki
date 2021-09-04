Wenn man bereits InfluxDB nutzt, muss man nicht zwangsweise eine neue Datenbank anlegen, man kann auch eine bestehende nutzen. Wenn man sich extra eine eigene Datenbank für die Wetterdaten anlegt, muss man dann auch mit einer weiteren Instanz des Influx-Adapters im ioBroker arbeiten, denn aktuell kann eine Instanz des Adapters auch immer nur eine Datenbank bedienen! 
> Instanz.0 --> SmartHome  
> Instanz.1 --> Wetterstation  
> Instanz.n --> ...  

Da dies hier keine WiKi zur InfluxDB oder des ioBroker-Adapters ist, sei an dieser Stelle auf entsprechende anderweitige Quellen verwiesen zur allgemeinen Konfiguration oder Inbetriebnahme derer.

### Wofür brauche ich denn überhaupt Influx?
Zumindest schon mal wenn man
 * Min/Max Außentemperatur der letzten 24 Stunden
 * Min/Max/Avg Außentemperatur vor einem Jahr  

haben möchte. Sicherheitshalber erwähne ich es: man kann natürlich bspw. Temperaturen vor einem Jahr erst haben, wenn man auch mindestens ein Jahr schon die Daten loggt...  
Diese Daten stellen die Stationen nicht zur Verfügung und werden vom WLAN-Skript aus der InfluxDB ermittelt.
Nutzt man nun noch bspw. __Grafana__, braucht man *immer* eine Datenbank (=InfluxDB).  
   
### Welche Datenpunkte muss ich mindestens loggen?
Für derzeit alle Funktionen des Shell-Skriptes müssen zumindest (bei Default-Struktur)
 * javascript.0.Wetterstation.**Aussentemperatur**
 * javascript.0.Wetterstation.**Wind_max**
 * javascript.0.Wetterstation.**Regen_Tag**   

per Influx geloggt werden.   
   
### Wie sehen die Einstellungen für das Logging idealerweise aus?   

@work