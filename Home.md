## Willkommen im WLAN-Wetterstation Wiki!

Mit diesem Projekt ist es möglich die Wetterdaten einer WLAN-Wetterstation und/oder mit Hilfe eines Gateways und Zusatzsensoren im ioBroker zur weiteren Verwendung darzustellen. Sie können somit zur Steuerung verschiedenster Arten benutzt werden, oder einfach nur zur Anzeige der Wetterdaten mittels bspw. VIS und Flot:

> ***Windgeschwindigkeit > 30km/h --> fahre Markise ein***   
> ***aktuelle Regenmenge > 0mm --> stelle Gartenbewässerung ein***    
> ***Sonneneinstrahlung < 3W/m² --> schließe Rollläden***    
> ***...*** 

### Bisher werden unterstützt:
* Innentemperatur
* Außentemperatur
* Taupunkt <sup>(3)</sup>
* gefühlte Temperatur <sup>(3)</sup>
* Luftfeuchtigkeit Innen
* Luftfeuchtigkeit Außen
* Höhe der Wolkenbasis <sup>(2)</sup>
* (Wasserdampf-)Drucksättigungsdefizit VPD <sup>(1)</sup>
* Wetterwarnungen für Schwüle, Tau/Nebel und Reif <sup>(2)</sup>
* Windgeschwindigkeit
* Windgeschwindigkeit maximal <sup>(1) oder (2)[benötigt aber (4)]</sup>
* Windgeschwindigkeit &#248; der letzten 10 Minuten <sup>(1) oder (2)</sup>
* Windrichtung
* Windrichtung als Text <sup>(2)</sup>
* Windrichtung der letzten 10 Minuten als Text <sup>(2)</sup>
* Windrichtung &#248; der letzten 10 Minuten<sup> (1) oder (2)</sup>
* Luftdruck absolut
* Luftdruck relativ
* Luftdrucktendenz <sup>(2)</sup>
* Regenrate pro Stunde
* Regenereignis <sup>(6)</sup>
* Regenstatus <sup>(2)</sup>
* letztes Regenereignis und -menge <sup>(2)</sup>
* Regenmenge Tag
* Regenmenge Woche
* Regenmenge Monat
* Regenmenge Jahr <sup>(1)</sup>
* Regenmenge Jahr kumuliert <sup>(2)</sup>
* Sonnenstrahlung
* Temperaturtrend Außentemperatur der letzten Stunde <sup>(2)</sup>
* UV Index
* Zeitpunkt der Messung
* Wettertrend <sup>(2)</sup>
* aktuelles Wetter <sup>(2)</sup>
* Firmwareupgrade verfügbar <sup>(2)</sup>
* Firmwareversion
* Sonnenscheindauer Gestern, Heute, Woche, Monat, Jahr <sup>(2)</sup>
* UV-Belastung <sup>(2)</sup>
* Hitzeindex <sup>(2)</sup>
* Min/Max Außentemperatur der letzten 24 Stunden <sup>(2)(4)</sup>
* Min/Max/Avg Außentemperatur vor einem Jahr <sup>(2)(4)</sup>
* Solarenergie Gestern, Heute, Woche, Monat, Jahr <sup>(2)</sup>
* Vorjahreswerte von Regenmenge, Sonnenscheindauer und Solarenergie <sup>(2)</sup>   
* Durchschnittstemperatur und Regenmenge des meteorologischen Sommers (01.06. - 31.08.) <sup>(4)</sup>      
   
**Zusatzsensoren (mittels Station oder Gateway DP1500/DP2000/GW1000/GW2000A/GW3000A):**
- bis zu 8 Stück DP10/WN35 Blattfeuchte-Sensoren
- bis zu 8 Stück DP30/WH31 Temperaturen-Sensoren
- ein DP40/WH32 (bzw. WH26) Außentemperatur- und Luftfeuchtigkeitssensor
- bis zu 8 Stück DP50/WH31A Temperatur-/Luftfeuchtigkeit-Sensoren
- bis zu 16 Stück WH52 Bodenfeuchte-/Temperatur-/EC-Sensoren
- ein DP60/WH57 Blitzsensor
- bis zu 4 Stück DP70/WH55 Wasserleckage-Sensoren
- bis zu 16 Stück DP100/WH51[L] Bodenfeuchte-Sensoren
- bis zu 4 Stück DP200/WH43 PM2.5 Feinstaub-Sensoren  
- ein DP250/WH45 5-In-1 CO2 / PM2.5 / PM10 / Temperatur / Luftfeuchte Innenraumsensor
- ein DP300/WS68 Solarunterstütztes Anemometer mit UV-Lichtsensor
- ein WH31 (bzw. WH25) Sensor
- ein WH40H Sensor
- ein WS80 Sensor
- ein WS90 "Wittboy" Sensor
- BRESSER®
  * bis zu 4 Stück<sup>(5)</sup> _BRESSER® Thermo-/Hygro-Sensor 7 Kanal_ #7009999
  
<br>*<sup>(5)</sup> durch das verwendete Wunderground-Protokoll limitiert<br>
__Die mögliche Anzahl der Zusatzsensoren ist nicht durch das Skript begrenzt, sondern wird vom Display und/oder Gateway bestimmt.__*
<br><br> 
   
***   
      
<sup>(1)</sup> sofern dies die Wetterstation/Gateway unterstützt  
<sup>(2)</sup> wird vom Shell-Skript berechnet / erzeugt   
<sup>(3)</sup> bei Nutzung des Ecowitt-Protokolls vom Skript berechnet   
<sup>(4)</sup> benötigt logging per [InfluxDB V2.x](https://github.com/SBorg2014/WLAN-Wetterstation/wiki/Logging-per-InfluxDB) + Aktivierung in der wetterstation.conf   
<sup>(6)</sup> nur möglich bei Regensensoren auf Piezo-Basis (WS80/WS90) und Unterstützung durch deren Firmware
 
Alternativ können als Option die Daten auch an [AWEKAS.at](https://www.awekas.at), [OpenSenseMap](https://opensensemap.org), [Windy](https://www.windy.com), [WeatherObservationsWebsite (WOW)](https://wow.metoffice.gov.uk/) und an [wetter.com](https://www.wetter.com) übertragen werden.   

[weiter zur Installation](https://github.com/SBorg2014/WLAN-Wetterstation/wiki/Installation)