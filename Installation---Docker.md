Die 3 Dateien (wetterstation.conf, wetterstation.sh, wetterstation.sub) in einen Ordner mit dem Namen **wetterstation** im gleichen Pfad wie das `docker-compose.yml` file ablegen und entsprechend der eigenen Konfiguration bearbeiten. Dieser Ordner wird dann im Docker Compose eingebunden und unter _/opt/wetterstation_ im Linux Container gemountet.

Zum Starten, einfach das Dockerfile ([Download](https://github.com/SBorg2014/WLAN-Wetterstation/tree/master/Docker)) mit dem Befehl `docker-compose up` im gleichen Ordner starten.

Falls der Port in der *wetterstation.conf* angepasst wurde, müssen auch die Ports im **docker-compose.yml** angepasst werden.

Danke @[dan1-de](https://github.com/dan1-de) für die Beschreibung und das Dockerfile. 