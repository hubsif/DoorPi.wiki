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
Die [Sektion SIP-Phone](https://github.com/motom001/DoorPi/wiki/Section-%5BSIP-Phone%5D) bietet noch zusätzliche Konfigurationsmöglichkeiten die ihr dort auch nachlesen könnt.
#### keyboards
Es wird mindestens ein Keyboard benötigt um DoorPi verwenden zu können, jedoch können **nur das Virtuelle und ein Weiteres** gleichzeitig verwendet werden!

    [keyboards]
    virtuell = filesystem
    prodsystem = gpio

#### InputPins
Die InputPins sind sozusagen die Auslöser für eine Aktion, wenn PIN 13 z.B. geschaltet wird, wird die Nummer **613 gewählt.

    [prodsystem_InputPins]
    13 = call:**613

#### DoorPi

    [DoorPi]
    is_alive_led = Blink LED
    dialtone = !BASEPATH!/doorpi/media/ShortDialTone.wav
    records = !BASEPATH!/records/!LastKey!/%Y-%m-%d_%H-%M-%S.wav
    record_while_dialing = true

Die Sektion DoorPi beinhaltet verschieden Funktionen, die nicht ausdrücklich zu einem anderen Bereich gehören. So habt ihr hier die Möglichkeit die Konfiguration für einen Wählton, die Aufnahmefunktion etc.
#####is_alive_led
Bestimmt einen Ausgang (der auch bei Outputpins definiert sein muss) der im Sekundentakt blinkt und somit anzeigt, dass DoorPi noch aktiv ist.
#####dialtone
Der dialtone ist optional und wird falls er angelegt ist, nach dem Drücken des Klingelkopfs an der Sprachanlage bis abgenommen wird wiedergegeben. Falls ihr einen Pfad angebt, jedoch keine Datei vorhanden ist, wird ein Ton angelegt.
#####records
Ein optionaler Parameter zu einem gültigen Dateinamen, unter dem die Gespräche aufgezeichnet werden. Wenn der Parameter leer ist, werden keine Gespräche aufgezeichnet. Der Parameter wird zur Erstellung der Record-Datei mit strftime geparst und kann somit z.B. folgende Platzhalter enthalten:
*     %Y - Jahr vierstellig
*     %m - Monat zweistellig
*     %d - Tag zweistellig
*     %H - Stunde im 24-Stundenformat
*     %M - Minute zweistellig
*     %S - Sekunde zweistellig

Zusätzlich gibt es den Platzhalter %LastKey%, der durch die Pin-Nummer ersetzt wird, die gedrückt wurde. So lässt sich erkennen, wann wo geklingt wurde. Zusätzlich sind diese Angaben natürlich auch in der Log-Datei zu finden.

Andere Platzhalter sind zu finden unter: [https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior](https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior)
######record_while_dialing
Ein optionaler Parameter der true oder false annehmen kann. Bei true wird die Aufnahme von records bereits mit dem Drücken der Klingeltaste gestartet. Bei False wird erst begonnen, wenn das Gespräch hergestellt wurde. Beides natürlich nur, wenn records überhaupt gesetzt ist.
### [Optionale Sektionen](https://github.com/motom001/DoorPi/wiki/doorpi.cfg-optionale-Sektionen)
