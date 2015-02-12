Lade das Raspbian Image für den BananaPi und installiere es [BananaPi](http://www.lemaker.org/resources/9-81/raspbian_for_bananapi.html) oder [BananaPi Pro](http://www.lemaker.org/resources/9-271/raspbian_for_bananapro.html)

* Verbinde den BananaPi mittels HDMI um den Desktop zu sehen
* "WIFI Config" -> verbinde dich mit deinem WLAN
* Trenne die HDMI-Verbindung und verbinde dich mittels SSH
* Achte auf das [Lemaker bp-update script](https://github.com/LeMaker/scripts)


Lade [RPi.GPIO_BP](https://github.com/LeMaker/RPi.GPIO_BP) für den BananaPi und installiere es.

```
cd $HOME
git clone https://github.com/LeMaker/RPi.GPIO_BP -b bananapi
```

oder für BananaPi Pro

```
cd $HOME
git clone https://github.com/LeMaker/RPi.GPIO_BP -b bananapipro
```

installiere RPi.GPIO_BP mit

```
cd $HOME/RPi.GPIO_BP
sudo apt-get update &&
sudo apt-get install -y python-dev &&
cd $HOME/RPi.GPIO_BP &&
python setup.py install
sudo python setup.py install
```

Starte den DoorPi installer

```
sudo apt-get update &&
sudo apt-upgrade -y &&
sudo apt-get install -y wget && 
wget http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh && 
sudo chmod +x DoorPI.sh 
sudo ./DoorPI.sh
```

Warte ca. 10 Minuten...

Die Installation sollte abgeschlossen sein