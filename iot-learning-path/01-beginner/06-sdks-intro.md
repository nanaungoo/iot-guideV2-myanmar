# 📦 အခန်း (၆) - IoT SDK များ မိတ်ဆက်

## SDK ဆိုတာ ဘာလဲ

**SDK (Software Development Kit)** သည် specific platform တစ်ခုအတွက် application ရေးရာတွင် လိုအပ်သော tool, library, documentation များ ပါဝင်သော package ဖြစ်သည်။

---

## Cloud IoT SDK များ

### 1. AWS IoT Device SDK

AWS IoT Core သို့ device ချိတ်ဆက်ရန် SDK ဖြစ်သည်။

**Supported Languages:**
- Python
- JavaScript (Node.js)
- Java
- C++
- C

**ဥပမာ (Python):**
```python
from AWSIoTPythonSDK.MQTTLib import AWSIoTMQTTClient

client = AWSIoTMQTTClient("myDevice")
client.configureEndpoint("xxxxxx.iot.us-east-1.amazonaws.com", 8883)
client.configureCredentials("root-CA.crt", "private.pem.key", "certificate.pem.crt")

client.connect()
client.publish("sensors/temperature", '{"temp": 25.5}', 0)
```

- [GitHub: AWS IoT SDK](https://github.com/aws/aws-iot-device-sdk-arduino-yun)

### 2. Azure IoT SDK

Azure IoT Hub သို့ device ချိတ်ဆက်ရန် SDK ဖြစ်သည်။

**Supported Languages:**
- C
- C#
- Java
- Python
- Node.js

- [GitHub: Azure IoT SDK](https://github.com/Azure/azure-iot-sdks)

### 3. Azure IoT Gateway SDK

Edge computing အတွက် gateway SDK ဖြစ်သည်။

- [GitHub: Azure IoT Gateway SDK](https://github.com/Azure/azure-iot-gateway-sdk)

---

## Hardware-specific SDK များ

### 4. ESP8266 Arduino Core

ESP8266 chip အတွက် Arduino-compatible core ဖြစ်သည်။

```cpp
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>

void setup() {
    WiFi.begin("SSID", "password");
    // ... WiFi connection code
}

void loop() {
    if (WiFi.status() == WL_CONNECTED) {
        HTTPClient http;
        http.begin("http://example.com/api/data");
        int httpCode = http.GET();
        // ... handle response
    }
}
```

- [GitHub: ESP8266 Arduino Core](https://github.com/esp8266/Arduino)

### 5. WiringPi

Raspberry Pi GPIO ကို C ဖြင့် ထိန်းချုပ်နိုင်သော library ဖြစ်သည်။

```c
#include <wiringPi.h>

int main(void) {
    wiringPiSetup();
    pinMode(0, OUTPUT);

    while (1) {
        digitalWrite(0, HIGH);
        delay(500);
        digitalWrite(0, LOW);
        delay(500);
    }
    return 0;
}
```

- [GitHub: WiringPi](https://github.com/WiringPi/WiringPi)

### 6. .NET Core IoT

.NET Core ဖြင့် IoT device ထိန်းချုပ်နိုင်သော library ဖြစ်သည်။

```csharp
using System.Device.Gpio;

using var controller = new GpioController();
controller.OpenPin(17, PinMode.Output);

while (true) {
    controller.Write(17, PinValue.High);
    Thread.Sleep(500);
    controller.Write(17, PinValue.Low);
    Thread.Sleep(500);
}
```

- [GitHub: .NET Core IoT](https://github.com/dotnet/iot)

---

## Communication SDK များ

### 7. MQTT Client Libraries

| Language | Library | GitHub |
|----------|---------|--------|
| Python | paho-mqtt | eclipse/paho.mqtt.python |
| JavaScript | mqtt.js | mqttjs/MQTT.js |
| C | Eclipse Paho C | eclipse/paho.mqtt.c |
| Java | Eclipse Paho Java | eclipse/paho.mqtt.java |
| Swift | CocoaMQTT | emqtt/CocoaMQTT |

### 8. ArduinoJson

Arduino အတွက် JSON library ဖြစ်သည်။

```cpp
#include <ArduinoJson.h>

StaticJsonDocument<200> doc;
doc["sensor"] = "temperature";
doc["value"] = 25.5;

char buffer[256];
serializeJson(doc, buffer);
// buffer = {"sensor":"temperature","value":25.5}
```

- [GitHub: ArduinoJson](https://github.com/bblanchon/ArduinoJson)

---

## SDK ရွေးချယ်မှု လမ်းညွှန်

| အခြေအနေ | အကြံပြု SDK | အကြောင်းပြချက် |
|---------|-------------|-----------------|
| AWS အသုံးပြု | AWS IoT SDK | Native integration |
| Azure အသုံးပြု | Azure IoT SDK | Native integration |
| Arduino project | ArduinoJson + MQTT lib | Lightweight |
| Raspberry Pi | WiringPi / .NET IoT | Full GPIO control |
| ESP32 production | ESP-IDF | Complete features |

---

## လေ့ကျင့်ခန်း

1. ArduinoJson library ဖြင့် JSON data ဖန်တီးပါ
2. MQTT client library ကို install လုပ်ပြီး basic publish/subscribe လုပ်ပါ
3. Cloud SDK တစ်ခုခုကို configure လုပ်ပါ

---

**နောက်အခန်း:** [Intermediate Level - IoT Cloud Platform များ](../../02-intermediate/01-cloud-platforms.md)
