Zuerst müssen wir uns einen (kostenlosen) Account anlegen: [WeatherObversationsWebsite](https://wow.metoffice.gov.uk/)

Danach können wir uns einloggen und eine Seite (über den Link **"Enter a Site"** oben in der Menüleiste) für unsere Station anlegen.  
Hier ist unter **"2. Site Details"** bei *"Authentication Key"* eine sechsstellige numerische Pin einzugeben. Beispiel: `123456`  
Diese werden wir später benötigen (WOW_AUTHKEY) und ist nötig damit Daten übertragen werden dürfen. Weitere Daten sind optional und können eingegeben werden.  
  
Bei **"Site Data Preferences"** müssen dann folgende Punkte aktiviert werden:  
![Setup](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/WOW%20Settings1.png)  
![Setup](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/WOW%20Settings1a.png)  
![Setup](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/WOW%20Settings2.png)  
Nun können wir die Stationsseite speichern und können diese im obigen Menü unter **"My Sites"** abrufen.

Hier finden wir die 2. Angabe die wir für den Datenversand benötigen, die sogenannte "Site ID" (WOW_SITEID) [Beispiel: (6a571450-df53-e611-9401-0003ff5987fd)]:  
![SiteID](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/WOW%20Settings3.png)  
  
Den "AuthKey" und die "Site ID" tragen wir nun in die *wetterstation.conf* ein und aktivieren den Datenversand in dem wir `use_wow=false` auf `use_wow=true` ändern, die Konfigurationsseite speichern und den Service restarten `systemctl restart wetterstation` (btw: ein "Restart" bewirkt auch einen "Start" falls der Service nicht zuvor lief).  

Nun wird alle 6 Minuten (xx:00 Uhr, xx:06 Uhr, xx:12 Uhr,...,xx:54 Uhr) ein Datenpaket an WOW geschickt.
  

