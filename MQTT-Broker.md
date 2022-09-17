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
          <td>Über die Topic <code>status/devices</code> regestriert sich jedes Gerät bei den anfragenden Clients.</td>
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
          <td><code>animation-typ: <i>value</i></code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>animation-time: <i>value</i></code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>restart-animation</code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>active</code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>idle</code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>status</code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>reload-conf</code></td>
          <td></td>
        </tr>
        <tr>
          <td><code>save-conf</code></td>
          <td></td>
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
    <td></td>
  </tr>
  <tr>
    <td><code>status/<i>DEVICE_ID</i></code></td>
    <td></td>
  </tr>
</table>