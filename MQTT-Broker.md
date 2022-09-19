Die Topics des MQTT-Brokers werden im groben durch `conf` und `status` unterschieden. Über die `conf`-Topics lassen sich anfragen an die einzelnen Geräte formulieren, über die `status`-Topics erfolgen die Antworten der entsprechenden Arduinos.

### `conf`-Topics

<table>
  <tr>
    <th>Topic</th>
    <th>Beschreibung</th>
  </tr>
  <tr>
    <td rowspan="2"><code>conf/devices</code></td>
    <td>Befehle</td>
  </tr>
  <tr>
    <td>
      <table>
        <tr>
          <td><code>list-devices</code></td>
          <td>Alle aktiven Geräte zur Registrierung auffordern.</td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td rowspan="2"><code>conf/<i>DEVICE_ID</i></code></td>
    <td>Befehle</td>
  </tr>
  <tr>
    <td>
      <table>
        <tr>
          <td><code>color: <i>r;g;b</i></code></td>
          <td>Animationsfarbe im RGB-Format - wird bei der `rainbow`-Animation ignoriert</td>
        </tr>
        <tr>
          <td rowspan="2"><code>orientation: <i>value</i></code></td>
          <td>Animationsrichtung</td>
        </tr>
        <tr>
          <td>
            <table>
              <tr>
                <td><code>l</code></td>
                <td>von rechts nach links</td>
              </tr>
              <tr>
                <td><code>c</code></td>
                <td>von der Mitte ausgehend - wird bei der `rainbow`-Animation ignoriert</td>
              </tr>
              <tr>
                <td><code>r</code></td>
                <td>von links nach rechts</td>
              </tr>
            </table>
          </td>
        </tr>
        <tr>
          <td rowspan="2"><code>animation-typ: <i>value</i></code></td>
          <td>Animationsart</td>
        </tr>
        <tr>
          <td>
            <table>
              <tr>
                <td><code>fade</code></td>
                <td>von rechts nach links</td>
              </tr>
              <tr>
                <td><code>rainbow</code></td>
                <td>von der Mitte ausgehend - wird bei der `rainbow`-Animation ignoriert</td>
              </tr>
              <tr>
                <td><code>toColor</code></td>
                <td>von links nach rechts</td>
              </tr>
            </table>
          </td>
        </tr>
        <tr>
          <td><code>animation-time: <i>value</i></code></td>
          <td>Zeit für die Animation pro LED</td>
        </tr>
        <tr>
          <td><code>brightness: <i>value</i></code></td>
          <td>Helligkeit regeln</td>
        </tr>
        <tr>
          <td><code>restart-animation</code></td>
          <td>Neustart der Animation</td>
        </tr>
        <tr>
          <td><code>active</code></td>
          <td>LED-Streifen in den Zustand aktiv setzen - LED-Streifen einschalten</td>
        </tr>
        <tr>
          <td><code>idle</code></td>
          <td>LED-Streifen in den Zustand Leerlauf setzen - LED-Streifen ausschalten</td>
        </tr>
        <tr>
          <td><code>reload-conf</code></td>
          <td>Standardkonfiguration wiederherstellen</td>
        </tr>
        <tr>
          <td><code>save-conf</code></td>
          <td>Konfiguration speichern</td>
        </tr>
        <tr>
          <td><code>get-conf</code></td>
          <td><code>DEVICE_CONFIG</code> nach <code>status/DEVICE_ID</code> publishen</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

### `status`-Topics

<table>
  <tr>
    <th>Topic</th>
    <th>Beschreibung</th>
  </tr>
  <tr>
    <td><code>status/devices</code></td>
    <td>Alle aktiven Geräte publishen hier ihre <code>DEVICE_DATA</code></td>
  </tr>
  <tr>
    <td><code>status/<i>DEVICE_ID</i></code></td>
    <td><code>DEVICE_CONFIG</code> des einzelnen Gerätes publishen</td>
  </tr>
</table>

### Typen

<table>
  <tr>
    <th>Name</th>
    <th>Datentyp</th>
    <th>Struktur</th>
  </tr>
  <tr>
    <td><code>DEVICE_INFO</code></td>
    <td>JSON</td>
    <td>
<pre>
<code>{
  deviceId: string,
  name: string
}</code>
</pre>
    </td>
  </tr>
  <tr>
    <td><code>DEVICE_CONFIG</code></td>
    <td>JSON</td>
    <td>
<pre>
<code>{
  status: boolean,
  color: {
    red: number,
    green: number,
    blue: number
  },
  orientation: 'l' | 'c' | 'r',
  brightness: number,
  animationTyp: "fade" | "rainbow" | "toColor",
  animationTime: number
}</code>
</pre>
    </td>
  </tr>
  <tr>
    <td><code>DEVICE_DATA</code></td>
    <td>JSON</td>
    <td>
<pre>
<code>{
  info: DEVICE_INFO,
  config: DEVICE_CONFIG
}</code>
</pre>
    </td>
  </tr>
</table>