Die Bereitstellung der Messdaten auf [OpenSenseMap](https://opensensemap.org) ist optional und lässt sich jederzeit aktivieren oder auch wieder deaktivieren. OpenSenseMap (im folgenden OSEM genannt) wird erst ab Version 1.4.0 des WLAN-Shellskriptes unterstützt.

Die Installation kann komplett durch das WLAN-Shellskript erfolgen (neuen User, SenseBox und Sensoren registrieren) oder auch nur in Teilen, bei bestehendem User-Account oder bereits bestehender SenseBox.

Bei der User-Registrierung sollte man wie üblich ein Passwort benutzen welches sonst nirgends Anwendung findet. So ist im Zweifelsfall bei einer Kompromittierung nur ein Dienst betroffen. Außerdem wird das Passwort im Klartext in der Konfigurationsdatei gespeichert. Somit *könnte* jeder der Zugriff auf das System erlangt und weiß wonach er zu suchen hat das Passwort herausfinden.

## Installation
Wir öffnen ein Terminal und wechseln in das Installationsverzeichnis des WLAN-Shellskriptes. Dort rufen wir `./wetterstation.sh --osem_reg` auf. Dies kann bei laufender Wetterstation-Instanz erfolgen, ein vorheriges beenden ist nicht nötig.<br>
>Für alle Eingaben gilt: drücken von `ENTER` hat dieselbe Auswirkung bei [Ja/Nein] - Eingaben wie die Eingabe von **Nein**. Die Eingabe muss so stattfinden wie in der Auswahl angegeben. Ein "J" genügt bspw. nicht bei "Ja". Alle Eingaben mit `ENTER` bestätigt beendet das Skript ohne jegliche Änderungen durchzuführen.

### 1. Useraccount registrieren
Falls man schon einen Account hat oder diesen lieber über die Webseite anlegen möchte (dann jetzt durchführen und erst dann hier weiter machen): `ENTER` und zu Punkt #2 springen.<br>
Die Einrichtung ist selbsterklärend:

### 2. SenseBox registrieren
### 3. Sensoren registrieren

<br>@work...