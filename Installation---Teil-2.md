### Einrichtung des Skriptes auf dem Linux-Client
Wir kopieren die beiden Dateien *wetterstation.sh* und *wetterstation.conf* aus dem entpackten Package mittels WinSCP in ein Verzeichnis auf dem Linux-Client. Dafür eignet sich ein "home"-Verzeichnis (wie nehmen mal **/home/iobroker** an). 
Beide Dateien müssen "ausführbar" sein (WinSCP) oder per Putty: `chmod +x wetterstation.*` im /home/iobroker - Verzeichnis ausführen.
Konfiguration des Skriptes:

@work...
 ```
 DP Broker --> JS-Skript
 crontab -e (root) erweitern @reboot /home/iobroker/wetterstation.sh &
 Zeitstempel im UTC-Format
```