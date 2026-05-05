# 🔧 အခန်း (၂) - Hardware မိတ်ဆက်

## IoT Development အတွက် အသုံးများသော Hardware များ

---

### 1. Arduino

**Arduino** သည် open-source electronics platform ဖြစ်ပြီး၊ IoT စတင်လေ့လာသူများအတွက် အကောင်းဆုံးဖြစ်သည်။

#### Arduino Uno ၏ အဓိက အချက်များ

| Specification | တန်ဖိုး |
|--------------|---------|
| Microcontroller | ATmega328P |
| Operating Voltage | 5V |
| Digital I/O Pins | 14 (PWM: 6) |
| Analog Input Pins | 6 |
| Flash Memory | 32 KB |
| Clock Speed | 16 MHz |

#### Arduino Code ဥပမာ (Blink LED)

```cpp
// LED တစ်လုံးကို ဖွင့်/ပိတ် လုပ်ခြင်း
void setup() {
    pinMode(13, OUTPUT);    // Pin 13 ကို Output အဖြစ် သတ်မှတ်
}

void loop() {
    digitalWrite(13, HIGH); // LED ဖွင့်
    delay(1000);            // 1 စက္ကန့် စောင့်
    digitalWrite(13, LOW);  // LED ပိတ်
    delay(1000);            // 1 စက္ကန့် စောင့်
}
```

#### Arduino Framework များ

- **Arduino IDE** - ရိုးရှင်းသော Development Environment
- **PlatformIO** - Advanced IDE (VS Code တွင် အသုံးပြုနိုင်)
- **Ino** - Command-line toolkit for Arduino

---

### 2. ESP8266

**ESP8266** သည် WiFi-enabled microcontroller chip ဖြစ်ပြီး၊ ဈေးနှုန်းချိုသာ၍ IoT အတွက် အလွန် လူကြိုက်များသည်။

#### ESP8266 (NodeMCU) ၏ အဓိက အချက်များ

| Specification | တန်ဖိုး |
|--------------|---------|
| CPU | Xtensa LX106 (80/160 MHz) |
| WiFi | 802.11 b/g/n |
| RAM | 160 KB |
| Flash | 4 MB (typical) |
| GPIO Pins | 17 |
| Voltage | 3.3V |

#### ESP8266 WiFi ချိတ်ဆက်ခြင်း ဥပမာ

```cpp
#include <ESP8266WiFi.h>

const char* ssid = "YourWiFiName";
const char* password = "YourWiFiPassword";

void setup() {
    Serial.begin(115200);
    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("WiFi Connected!");
    Serial.println(WiFi.localIP());
}

void loop() {
    // ဒီမှာ သင့် code ရေးပါ
}
```

---

### 3. ESP32

**ESP32** သည် ESP8266 ၏ နောက်မျိုးဆက်ဖြစ်ပြီး၊ WiFi + Bluetooth + BLE ပါဝင်သည်။

#### ESP32 ၏ အားသာချက်များ

- **Dual-core CPU** (240 MHz)
- **WiFi + Bluetooth + BLE** built-in
- **More GPIO pins** (34 pins)
- **Touch sensors** built-in
- **DAC/ADC** built-in

#### ESP-IDF Framework

ESP32 အတွက် Espressif ၏ official framework ဖြစ်သော **ESP-IDF** ကို အသုံးပြုနိုင်သည်။

- [ESP-IDF GitHub](https://github.com/espressif/esp-idf)
- **Arduino Core for ESP32** - Arduino IDE ဖြင့်လည်း ရေးနိုင်

---

### 4. Raspberry Pi

**Raspberry Pi** သည် single-board computer ဖြစ်ပြီး၊ Linux OS ကို run နိုင်သောကြောင့် ပိုမို ရှုပ်ထွေးသော IoT project များအတွက် သင့်လျော်သည်။

#### Raspberry Pi 4 ၏ အဓိက အချက်များ

| Specification | တန်ဖိုး |
|--------------|---------|
| CPU | BCM2711 (Cortex-A72, 1.5 GHz) |
| RAM | 1/2/4/8 GB |
| WiFi | 802.11ac |
| Bluetooth | 5.0 |
| GPIO Pins | 40 |
| USB | 2x USB 3.0, 2x USB 2.0 |

#### Raspberry Pi ဖြင့် GPIO ထိန်းချုပ်ခြင်း (Python)

```python
import RPi.GPIO as GPIO
import time

# GPIO Setup
GPIO.setmode(GPIO.BCM)
GPIO.setup(18, GPIO.OUT)

# LED ဖွင့်/ပိတ်
while True:
    GPIO.output(18, GPIO.HIGH)  # LED ဖွင့်
    time.sleep(1)
    GPIO.output(18, GPIO.LOW)   # LED ပိတ်
    time.sleep(1)
```

#### Raspberry Pi OS များ

- **Raspbian** - ပုံမှန် အသုံးပြုရန်
- **HypriotOS** - Docker အတွက် optimized
- **Armbian** - Debian-based, embedded usage

---

## Hardware Communication Protocols

### GPIO (General Purpose Input/Output)

GPIO သည် microcontroller ၏ pin များဖြစ်ပြီး၊ sensor နှင့် actuator များကို ချိတ်ဆက်ရန် အသုံးပြုသည်။

```
     ┌──────────────┐
     │ Microcontroller│
     │               │
     │  GPIO Pin 1 ──┼──▶ LED
     │  GPIO Pin 2 ──┼──▶ Relay
     │  GPIO Pin 3 ◀─┼── Button
     │  GPIO Pin 4 ◀─┼── Sensor
     └──────────────┘
```

### I2C (Inter-Integrated Circuit)

I2C သည် wire ၂ ခုသာ လိုအပ်သော serial communication protocol ဖြစ်သည်။

| Pin | အမည် | လုပ်ဆောင်ချက် |
|-----|-------|--------------|
| SDA | Serial Data | ဒေတာ ပို့/လက်ခံ |
| SCL | Serial Clock | Clock signal |

**အသုံးပြုပုံ:** Multiple sensors များကို bus တစ်ခုတည်းဖြင့် ချိတ်ဆက်နိုင်ခြင်း

### SPI (Serial Peripheral Interface)

SPI သည် high-speed serial communication protocol ဖြစ်ပြီး၊ display၊ SD card ကဲ့သို့သော device များအတွက် သုံးသည်။

| Pin | အမည် | လုပ်ဆောင်ချက် |
|-----|-------|--------------|
| MOSI | Master Out Slave In | Master → Slave ဒေတာ |
| MISO | Master In Slave Out | Slave → Master ဒေတာ |
| SCLK | Serial Clock | Clock signal |
| CS | Chip Slave Select | Device ရွေးချယ်ခြင်း |

---

## Hardware ရွေးချယ်မှု လမ်းညွှန်

| Project အမျိုးအစား | အကြံပြု Hardware | အကြောင်းပြချက် |
|---------------------|------------------|-----------------|
| LED/Sensor basic | Arduino Uno | ရိုးရှင်း၊ စျေးချို |
| WiFi IoT Project | ESP8266/ESP32 | WiFi built-in |
| Complex computation | Raspberry Pi | Linux OS run နိုင် |
| Bluetooth Project | ESP32 | BLE + WiFi built-in |
| Industrial IoT | Arduino + Shield | Reliability |

---

## လေ့ကျင့်ခန်း

1. Arduino Uno ဖြင့် LED blink project ကို စမ်းလုပ်ကြည့်ပါ
2. ESP8266 ဖြင့် WiFi ချိတ်ဆက်ပြီး Serial Monitor တွင် IP address ကို ကြည့်ပါ
3. GPIO, I2C, SPI တို့၏ ကွာခြားချက်များကို ဇယားဖြင့် နှိုင်းယှဉ်ပါ

---

**နောက်အခန်း:** [Communication Protocol များ - MQTT, CoAP, HTTP](./03-protocols.md)
