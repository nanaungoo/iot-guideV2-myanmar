# 🏠 အခန်း (၃) - Home Automation System တည်ဆောက်ခြင်း

## Home Automation ဆိုတာ ဘာလဲ

**Home Automation** သည် အိမ်တွင်း ကိရိယာများကို IoT နည်းပညာဖြင့် အလိုအလျောက် ထိန်းချုပ်ခြင်းဖြစ်သည်။

---

## Home Automation Platform များ

### 1. Home Assistant

Open-source home automation platform ဖြစ်ပြီး device 1000+ ကျော် support ပြုသည်။

**Installation (Docker):**
```bash
docker run -d \
    --name homeassistant \
    --privileged \
    --restart=unless-stopped \
    -e TZ=Asia/Yangon \
    -v /PATH_TO_YOUR_CONFIG:/config \
    --network=host \
    ghcr.io/home-assistant/home-assistant:stable
```

**Configuration (configuration.yaml):**
```yaml
# Sensor configuration
sensor:
  - platform: mqtt
    state_topic: "home/livingroom/temperature"
    name: "Living Room Temperature"
    unit_of_measurement: "°C"

# Switch configuration
switch:
  - platform: mqtt
    name: "Living Room Light"
    state_topic: "home/livingroom/light/status"
    command_topic: "home/livingroom/light/set"
    payload_on: "ON"
    payload_off: "OFF"

# Automation
automation:
  - alias: "Turn on light at sunset"
    trigger:
      platform: sun
      event: sunset
    action:
      service: switch.turn_on
      entity_id: switch.living_room_light
```

### 2. Freedomotic

Open-source IoT application framework for smart spaces ဖြစ်သည်။

- [GitHub: Freedomotic](https://github.com/freedomotic/freedomotic)

### 3. heimcontrol.js

Node.js နှင့် Raspberry Pi ဖြင့် home automation ဖြစ်သည်။

- [GitHub: heimcontrol.js](https://github.com/ni-c/heimcontrol.js)

---

## Smart Home Components

### Voice Control

| Platform | Integration | Device |
|----------|-------------|--------|
| **Amazon Alexa** | Alexa Skills | Echo, Echo Dot |
| **Google Assistant** | Google Home | Google Nest |
| **Jasper** | Custom voice | Raspberry Pi |

- [GitHub: AlexaPi](https://github.com/sammachin/AlexaPi)
- [GitHub: flask-ask](https://github.com/johnwheeler/flask-ask)
- [GitHub: Jasper](https://github.com/jasperproject/jasper)

### Amazon Echo Bridge

Alexa ကို home automation system များနှင့် ချိတ်ဆက်ပေးသည်။

- [GitHub: Amazon Echo Bridge](https://github.com/armzilla/amazon-echo-ha-bridge)

---

## Project: Smart Room Monitoring System

### System Architecture

```
┌─────────────────────────────────────────────┐
│              Smart Room System               │
├─────────────────────────────────────────────┤
│                                              │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│  │ DHT22   │    │ PIR     │    │ LDR     │  │
│  │ Temp/Hum│    │ Motion  │    │ Light   │  │
│  └────┬────┘    └────┬────┘    └────┬────┘  │
│       │              │              │        │
│       └──────────────┼──────────────┘        │
│                      │                       │
│               ┌──────┴──────┐                │
│               │    ESP32    │                │
│               └──────┬──────┘                │
│                      │ WiFi/MQTT             │
│               ┌──────┴──────┐                │
│               │ MQTT Broker │                │
│               └──────┬──────┘                │
│                      │                       │
│         ┌────────────┼────────────┐          │
│         │            │            │          │
│  ┌──────┴──────┐ ┌──┴───┐ ┌─────┴──────┐   │
│  │Home Assistant│ │Node- │ │  Grafana   │   │
│  │  Dashboard   │ │ RED  │ │ Dashboard  │   │
│  └─────────────┘ └──────┘ └────────────┘   │
└─────────────────────────────────────────────┘
```

### ESP32 Code

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

#define DHTPIN 4
#define DHTTYPE DHT22
#define PIRPIN 5
#define LDRPIN 34

const char* ssid = "YourWiFi";
const char* password = "YourPassword";
const char* mqtt_server = "192.168.1.100";

WiFiClient espClient;
PubSubClient client(espClient);
DHT dht(DHTPIN, DHTTYPE);

void setup() {
    Serial.begin(115200);
    dht.begin();
    pinMode(PIRPIN, INPUT);
    pinMode(LDRPIN, INPUT);

    setup_wifi();
    client.setServer(mqtt_server, 1883);
}

void setup_wifi() {
    WiFi.begin(ssid, password);
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("WiFi Connected");
}

void loop() {
    if (!client.connected()) {
        reconnect();
    }
    client.loop();

    // Read sensors
    float temp = dht.readTemperature();
    float hum = dht.readHumidity();
    int motion = digitalRead(PIRPIN);
    int light = analogRead(LDRPIN);

    // Publish data
    if (!isnan(temp) && !isnan(hum)) {
        char payload[100];
        snprintf(payload, sizeof(payload),
            "{\"temp\":%.1f,\"hum\":%.1f,\"motion\":%d,\"light\":%d}",
            temp, hum, motion, light);
        client.publish("home/room1/data", payload);
    }

    delay(5000);
}

void reconnect() {
    while (!client.connected()) {
        if (client.connect("ESP32Room1")) {
            Serial.println("MQTT Connected");
        } else {
            delay(5000);
        }
    }
}
```

---

## Node-RED Integration

**Node-RED** သည် flow-based programming tool ဖြစ်ပြီး IoT automation အတွက် အလွန် အသုံးဝင်သည်။

### Installation

```bash
docker run -d -p 1880:1880 --name nodered nodered/node-red
```

### Flow Example

```
MQTT In → JSON Parse → Function (Filter) → Dashboard
              ↓
         Database (InfluxDB)
```

---

## လေ့ကျင့်ခန်း

1. Home Assistant ကို Docker ဖြင့် install လုပ်ပါ
2. ESP32 ဖြင့် MQTT မှ sensor data ပို့ပြီး Home Assistant တွင် ပြပါ
3. Automation rule တစ်ခု ဖန်တီးပါ (ဥပမာ - temperature > 30°C ဖြစ်လျှင် fan ဖွင့်)

---

**နောက်အခန်း:** [IoT Security အခြေခံများ](./04-security-basics.md)
