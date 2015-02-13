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
#### DoorPi