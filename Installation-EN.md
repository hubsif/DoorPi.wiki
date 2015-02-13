## Parts
1. Raspberry Pi Model B
2. Soundcard like this: USB 2.0 Headset-Adapter (http://www.conrad.de/ce/de/product/872300)
3. SD-Card like this: microSDHC-Karte 16 GB Transcend Premium 300x Class 10 UHS-I inkl. SD-Adapter (16GB are not necessary if you only want to install DoorPi. Class 10 is the speed of the card which should be high enough; http://www.conrad.de/ce/de/product/284241)
4. PiFace or a relais for GPIO

***

## Install Software
### Installation of the OS Raspbian
1. Load the newest Version von Raspbian from: [raspberrypi.org](http://downloads.raspberrypi.org/raspbian_latest)
2. Follow the installation instructions from: [raspberrypi.org image installation](http://www.raspberrypi.org/documentation/installation/installing-images/README.md)
3. Put the card in to your Raspberry Pi and run it on
4. Your Pi should now work. For further configuration options look at [raspberrypi.org configuration Raspbian](http://www.raspberrypi.org/documentation/configuration/raspi-config.md) (If your SD card has more than 4GB you should expand your file system

### Installation of DoorPi
1. Copy the script with `wget http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh`
2. Make the file executable with `sudo chmod +x /home/pi/DoorPI.sh`
3. Now start the installation with `sudo ./DoorPI.sh`
4. Follow the on-screen instructions. (Install the "Abhängigkeiten" and "DoorPi", optional "PiFace")
5. Wait until the installation is finished. This may take a while.
6. Now you can edit your configuration with `sudo nano /home/DoorPI/conf/doorpi.cfg`

short form for downloading the installer and starting the script:
```
sudo apt-get install -y wget && 
wget http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh && 
sudo chmod +x DoorPI.sh && 
sudo ./DoorPI.sh
```

Navigation-tree inside the script:
* [O]S Menue
 * [O]s upgrade
 * [F]irmware upgrade
 * [R]eboot
 * [] zurueck zum Hauptmenü - back to the main menu 
* [A]bhaengigkeiten installieren - install dependencies
 * [A]bhaengigkeiten installieren - install dependencies
 * [T]mpfs installieren - install tmpfs
 * [P]iface installieren - install PiFace
 * [] zurueck zum Hauptmenü - back to the main menu
* [D]oorPi installieren - install DoorPi
* [R]eboot
* [] Beenden - quit