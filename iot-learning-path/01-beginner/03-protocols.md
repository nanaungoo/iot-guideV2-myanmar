# 📡 အခန်း (၃) - Communication Protocol များ

## IoT တွင် အသုံးပြုသော Protocol များ

IoT device များ အချင်းချင်း ဒေတာ ဖလှယ်ရန် **Protocol** များကို အသုံးပြုသည်။ Protocol ဆိုသည်မှာ ဒေတာပို့ဆောင်ရေး စည်းမျဉ်းများဖြစ်သည်။

---

## 1. MQTT (Message Queuing Telemetry Transport)

MQTT သည် IoT တွင် **အများဆုံး အသုံးပြု**သော lightweight messaging protocol ဖြစ်သည်။

### MQTT ၏ အဓိက အချက်များ

| လက္ခဏာ | ရှင်းလင်းချက် |
|---------|--------------|
| Architecture | Publish/Subscribe (Pub/Sub) |
| Transport | TCP/IP |
| Message Size | အလွန် သေးငယ် (2 bytes header) |
| QoS Levels | 0, 1, 2 |
| Use Case | Low bandwidth, high latency networks |

### MQTT Architecture

```
                    ┌──────────────┐
                    │  MQTT Broker │
                    │   (Server)   │
                    └──────┬───────┘
                           │
            ┌──────────────┼──────────────┐
            │              │              │
     ┌──────┴──────┐ ┌────┴────┐ ┌───────┴──────┐
     │  Publisher  │ │  Both   │ │  Subscriber  │
     │  (Sensor)   │ │ (Gateway)│ │  (App)       │
     └─────────────┘ └─────────┘ └──────────────┘
```

### MQTT Topic စနစ်

MQTT တွင် **Topic** များဖြင့် ဒေတာကို အုပ်စုခွဲသည်။

```
home/livingroom/temperature    → ဧည့်ခန်း အပူချိန်
home/kitchen/humidity           → မီးဖိုခေါင်း စိုထိုင်းဆ
factory/machine1/status         → စက်ရုံ စက်အခြေအနေ
farm/field1/soil_moisture       → လယ်မြေ စိုထိုင်းဆ
```

### MQTT QoS Levels

| Level | အမည် | ရှင်းလင်းချက် |
|-------|-------|--------------|
| QoS 0 | At most once | တစ်ကြိမ်သာ ပို့၊ ပြန်ပို့မပေး (ပျောက်ကွက်ရှိနိုင်) |
| QoS 1 | At least once | အနည်းဆုံး တစ်ကြိမ် ပို့၊ duplicate ရှိနိုင် |
| QoS 2 | Exactly once | တစ်ကြိမ်တည်း ပို့၊ အတိကျဆုံး (အကုန်အကျဆုံး) |

### MQTT Code ဥပမာ (Python - paho-mqtt)

```python
import paho.mqtt.client as mqtt

# Broker ချိတ်ဆက်ခြင်း
def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("home/sensor/temperature")

# Message လက်ခံခြင်း
def on_message(client, userdata, msg):
    print(f"Topic: {msg.topic} | Message: {msg.payload.decode()}")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("broker.hivemq.com", 1883, 60)
client.loop_forever()
```

### MQTT Broker များ

| Broker | အမျိုးအစား | အသုံးပြုပုံ |
|--------|-----------|------------|
| **Mosquitto** | Open Source | Local development |
| **HiveMQ** | Open Source / Commercial | Enterprise IoT |
| **EMQ X** | Open Source | High performance |
| **AWS IoT Core** | Cloud Service | AWS integration |
| **Azure IoT Hub** | Cloud Service | Azure integration |

---

## 2. CoAP (Constrained Application Protocol)

CoAP သည် **resource-constrained device** များအတွက် ဒီဇိုင်းထုတ်ထားသော protocol ဖြစ်သည်။

### CoAP vs HTTP

| လက္ခဏာ | CoAP | HTTP |
|---------|------|------|
| Transport | UDP | TCP |
| Message Size | သေးငယ် | ကြီးမား |
| Power Usage | နည်း | များ |
| Method | GET, POST, PUT, DELETE | GET, POST, PUT, DELETE |
| Use Case | IoT devices | Web applications |

### CoAP ၏ အားသာချက်များ

- **Low overhead** - header အရွယ်အစား သေးငယ်
- **UDP-based** - TCP ထက် ပိုမြန်
- **RESTful** - HTTP ကဲ့သို့ resource model
- **Built-in discovery** - device ရှာဖွေခြင်း

---

## 3. HTTP/HTTPS

HTTP သည် Web-based IoT application များအတွက် အသုံးပြုသည်။

### HTTP အသုံးပြုသော IoT Framework များ

- **Lan** - CoAP, WebSocket, MQTT, HTTP support
- **devify-server** - Lightweight IoT application server
- **aWOT** - Web server library for Arduino/ESP

### REST API ဥပမာ (IoT Sensor Data)

```http
GET /api/sensors/temperature HTTP/1.1
Host: iot.example.com

Response:
{
    "sensor_id": "temp_001",
    "value": 25.5,
    "unit": "celsius",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## 4. WebSocket

WebSocket သည် **real-time bidirectional** communication အတွက် သုံးသည်။

### WebSocket ၏ အားသာချက်များ

- **Full-duplex** - နှစ်ဖက်စလုံးမှ တစ်ပြိုင်နက် ပို့နိုင်
- **Low latency** - အချိန်နှောင့်နှေးမှု နည်း
- **Persistent connection** - connection ကို ဆက်လက်ထိန်းထား

---

## 5. Bluetooth / BLE (Bluetooth Low Energy)

BLE သည် **low power wireless** communication အတွက် သုံးသည်။

### BLE vs Classic Bluetooth

| လက္ခဏာ | BLE | Classic Bluetooth |
|---------|-----|-------------------|
| Power | အလွန် နည်း | များ |
| Data Rate | 1 Mbps | 3 Mbps |
| Range | ~50m | ~100m |
| Use Case | IoT sensors | Audio, File transfer |

### BLE Application များ

- **Wearable devices** - Smartwatch, Fitness tracker
- **Indoor positioning** - Beacon
- **Smart home** - Door lock, Light control

---

## 6. LoRa / LoRaWAN

LoRa သည် **long-range, low-power** wireless communication အတွက် သုံးသည်။

### LoRa ၏ အဓိက အချက်များ

| Specification | တန်ဖိုး |
|--------------|---------|
| Range | 5-15 km (rural), 2-5 km (urban) |
| Data Rate | 0.3-50 kbps |
| Power | အလွန် နည်း |
| Frequency | 868 MHz (EU), 915 MHz (US) |

### LoRaWAN Architecture

```
End Devices (Sensors)
       │
       │ LoRa Radio
       ▼
   LoRa Gateway
       │
       │ IP Network
       ▼
   LoRa Server
       │
       ▼
   Application Server
```

---

## Protocol ရွေးချယ်မှု လမ်းညွှန်

| အခြေအနေ | အကြံပြု Protocol | အကြောင်းပြချက် |
|---------|------------------|-----------------|
| Low bandwidth | MQTT | Lightweight, efficient |
| Request/Response | HTTP/CoAP | RESTful pattern |
| Real-time data | WebSocket | Low latency |
| Short range, low power | BLE | Ultra-low power |
| Long range | LoRaWAN | 15km+ range |
| Industrial | MQTT + TLS | Secure, reliable |

---

## လေ့ကျင့်ခန်း

1. MQTT client library ကို install လုပ်ပြီး public broker တစ်ခုသို့ message ပို့ကြည့်ပါ
2. CoAP နှင့် HTTP ၏ ကွာခြားချက်များကို ဇယားဖြင့် နှိုင်းယှဉ်ပါ
3. သင့် project အတွက် ဘယ် protocol က အသင့်တော်ဆုံးလဲ စဉ်းစားပါ

---

**နောက်အခန်း:** [Sensor နှင့် Actuator အခြေခံများ](./04-sensors-actuators.md)
