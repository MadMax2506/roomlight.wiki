### Allgemein
* Gerätename: `roomlight`
* benötigt wird:
    * MQTT-Server
    * WLAN

### ESP32 einbinden
1. Arduino IDE  öffnen
2. Voreinstellungen öffnen: Datei > Voreinstellungen
3. folgende Links zu Zusätzliche Boardverwalter URLs hinzufügen
    * https://dl.espressif.com/dl/package_esp32_index.json
    * https://arduino.esp8266.com/stable/package_esp8266com_index.json
4. Voreinstellungen schließen<
5. Boardverwalter  öffnen: Werkzeuge > Board > Boardverwalter
6. Boards von **esp8266 (by ESP8266 Community)** installieren -> **zu suchen: "esp8266"**
7. Boardverwalter schließen
8. Board auswählen: Werkzeuge > Board > **LOLIN (Wemos) D1 R2 & mini**

### Bibliotheken einbinden
1. Arduino IDE  öffnen
2. Bibliothekverwalter öffnen: Werkzeuge > Bibliothek verwalten
3. folgende Bibliotheken installieren:
    * ArduinoOTA (by Arduino, Juraj Andrassy) -> **zu suchen: "ota"**
      * Adafruit NeoPixel (by Adafruit ) -> **zu suchen: "neo pixel"**
      * PubSublient (by Nick O'Leary) -> **zu suchen: "pubsub client"**

### Refresh over the air
1. Arduino IDE öffnen
2. Netzwerkschnittstelle auswählen: Werkzeuge > Port > _Mac-Adresse_
3. Code hochladen

### Secrets

Folgende Vorlage muss ausgefüllt und unter `./Roomlight/Secrets.h` eingefügt werden:

```cpp
#ifndef _SECRETS_H_
#define _SECRETS_H_

#define WLAN_SSID "<SSID>"
#define WLAN_PASSWORD "<PASSWORD>"

#define OTA_PASSWORD "<PASSWORD>"

#define MQTT_SERVER_IP_ADDRESS new byte[4]{<SEGMENT_1>, <SEGMENT_2>, <SEGMENT_3>, <SEGMENT_4>}
#define MQTT_SERVER_PORT PORT

#endif //_SECRETS_H_
```

### Verkabelung

<table>
  <tr>
    <td>rot</td>
      <td>5V Spannung</td>
  </tr>
  <tr>
    <td>gelb</td>
    <td>Erde</td>
  </tr>
  <tr>
    <td rowspan="2">weiß</td>
    <td>Daten</td>
  </tr>
  <tr>
    <td>
      <table>
        <tr>
          <td>Wandseite vorne</td>
          <td>60x LEDs</td>
          <td>2 Knoten im Kabel</td>
        </tr>
        <tr>
          <td>Wandseite hinten</td>
          <td>60x LEDs</td>
          <td>1 Knoten im Kabel</td>
        </tr>
        <tr>
          <td>seitliche Beleuchtung</td>
          <td>50x LEDs</td>
          <td></td>
        </tr>
      </table>
    </td>
  </tr>
</table>