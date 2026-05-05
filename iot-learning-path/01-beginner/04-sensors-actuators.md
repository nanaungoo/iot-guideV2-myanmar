# 🌡️ အခန်း (၄) - Sensor နှင့် Actuator အခြေခံများ

## Sensor ဆိုတာ ဘာလဲ

**Sensor** သည် physical environment မှ အချက်အလက်များကို electrical signal အဖြစ် ပြောင်းလဲပေးသော ကိရိယာဖြစ်သည်။

---

## Sensor အမျိုးအစားများ

### Environmental Sensors

| Sensor | တိုင်းတာသော အရာ | Output | ဥပမာ |
|--------|-----------------|--------|------|
| **DHT11/DHT22** | Temperature, Humidity | Digital | အိမ်တွင်း အပူချိန် |
| **BMP280** | Pressure, Temperature | I2C/SPI | ရာသီဥတု |
| **BH1750** | Light Intensity | I2C | မီးအလင်း |
| **MQ-2** | Gas (Smoke, LPG) | Analog | မီးခိုး ရှာဖွေခြင်း |
| **Soil Moisture** | Soil Moisture | Analog | စိုက်ပျိုးရေး |

### Motion & Position Sensors

| Sensor | တိုင်းတာသော အရာ | Output | ဥပမာ |
|--------|-----------------|--------|------|
| **HC-SR04** | Distance | Digital | အကွာအဝေး |
| **PIR** | Motion | Digital | လူရှိ/မရှိ |
| **MPU6050** | Acceleration, Gyroscope | I2C | ရွေ့လျားမှု |
| **GPS (NEO-6M)** | Location | UART | တည်နေရာ |

### Biometric Sensors

| Sensor | တိုင်းတာသော အရာ | ဥပမာ |
|--------|-----------------|------|
| **MAX30102** | Heart Rate, SpO2 | Fitness tracker |
| **Fingerprint** | Fingerprint | လုံခြုံရေး |

---

## Actuator ဆိုတာ ဘာလဲ

**Actuator** သည် electrical signal ကို physical action အဖြစ် ပြောင်းလဲပေးသော ကိရိယာဖြစ်သည်။

## Actuator အမျိုးအစားများ

| Actuator | လုပ်ဆောင်ချက် | Control | ဥပမာ |
|----------|--------------|---------|------|
| **LED** | မီးထွန်း/ပိတ် | Digital | Indicator |
| **Relay** | High voltage ထိန်းချုပ် | Digital | မီးဖွင့်/ပိတ် |
| **Servo Motor** | ထောင့် ထိန်းချုပ် | PWM | Robot arm |
| **DC Motor** | လည်ပတ် | PWM + Driver | Fan, Wheel |
| **Buzzer** | အသံထွက် | Digital/PWM | Alarm |
| **LCD Display** | စာပြ | I2C | Status display |

---

## Sensor + Actuator Integration ဥပမာ

### Automatic Fan Control (Temperature-based)

```
Temperature Sensor (DHT22)
        │
        │ Analog/Digital
        ▼
   ESP32 Board
        │
        │ Digital/PWM
        ▼
   Relay Module → AC Fan
```

### Code ဥပမာ (Arduino)

```cpp
#include <DHT.h>

#define DHTPIN 4
#define DHTTYPE DHT22
#define RELAY_PIN 5
#define TEMP_THRESHOLD 30.0

DHT dht(DHTPIN, DHTTYPE);

void setup() {
    Serial.begin(115200);
    dht.begin();
    pinMode(RELAY_PIN, OUTPUT);
}

void loop() {
    float temp = dht.readTemperature();

    if (isnan(temp)) {
        Serial.println("Sensor read error!");
        return;
    }

    Serial.print("Temperature: ");
    Serial.print(temp);
    Serial.println(" °C");

    if (temp > TEMP_THRESHOLD) {
        digitalWrite(RELAY_PIN, HIGH);  // Fan ဖွင့်
        Serial.println("Fan ON");
    } else {
        digitalWrite(RELAY_PIN, LOW);   // Fan ပိတ်
        Serial.println("Fan OFF");
    }

    delay(2000);
}
```

---

## Wiring Diagram (Fritzing-style)

### DHT22 + ESP32 Wiring

```
DHT22          ESP32
─────          ─────
VCC  ────────▶ 3.3V
GND  ────────▶ GND
DATA ────────▶ GPIO4
```

### Relay Module + ESP32 Wiring

```
Relay Module   ESP32
──────────     ─────
VCC  ────────▶ 5V (or 3.3V)
GND  ────────▶ GND
IN   ────────▶ GPIO5
```

---

## Sensor Library များ

| Library | Sensor | Platform |
|---------|--------|----------|
| DHT sensor library | DHT11/22 | Arduino |
| Adafruit BMP280 | BMP280 | Arduino |
| BH1750 | BH1750 | Arduino |
| MPU6050 | MPU6050 | Arduino |
| RPi.GPIO | GPIO | Raspberry Pi |
| gpiozero | GPIO | Raspberry Pi |

---

## လေ့ကျင့်ခန်း

1. DHT11 sensor ဖြင့် temperature နှင့် humidity ကို Serial Monitor တွင် ပြပါ
2. PIR sensor ဖြင့် motion detection project တစ်ခု လုပ်ပါ
3. Temperature sensor ဖြင့် fan ကို automatic ထိန်းချုပ်ပါ

---

**နောက်အခန်း:** [IoT Framework များ မိတ်ဆက်](./05-frameworks-intro.md)
