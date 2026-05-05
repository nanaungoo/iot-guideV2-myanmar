# 🛠️ အခန်း (၅) - IoT Framework များ မိတ်ဆက်

## IoT Framework ဆိုတာ ဘာလဲ

**IoT Framework** သည် IoT application များ တည်ဆောက်ရာတွင် အခြေခံအုတ်မြစ်အဖြစ် အသုံးပြုနိုင်သော library နှင့် tool များ စုစည်းမှုဖြစ်သည်။

---

## Beginner-friendly Framework များ

### 1. Arduino Framework

Arduino သည် IoT စတင်လေ့လာသူများအတွက် အကောင်းဆုံး framework ဖြစ်သည်။

**အားသာချက်များ:**
- ရိုးရှင်းသော API
- Community support ကြီးမား
- Library အများအပြား
- Hardware variety များ

**Arduino-compatible boards:**
- Arduino Uno, Nano, Mega
- ESP8266, ESP32
- STM32

### 2. MicroPython

MicroPython သည် Python ကို microcontroller တွင် run နိုင်အောင် ပြုလုပ်ထားခြင်းဖြစ်သည်။

**ဥပမာ:**
```python
from machine import Pin
import time

led = Pin(2, Pin.OUT)

while True:
    led.on()
    time.sleep(1)
    led.off()
    time.sleep(1)
```

**အားသာချက်များ:**
- Python syntax သုံးနိုင်
- REPL (Read-Eval-Print Loop) support
- ESP32, ESP8266, Raspberry Pi Pico တွင် run နိုင်

### 3. ESP-IDF (Espressif IoT Development Framework)

ESP32 အတွက် official framework ဖြစ်သည်။

**အားသာချက်များ:**
- ESP32 feature အပြည့်အစုံ အသုံးပြုနိုင်
- FreeRTOS integration
- OTA (Over-the-Air) update support
- WiFi, BLE, Bluetooth အပြည့်အစုံ

---

## JavaScript-based Framework များ

### 4. Johnny-Five

JavaScript ဖြင့် robot နှင့် IoT application ရေးနိုင်သော framework ဖြစ်သည်။

**ဥပမာ:**
```javascript
const { Board, Led } = require("johnny-five");
const board = new Board();

board.on("ready", () => {
    const led = new Led(13);
    led.blink(500);
});
```

- [GitHub: johnny-five](https://github.com/rwaldron/johnny-five)

### 5. Cylon.js

JavaScript framework for robotics, physical computing, and IoT ဖြစ်သည်။

- [GitHub: Cylon](https://github.com/hybridgroup/cylon)

---

## Go-based Framework များ

### 6. GoBot

Golang ဖြင့် robotics နှင့် IoT application ရေးနိုင်သော framework ဖြစ်သည်။

**ဥပမာ:**
```go
package main

import (
    "time"
    "gobot.io/x/gobot"
    "gobot.io/x/gobot/drivers/gpio"
    "gobot.io/x/gobot/platforms/raspi"
)

func main() {
    r := raspi.NewAdaptor()
    led := gpio.NewLedDriver(r, "10")

    work := func() {
        gobot.Every(1*time.Second, func() {
            led.Toggle()
        })
    }

    robot := gobot.NewRobot("blinkBot",
        []gobot.Connection{r},
        []gobot.Device{led},
        work,
    )
    robot.Start()
}
```

- [GitHub: GoBot](https://github.com/hybridgroup/gobot)

---

## Java-based Framework များ

### 7. Eclipse Kura

Java ဖြင့် IoT application ရေးနိုင်သော open-source framework ဖြစ်သည်။

- Gateway-based architecture
- OSGi runtime
- [GitHub: Kura](https://github.com/eclipse/kura)

### 8. Pi4J

Raspberry Pi GPIO ကို Java ဖြင့် ထိန်းချုပ်နိုင်သော library ဖြစ်သည်။

---

## Python-based Framework များ

### 9. Pingo

Python ဖြင့် GPIO board များကို uniform API ဖြင့် ထိန်းချုပ်နိုင်သည်။

```python
import pingo

board = pingo.detect.get_board()
led_pin = board.pins[13]
led_pin.mode = pingo.OUT
led_pin.hi()
```

- [GitHub: pingo-py](https://github.com/pingo-io/pingo-py)

---

## Framework နှိုင်းယှဉ်ချက်

| Framework | Language | Platform | Difficulty | Use Case |
|-----------|----------|----------|------------|----------|
| Arduino | C/C++ | AVR, ESP, ARM | Beginner | General IoT |
| MicroPython | Python | ESP32, Pico | Beginner | Rapid prototyping |
| ESP-IDF | C | ESP32 | Intermediate | Production ESP32 |
| Johnny-Five | JavaScript | Arduino, RPi | Beginner | Web developers |
| GoBot | Go | Multi-platform | Intermediate | Go developers |
| Kura | Java | Gateway | Advanced | Enterprise |

---

## လေ့ကျင့်ခန်း

1. Arduino framework ဖြင့် LED blink project ကို ပြန်လုပ်ပါ
2. MicroPython ဖြင့် ESP32 တွင် LED blink လုပ်ပါ
3. Framework ၃ ခုကို နှိုင်းယှဉ်ပြီး သင့်အတွက် အကောင်းဆုံးကို ရွေးပါ

---

**နောက်အခန်း:** [IoT SDK များ မိတ်ဆက်](./06-sdks-intro.md)
