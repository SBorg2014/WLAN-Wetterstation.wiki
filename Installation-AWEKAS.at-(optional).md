Die Bereitstellung der Messdaten auf [AWEKAS.at](https://www.awekas.at/) ist optional und lässt sich jederzeit aktivieren oder auch wieder deaktivieren. AWEKAS wird erst ab Version 2.21.0 des WLAN-Shellskriptes unterstützt.

Falls noch kein Account existiert legen wir uns nun zuerst einen bei AWEKAS an.
> Da die Daten (und damit auch das Passwort) im Klartext und unverschlüsselt übermittelt werden, sollte man hier ein eigenes für den Dienst nutzen. Von Sonderzeichen sollte hierbei abgesehen werden, diese können zwar funktionieren, tun es aber nicht zwangsläufig.

Lediglich zwei Dinge sind bei der Einrichtung zu beachten. Die "Wetterstation" muss so konfiguriert werden:
![Einrichtung](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Awekas_Einrichtung_Station.png)

Die "grünen" Schalter *können* angezeigt werden, müssen es aber nicht und können bei Bedarf je nach Wunsch ab-/angeschaltet werden. Die "roten" sind derzeit ohne Funktion. Sie können zwar ebenfalls eingeschaltet werden, nur werden hier aktuell keine Daten gesendet (trotz ev. vorhandener Sensoren).<br>
Beim Luftdruck kann ein Korrekturwert angegeben werden, da der angezeigte Wert in der Stationsseite sonst der Luftdruck auf Meereshöhe ist. Man braucht dazu nur seine Höhe ÜNN durch acht teilen. Beispiel: die Station befindet sich auf 80m über dem Meeresspiegel, geteilt durch 8 = ein Korrekturwert von 10<br>
Die Innentemperatur und -luftfeuchtigkeit wird nur im (kostenpflichtigen) "Stationsweb" angezeigt. 

Zudem muss das "Plus"-Paket aktiviert werden:
![Aktivierung Plus-Paket](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Awekas_Einrichtung_Station1.png)

Wird dies nicht aktiviert, ist nur eine Datenübertragung alle 5 Minuten zulässig. Das Skript schickt aber alle Minute einen Datensatz an AWEKAS. Es wird nicht lange dauern und ihr werdet geblockt werden. Also ggf. mal lesen ob man es aktivieren möchte oder nicht (und auf was man dann verzichtet).

Bleibt noch die Konfiguration in der *wetterstation.conf*. Dies sollte selbsterklärend sein.
Nach Neustart ( `[sudo] systemctl restart wetterstation` ) des Services werden die Daten nun übertragen. Nun ist etwas Geduld gefragt. Je nach Messwert (gerade die Graphen) kann es zwei Minuten, zwei Stunden, oder sogar bis zu mehreren Tagen dauern bis etwas angezeigt wird.
<br /><br />
Die jederzeit mögliche (De-)Aktivierung erfolgt in der "wetterstation.conf" über den Parameter **use_awekas=[true/false]** und Neustart des Services/Skriptes.