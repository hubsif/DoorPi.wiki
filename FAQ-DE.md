# DoorPi FAQ

#### DoorPi bleibt hängen bei [sipphone.by_pjsua] dialtone is missing or not readable - create it now
Datei löschen und DoorPi neustarten
***
#### Wie starte ich DoorPi als Anwendung?
DoorPi kann mit folgenden Befehl in der Konsole als Anwendung gestartet werden: 
`sudo /home/pi/DoorPi/doorpi/main.py --configfile /home/pi/DoorPi/conf/doorpi.cfg`
Hierbei erfolgt die Log-Ausgabe direkt am Bildschirm und es wird kein Log-Datei geschrieben.
***
#### Gibt es ein watchdog Statusfile?
Per config file kann nun ein Statusfile konfiguriert werden z.B. würde:

[EVENT_OnTimeSecond]
10 = statusfile:/home/pi/doorpi/startup.log,last status: %Y-%m-%d %H-%M-%S

jede Sekunde ein statusfile schreiben, dass den Zeitpunkt der letzten Aktualisierung enthält.
Syntax für Aktion statusfile ist:
Action = statusfile
[Dateiname] = /home/pi/doorpi/startup.log
[Nachricht] = last status: %Y-%m-%d %H-%M-%S