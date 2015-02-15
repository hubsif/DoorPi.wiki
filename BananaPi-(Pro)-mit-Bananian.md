
1. [Bananien downloaden](https://www.bananian.org/download)
2. Auf SD-Karte bringen und im BananaPi einstecken
3. BananaPi starten.

Wenn ein Netzwerkkabel eingesteckt ist, dann mittels SSH verbinden (DHCP-Server verrät die IP, sonst Hostnamen 'bananapi' versuchen)
Wenn kein Netzwerkkabel eingesteckt ist, dann per HDMI die Konsole anzeigen lassen und WLan konfigurieren.

Zuerst aber bananian-config ausführen und das System entsprechend anpassen (speziell "hardware configuration").
Beispiel für bananian-config

```
---------------------------------------------------------------------------------
Welcome to bananian-config!

This script assists you to set up some basic parameters...

For news and updates check: http://www.bananian.org

---------------------------------------------------------------------------------
Your current keyboard layout is 'de'. Do you want to change it? (y/N) n
---------------------------------------------------------------------------------
Do you want to change your root password? (y/N) n
---------------------------------------------------------------------------------
Your current timezone is 'Europe/Berlin'. Do you want to change it? (y/N) n
---------------------------------------------------------------------------------
Your current locale is 'de_DE.UTF-8'. Do you want to change it? (y/N) n
---------------------------------------------------------------------------------
Your current hostname is 'bananapipro'. Do you want to change it? (y/N) n
---------------------------------------------------------------------------------
Video acceleration is currently disabled. Do you want to enable it? (y/N) n
---------------------------------------------------------------------------------
Your current hardware configuration is: BananaPro
Do you want to change it? (y/N) n
---------------------------------------------------------------------------------
Do you want to expand the root file system (recommended)? (y/N) n
---------------------------------------------------------------------------------
done! please reboot your system now! (shutdown -r now)
```

Wenn es ein BananaPi Pro ist, muss danach die WLan-Karte aktiviert werden.
Unter /etc/modules muss "ap6210" hinzugefügt werden.

Um das Wlan dann zu konfigurieren muss zuerst passphrase ermitteln mit:

```
wpa_passphrase "WLAN_ESSID" WLAN_KENNWORT
```

Die angezeigten Werte müssen danach als Einstellungen unter /etc/network/interfaces eintragen werden:

```
allow-hotplug wlan0
iface wlan0 inet dhcp
        wpa-ssid        "WLAN_ESSID"
        wpa-psk         PHASSPHRASE
```

Anschließend 'reboot' durchführen und DoorPi normal installieren.