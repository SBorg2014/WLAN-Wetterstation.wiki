Wir legen uns zu erst einen Account bei wetter.com an bzw. loggen uns bei einem bereits vorhandenen ein:  https://www.wetter.com/mein_wetter/login/  
<br/>
Wir wählen dann zuerst "PC-Wetterstation" aus und nach Eingabe der üblichen Daten im Profil und Aktivierung per empfangener EMail haben wir nun auch eine Wetterstation:  
![Übersicht der Wetterstation](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/wetter_com.png)   
   
<br/><br/><br/>   
*User-ID* und *ID-Kennwort* tragen wir nun in die **wetterstation.conf** unter *WETTERCOM_ID=* und *WETTERCOM_PW=* ein. Den Service starten wir nun mittels `sudo systemctl restart wetterstation` neu.  
  
Die Daten werden jeweils zu jeden vollen 5 Minuten übermittelt (also xx:05 Uhr, xx:10 Uhr ... xx:55 Uhr) und stehen "relativ"<sup>(1)</sup> zeitnah zur Verfügung:  
![Meine Wetterstation](https://github.com/SBorg2014/WLAN-Wetterstation/blob/master/Bilder/Wettercom.png)  
   
Bei "Windstärke" und "Niederschlag" wird bei einem Wert von "0" kein Zeiger angezeigt (auch wenn man dies wegen der Skala denken könnte)!   
Jeder der sieben Messwerte verfügt über einen eigenen Graphen.  
   
Die eigene Wetterstation erreicht man dann mittels: https://netzwerk.wetter.com/wetterstation/hier_USER_ID_eintragen/   

   
<sup>(1)</sup> je nachdem wann wetter.com die Daten gerade refresht, kann es durchaus 15-20 Minuten dauern.