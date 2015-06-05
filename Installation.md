# Voraussetzungen
* Raspberry Pi (oder anderer Einplatinencomputer) mit SD-Karte, Stromversorgug und installiertem Betriebssystem (diese Anleitung geht von Raspbian aus, Download und Installationsanleitung [hier](https://www.raspberrypi.org/downloads/))
* ALSA kompatibler Sound-Eingang u. -Ausgang, z.B. eine USB-Soundkarte an die Mikrofon und Lautsprechermodul angeschlossen werden
* optional: Schaltrelais für den Türöffner, unterstützt wird das Schalten per GPIO (z.B. mit einem Relais Modul) und PiFace Digital
* optional: RFID-Modul, unterstützt wird derzeit das RDM6300

# Installation
*Anmerkung: Das Installationsskript für die automatische Installation ist momentan veraltet und nur für die Einrichtung mit der derzeit nicht lauffähigen PJSUA Bibliothek vorgesehen. Deshalb wird die manuelle Installation empfohlen.*
## manuelle Installation
### Installation der Abhängigkeiten
#### Python Daemon
Um DoorPi im Hintergrund laufen zu lassen, wird das Python Daemon Paket benötigt:

    sudo apt-get install python-daemon

#### SIP-Bibliothek
Grundsätzlich kann bei DoorPi zwischen zwei Bibliotheken für das SIP-Protokoll gewählt werden. Derzeit funktioniert DoorPi jedoch nicht 100%ig mit PJSUA. Zudem liegt der Entwicklungsfokus auf Linphone Python und auch Videoübertragung wird nur mit diesem unterstützt.

##### Linphone Python
Die Installation von Linphone Python ist hier dokumentiert: https://wiki.linphone.org/wiki/index.php/Raspberrypi:start
Hier die Befehle für die zur Zeit der Verfassung gültigen Version zusammengefasst:

    wget http://linphone.org/releases/linphone-python-raspberry/linphone4raspberry-3.8.0-cp27-none-any.whl
    sudo apt-get install python-setuptools
    sudo easy_install pip
    sudo pip install wheel
    sudo pip install --upgrade pip
    sudo pip install linphone4raspberry-3.8.0-cp27-none-any.whl

##### PJSUA Python Modul
Anleitung folgt. Bitte solange das Installationsskript verwenden.

#### optional: Python Watchdog
Falls man das "Filesystem Keyboard" verwenden möchte (Schaltein-/ausgänge über Dateien), muss Python Watchdog installiert werden. Für das standardmäßig noch auf Debian Wheezy basierende Raspbian gibt es kein Paket, die Installation erfolgt per:

    sudo apt-get install python-yaml
    sudo easy_install watchdog

Hat man schon auf Debian Jessie aktualisiert, kann das dort vorhandene Paket verwendet werden:

    sudo apt-get install python-watchdog

### Installation von DoorPi
Folgender Befehl lädt die aktuellste Version von DoorPi ins Verzeichnis /home/DoorPI:

    sudo git clone https://github.com/motom001/DoorPi /home/DoorPI

Anschließend muss das Log-Verzeichnis erstellt und die Rechte angepasst werden:

    sudo chown -R pi: /home/DoorPI
    sudo mkdir /var/log/doorpi
    sudo chown pi: /var/log/doorpi

Jetzt noch DoorPi als Service installieren:

    sudo cp docs/service/doorpi /etc/init.d/
    sudo update-rc.d doorpi defaults

