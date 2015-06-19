### [DoorPi]

<table>
 <tr><td>Schlüssel</td><td><b>is_alive_led</b></td></tr>
 <tr><td>Wert</td><td><i>OutputPin<i></td></tr>
 <tr><td>Vorgabe</td><td> - </td></tr>
 <tr><td></td><td>Setzt <i>OutputPin</i> jede Sekunde high bzw. low, z.B. um eine LED blinken zu lassen.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>eventlog</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname</i></td></tr>
 <tr><td>Vorgabe</td><td>!BASEPATH!/conf/eventlog.db</td></tr>
 <tr><td></td><td>Eventlog Datenbank Datei in der alle Events aufgezeichnet werden</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>records</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname</i></td></tr>
 <tr><td>Vorgabe</td><td> - </td></tr>
 <tr><td></td><td>Dateiname bzw. -pattern für Gesprächsaufzeichnungen. Beispiel: <i>!BASEPATH!/recordings/!LastKey!/%Y-%m-%d_%H-%M-%S.wav</i></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>record_while_dialing</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td><i>False</i></td></tr>
 <tr><td></td><td>Wenn <i>True</i> werden Aufzeichnungen schon beim Gesprächsaufbau begonnen, ansonsten erst nachdem ein Gespräch verbunden ist.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>dialtone</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname (WAV)</i></td></tr>
 <tr><td>Vorgabe</td><td> - </td></tr>
 <tr><td></td><td>WAV-Datei die beim Anklingeln abgespielt wird. Falls die Datei nicht existiert aber angegeben ist, wird ein "tuten" generiert und als Datei abgespeichert.</td></tr>
</table>

### [SIP-Phone]
<table>
 <tr><td>Schlüssel</td><td><b>sipphonetyp</b></td></tr>
 <tr><td>Wert</td><td>linphone, dummy, (pjsua)</td></tr>
 <tr><td>Vorgabe</td>dummy<td></td></tr>
 <tr><td></td><td>Setzt die zu verwendende SIP-Implementierung. Da <i>pjsua</i> derzeit nicht vollständig funktioniert, wird <i>linphone</i> empfohlen. Falls kein SIP verwendet werden soll, kann <i>dummy</i> gesetzt werden</td></tr>
</table>

Die folgenden Parameter beziehen sich auf den sipphonetyp <i>linphone</i>:
#### SIP-Accountinformationen
<table>
 <tr><td>Schlüssel</td><td><b>server</b></td></tr>
 <tr><td>Wert</td><td><i>Adresse des SIP-Servers</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Hostname oder IP des SIP-Servers. Wird kein Server angegeben, wird DoorPi im "standalone"-Modus gestartet.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>username</b></td></tr>
 <tr><td>Wert</td><td><i>Benutzername</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Benutzername des SIP-Accounts</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>password</b></td></tr>
 <tr><td>Wert</td><td><i>Passwort</i></td></tr>
 <tr><td>Vorgabe</td><td><i>username</i></td></tr>
 <tr><td></td><td>Passwort des SIP-Accounts</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>realm</b></td></tr>
 <tr><td>Wert</td><td><i>SIP-Realm</i></td></tr>
 <tr><td>Vorgabe</td><td><i>server</i></td></tr>
 <tr><td></td><td>Wird bei den meisten SIP-Anlagen nicht verwendet.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>identity</b></td></tr>
 <tr><td>Wert</td><td><i>SIP-Nickname</i></td></tr>
 <tr><td>Vorgabe</td><td>DoorPi</td></tr>
 <tr><td></td><td>Die vollständige SIP-Identität setzt DoorPi wie folgt zusammen: "<i>identity</i> &lt;sip:<i>username</i>@<i>server</i>&gt;"</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>local_port</b></td></tr>
 <tr><td>Wert</td><td><i>Port</i></td></tr>
 <tr><td>Vorgabe</td><td>5060</td></tr>
 <tr><td></td><td>Port auf dem der SIP-Client lauscht (z.B. für Verbindungen im standalone-Modus)</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b>stun_server</b></td></tr>
 <tr><td>Wert</td><td><i>Serveradresse</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>STUN Server (für NAT Informationen)</td></tr>
</table>

#### Gerätekonfiguration
##### Audio
<table>
 <tr><td>Schlüssel</td><td><b>capture_device</b></td></tr>
 <tr><td>Wert</td><td>ALSA: <i>Gerätename</i></td></tr>
 <tr><td>Vorgabe</td><td></i>Standardgerät</i></td></tr>
 <tr><td></td><td>Name des ALSA Geräts für den Soundeingang (Mikrofon)<br />
Eine Möglichkeit den Gerätenamen zu bestimmen ist der Aufruf von<br />
<pre>cat /proc/asound/cards | grep ]: | sed 's/.* - //'</pre>
Beispielausgabe:
<pre>bcm2835 ALSA
C-Media USB Headphone Set</pre>
Möchte man in diesem Fall das USB-Gerät verwenden, lautet die Konfigurationszeile:
<pre>capture_device = ALSA: C-Media USB Headphone Set</pre>
</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>

<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>
