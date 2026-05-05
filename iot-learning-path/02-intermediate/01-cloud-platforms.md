# ☁️ အခန်း (၁) - IoT Cloud Platform များ

## IoT Cloud Platform ဆိုတာ ဘာလဲ

**IoT Cloud Platform** သည် IoT device များမှ ဒေတာများကို လက်ခံ၊ သိမ်းဆည်း၊ ခွဲခြမ်းစိတ်ဖြာပြီး ထိန်းချုပ်နိုင်သော cloud service ဖြစ်သည်။

---

## Major Cloud IoT Platforms

### 1. AWS IoT Core

Amazon Web Services ၏ IoT platform ဖြစ်သည်။

**အဓိက feature များ:**
- **MQTT, HTTP, LoRaWAN** support
- **Device Shadow** - device state ကို virtual representation ထားခြင်း
- **Rules Engine** - ဒေတာကို filter, transform, route လုပ်ခြင်း
- **Security** - X.509 certificate, IAM policies

**Architecture:**
```
Device ──MQTT──▶ AWS IoT Core ──▶ Rules Engine ──▶ Lambda/DynamoDB
                                              ──▶ S3
                                              ──▶ SNS/SQS
```

**ဥပမာ (MQTT Publish):**
```python
from AWSIoTPythonSDK.MQTTLib import AWSIoTMQTTClient

client = AWSIoTMQTTClient("deviceId")
client.configureEndpoint("endpoint.iot.region.amazonaws.com", 8883)
client.configureCredentials("rootCA.pem", "private.key", "cert.pem")

client.connect()
client.publish("sensors/data", '{"temp": 25, "humidity": 60}', 0)
```

---

### 2. Azure IoT Hub

Microsoft Azure ၏ IoT platform ဖြစ်သည်။

**အဓိက feature များ:**
- **Device Twins** - device metadata ကို cloud တွင်ထိန်းချုပ်ခြင်း
- **Direct Methods** - device သို့ command ပို့ခြင်း
- **Message Routing** - ဒေတာကို endpoint အမျိုးမျိုးသို့ route လုပ်ခြင်း
- **Edge Runtime** - Azure IoT Edge ဖြင့် edge computing

**Azure IoT Components:**
| Component | လုပ်ဆောင်ချက် |
|-----------|--------------|
| IoT Hub | Device ချိတ်ဆက်မှု |
| IoT Edge | Edge computing |
| IoT Central | SaaS solution |
| DPS | Device Provisioning |
| Stream Analytics | Real-time processing |

---

### 3. Blynk

**Blynk** သည် IoT အတွက် အလွယ်ကူဆုံး platform ဖြစ်ပြီး mobile app ဖြင့် device ထိန်းချုပ်နိုင်သည်။

**အားသာချက်များ:**
- Mobile app builder
- Drag-and-drop dashboard
- Arduino, ESP, RPi support
- Free tier available

**ဥပမာ (Arduino + Blynk):**
```cpp
#define BLYNK_TEMPLATE_ID "TMPL_xxx"
#define BLYNK_DEVICE_NAME "MyDevice"
#define BLYNK_AUTH_TOKEN "YourAuthToken"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>

char ssid[] = "YourWiFi";
char pass[] = "YourPassword";

void setup() {
    Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop() {
    Blynk.run();
}
```

- [GitHub: Blynk](https://github.com/blynkkk/blynk-server)

---

### 4. ThingSpeak

MathWorks ၏ IoT analytics platform ဖြစ်သည်။

**အဓိက feature များ:**
- Data logging
- MATLAB analysis
- Visualizations
- Alerts

---

## Open Source IoT Platforms

### 5. Thingsboard

Open-source IoT platform ဖြစ်ပြီး device management, data collection, visualization ပါဝင်သည်။

- [GitHub: Thingsboard Gateway](https://github.com/thingsboard/thingsboard-gateway)

### 6. Mainflux

Microservices-based open-source IoT platform ဖြစ်သည်။

- [GitHub: Mainflux](https://github.com/Mainflux/mainflux)

### 7. DeviceHive

IoT Data Platform - connectivity, device management, data processing ပါဝင်သည်။

- [GitHub: DeviceHive](https://github.com/devicehive)

### 8. ActorCloud

Low-power IoT network အတွက် platform ဖြစ်သည်။ Multiple protocol access, message flow management ပါဝင်သည်။

- [GitHub: ActorCloud](https://github.com/actorcloud/ActorCloud)

### 9. Astarte

Elixir ဖြင့်ရေးထားသော turnkey IoT platform ဖြစ်သည်။ Data modeling, automated data reduction, real-time events ပါဝင်သည်။

- [GitHub: Astarte](https://github.com/astarte-platform/astarte)

---

## Platform နှိုင်းယှဉ်ချက်

| Platform | Free Tier | Protocols | Ease of Use | Best For |
|----------|-----------|-----------|-------------|----------|
| AWS IoT | Limited | MQTT, HTTP | Medium | Enterprise |
| Azure IoT | Limited | MQTT, AMQP | Medium | Microsoft stack |
| Blynk | Yes | MQTT | Easy | Hobbyist |
| Thingsboard | Yes | MQTT, HTTP | Medium | Self-hosted |
| ThingSpeak | Yes | HTTP | Easy | Data analysis |

---

## IoT Data Storage

### Database ရွေးချယ်မှု

| Database | အမျိုးအစား | Use Case |
|----------|-----------|----------|
| **InfluxDB** | Time-series | Sensor data |
| **MongoDB** | Document | Flexible schema |
| **PostgreSQL** | Relational | Structured data |
| **Redis** | In-memory | Real-time cache |
| **HStreamDB** | Streaming | IoT data streaming |

- [GitHub: HStreamDB](https://github.com/hstreamdb/hstream)

---

## လေ့ကျင့်ခန်း

1. Blynk platform တွင် account ဖန်တီးပြီး ESP32 ဖြင့် temperature data ပို့ပါ
2. ThingSpeak တွင် channel ဖန်တီးပြီး sensor data ပြပါ
3. Thingsboard ကို Docker ဖြင့် install လုပ်ပါ

---

**နောက်အခန်း:** [MQTT Broker တည်ဆောက်ခြင်း](./02-mqtt-broker-setup.md)
