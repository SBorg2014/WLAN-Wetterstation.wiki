### Einrichtung des Skriptes auf dem Linux-Client
Wir kopieren die beiden Dateien *wetterstation.sh* und *wetterstation.conf* mittels WinSCP in ein Verzeichnis auf dem Linux-Client. Dafür eignet sich ein "home"-Verzeichnis (wie nehmen mal **/home/iobroker** an). 
Beide Dateien müssen "ausführbar" sein (WinSCP) oder per Putty: `chmod +x wetterstation.*` im /home/iobroker - Verzeichnis ausführen.

@work...
 ```
 DP Broker --> JS-Skript
 conf + sh in ein Verzeichnis
 chmod +x wetterstation.sh
 crontab -e (root) erweitern @reboot /home/iobroker/wetterstation.sh &
 Zeitstempel im UTC-Format
```