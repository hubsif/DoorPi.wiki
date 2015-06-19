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



<table>
 <tr><td>Schlüssel</td><td><b></b></td></tr>
 <tr><td>Wert</td><td><i></i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td></td></tr>
</table>
