# Konfiguration von DoorPi

DoorPi wird mittels der Datei doorpi.cfg konfiguriert. Nur in dieser Datei sind Einstellungen vorzunehmen.
Sollte die Konfigurationsdatei nicht vorhanden oder fehlerhaft sein, bricht DoorPi den Startvorgang mit einer entsprechenden Fehlermeldung ab.

## Aufbau der Konfigurationsdatei

Die Datei unterteilt sich in mehrere Sektionen, die jeweils mehrere Parameter enthalten können bzw. müssen. Die Sektionen werden in [] angegeben. Parameter bestehen aus einem Schlüssen der durch ein = von der eigentlichen Aktion getrennt wird.

Beispiel: 

    [Sektionsname]
    Schlüssel1 = Wert1
    Schlüssel2 = Wert2
    
    [Sektion2]
    Schlüssel = Wert mit Sonderzeichen (; - . +) und [ sowie ]

Die Konfigurationsdatei besteht aus erforderlichen und optionalen Abschnitten. Diese sollen nun näher erklärt werden.
In der Konfigurationsdatei wird (neben der Grundkonfiguration) festgelegt, wie (= Aktionen) auf Ereignisse (= Events) reagiert werden soll.

***
### Erforderliche Sektionen
#### SIP-Phone
Hier gebt ihr die Konfiguration für euer SIP-Phone an. Dies solltet ihr bereits auf eurem SIP-Server (z.B. FritzBox, Asterix) eingerichtet haben. Eine Anleitung für die FritzBox findet ihr [hier](http://avm.de/nc/service/fritzbox/fritzbox-7390/wissensdatenbank/publication/show/42_IP-Telefon-an-FRITZ-Box-anmelden-und-einrichten/).
Sie sollte wie folgt aufgebaut sein:

    [SIP-Phone]
    sipphonetyp = pjsua
    server = 192.168.178.1
    username = 620
    password = DoorPi
    realm = fritz.box

Diese Informationen müsste ihr an eure Bedürfnisse anpassen.
Die Sektion SIP-Phone bietet noch zusätzliche Konfigurationsmöglichkeiten die ihr unter [Sektion SIP-Phone](https://github.com/motom001/DoorPi/wiki/Section-%5BSIP-Phone%5D) nachlesen könnt.
#### DoorPi
#### InputPins