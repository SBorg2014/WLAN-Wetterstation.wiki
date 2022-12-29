Wirklich?

Schade, aber hier wird euch auch geholfen. Eine Routine dafür kann ich leider nicht anbieten, aber es sind nur wenige Schritte nötig:

 * mittels `systemctl stop wetterstation` den Service anhalten
 * die Service-Datei mittels `sudo rm /etc/systemd/system/wetterstation.service` löschen
 * entweder das angelegte Verzeichnis für das Projekt kpl. löschen, oder die _wetterstation.*_ Dateien und die _ws_updater.sh_ einzeln löschen (zB. `rm -r ~/wetterstation`. Aber Achtung, dies löscht **alles** ohne Nachfrage im Verzeichnis und das Verzeichnis selbst!)
