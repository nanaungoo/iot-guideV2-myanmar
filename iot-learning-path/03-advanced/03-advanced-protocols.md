# 🔗 အခန်း (၃) - IoT Protocol Stack အဆင့်မြင့် အသုံးပြုခြင်း

## Protocol Stack Overview

IoT communication အတွက် protocol layer အမျိုးမျိုး ရှိသည်။

```
┌─────────────────────────────────────┐
│      Application Layer              │
│   MQTT, CoAP, HTTP, WebSocket      │
├─────────────────────────────────────┤
│      Transport Layer                │
│   TCP, UDP                         │
├─────────────────────────────────────┤
│      Network Layer                  │
│   IPv4, IPv6, 6LoWPAN              │
├─────────────────────────────────────┤
│      Link Layer                     │
│   WiFi, BLE, LoRa, Zigbee, Thread  │
├─────────────────────────────────────┤
│      Physical Layer                 │
│   Radio, Wired                     │
└─────────────────────────────────────┘
```

---

## Advanced Protocol Libraries

### MQTT 5.0 Features

MQTT 5.0 သည် MQTT 3.1.1 ထက် feature များစွာ ပိုမိုပါဝင်သည်။

| Feature | ရှင်းလင်းချက် |
|---------|--------------|
| **Shared Subscriptions** | Load balancing အတွက် |
| **Message Expiry** | Message TTL သတ်မှတ်ခြင်း |
| **Topic Alias** | Topic name ကို alias ဖြင့် အစားထိုး |
| **User Properties** | Custom metadata ထည့်ခြင်း |
| **Reason Codes** | Detailed error codes |
| **Request/Response** | Response topic support |

### CoAP Advanced Features

**CoAP** သည် constrained device များအတွက် RESTful protocol ဖြစ်သည်။

- **Observe** - Resource changes ကို subscribe လုပ်ခြင်း
- **Block Transfer** - Large payload ပို့ခြင်း
- **Resource Discovery** - Device capability ရှာဖွေခြင်း

### SMCP (Simple Mesh Communication Protocol)

- SMCP သည် mesh networking protocol ဖြစ်သည်။

---

## LoRaWAN Advanced

### LoRaWAN Architecture

```
End Devices (Sensors)
       │
       │ LoRa Radio (Sub-GHz)
       ▼
   LoRa Gateway (1+)
       │
       │ IP (Backhaul)
       ▼
   LoRa Network Server
       │
       ▼
   Application Server
```

### LoRaWAN Classes

| Class | ရှင်းလင်းချက် | Power | Use Case |
|-------|--------------|-------|----------|
| **Class A** | Bi-directional, end-device initiated | Lowest | Sensor data |
| **Class B** | Bi-directional, scheduled receive | Medium | Actuators |
| **Class C** | Bi-directional, always listening | Highest | Real-time control |

---

## OpenThread

Google ၏ Thread networking protocol implementation ဖြစ်သည်။

- IPv6-based mesh networking
- Low power
- Self-healing mesh
- [OpenThread](https://openthread.io/)

---

## NFC (Near Field Communication)

### NFC in IoT

| Use Case | ရှင်းလင်းချက် |
|----------|--------------|
| Device Pairing | NFC tap ဖြင့် pairing |
| Access Control | NFC card ဖြင့် ဝင်ရောက်ခွင့် |
| Payment | NFC payment |
| Data Transfer | Small data exchange |

### NFC Libraries

- **PhoneGap NFC** - NFC plugin for Cordova
- [GitHub: PhoneGap NFC](https://github.com/chariotsolutions/phonegap-nfc)

---

## Serial Communication

### Serial Protocol Libraries

| Library | Platform | Feature |
|---------|----------|---------|
| PJON | Arduino | Multi-master serial |
| btstack | Multi-platform | Bluetooth stack |
| uIP | Embedded | TCP/IP stack |

- [GitHub: PJON](https://github.com/gioblu/PJON)
- [GitHub: btstack](https://github.com/bluekitchen/btstack)
- [GitHub: uIP](https://github.com/adamdunkels/uip)

---

## Protocol Integration Patterns

### Pattern 1: Multi-Protocol Gateway

```
BLE Devices ──┐
              ├──▶ Gateway ──MQTT──▶ Cloud
LoRa Devices ─┘
```

### Pattern 2: Protocol Translation

```
Sensor (CoAP) ──▶ Gateway ──MQTT──▶ Cloud
                       │
                  Protocol Translation
```

### Pattern 3: Edge Processing

```
Sensor ──MQTT──▶ Edge Node ──HTTP──▶ Cloud
                    │
              Local Processing
              Data Aggregation
              Alert Generation
```

---

## Network Topologies

### Star Topology

```
       Device 1
          │
Device 2──┼──Gateway──Cloud
          │
       Device 3
```

### Mesh Topology

```
Device 1 ──── Device 2
   │    ╲   ╱    │
   │     ╲ ╱     │
   │      ╳      │
   │     ╱ ╲     │
   │    ╱   ╲    │
Device 3 ──── Device 4
```

### Tree Topology

```
            Cloud
              │
           Gateway
           ╱     ╲
      Router    Router
       ╱  ╲      ╱  ╲
    Dev  Dev  Dev  Dev
```

---

## လေ့ကျင့်ခန်း

1. MQTT 5.0 broker ကို setup လုပ်ပြီး shared subscription စမ်းပါ
2. CoAP client ဖြင့် resource discovery လုပ်ပါ
3. Multi-protocol gateway architecture ကို design လုပ်ပါ

---

**နောက်အခန်း:** [Machine Learning ကို IoT တွင် အသုံးချခြင်း](./04-ml-in-iot.md)
