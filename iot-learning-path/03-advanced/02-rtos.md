# ⏱️ အခန်း (၂) - RTOS (Real-Time Operating System) များ

## RTOS ဆိုတာ ဘာလဲ

**RTOS (Real-Time Operating System)** သည် deterministic timing guarantee ပေးသော operating system ဖြစ်သည်။ Task များကို သတ်မှတ်ထားသော အချိန်အတွင်း ပြီးစီးအောင် လုပ်ဆောင်ပေးသည်။

---

## RTOS vs General OS

| Feature | RTOS | General OS |
|---------|------|------------|
| Timing | Deterministic | Non-deterministic |
| Latency | Guaranteed | Variable |
| Priority | Strict | Best effort |
| Use Case | Embedded, Industrial | Desktop, Server |
| Size | Small (KB) | Large (GB) |

---

## Popular RTOS များ

### 1. FreeRTOS

Amazon ၏ microcontroller RTOS ဖြစ်ပြီး IoT တွင် အများဆုံး အသုံးပြုသည်။

- [GitHub: Amazon FreeRTOS](https://github.com/aws/amazon-freertos)
- AWS IoT integration
- OTA update support
- MQTT, WiFi, BLE support

### 2. Zephyr

Linux Foundation ၏ scalable RTOS ဖြစ်သည်။

- [GitHub: Zephyr](https://github.com/zephyrproject-rtos/zephyr)
- 200+ board support
- Bluetooth, WiFi, LoRa support
- Security features

### 3. RIOT

IoT အတွက် friendly OS ဖြစ်သည်။

- [GitHub: RIOT](https://github.com/RIOT-OS/RIOT)
- C/C++ support
- IPv6, 6LoWPAN, MQTT support
- Low memory footprint

### 4. Contiki

IoT အတွက် open-source OS ဖြစ်သည်။

- [GitHub: Contiki](https://github.com/contiki-os/contiki)
- IPv6, RPL, CoAP support
- Low power operation
- Simulation support

### 5. RT-Thread

တရုတ်မှ open-source RTOS ဖြစ်သည်။

- [GitHub: RT-Thread](https://github.com/RT-Thread/rt-thread)
- Chinese community
- Rich component ecosystem
- IoT software platform

### 6. Apache Mynewt

Tiny embedded devices အတွက် OS ဖြစ်သည်။

- [GitHub: Mynewt](https://github.com/apache/mynewt-core)
- BLE 5.0 support
- Sensor framework
- OTA upgrade

### 7. NuttX

POSIX-compliant RTOS ဖြစ်သည်။

- 8-bit to 32-bit support
- POSIX and ANSI standards
- Scalable

### 8. Tock OS

Cortex-M based platforms အတွက် OS ဖြစ်သည်။

- [GitHub: Tock OS](https://github.com/helena-project/tock)
- Concurrent applications
- Memory protection
- Low power

---

## Microkernel RTOS များ

### 9. seL4 Microkernel

End-to-end verified kernel ဖြစ်သည်။

- [GitHub: seL4](https://github.com/seL4/seL4)
- Formal verification
- Security enforcement
- Performance

### 10. f9-kernel

ARM Cortex-M cores အတွက် secure microkernel ဖြစ်သည်။

- [GitHub: f9-kernel](https://github.com/f9micro/f9-kernel)
- L4-inspired
- Security focused

### 11. pikoRT

ARM Cortex-M chips အတွက် tiny Linux-like RTOS ဖြစ်သည်။

- [GitHub: pikoRT](https://github.com/Piko-RT/pikoRT)

---

## RTOS Task Management

### Task Priorities

```
Priority 5 (Highest) ──── Emergency Stop
Priority 4             ──── Safety Monitor
Priority 3             ──── Sensor Reading
Priority 2             ──── Communication
Priority 1             ──── Data Logging
Priority 0 (Lowest)   ──── LED Blink
```

### Task States

```
┌─────────┐   Ready    ┌─────────┐
│ Created │──────────▶│  Ready  │
└─────────┘           └────┬────┘
                           │ Schedule
                      ┌────▼────┐
                      │ Running │
                      └────┬────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
         ┌────▼────┐  ┌───▼───┐  ┌────▼────┐
         │ Blocked │  │ Ready │  │ Deleted │
         └─────────┘  └───────┘  └─────────┘
```

---

## RTOS Development Example (FreeRTOS)

```c
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"

void sensor_task(void *pvParameter) {
    while (1) {
        // Read sensor
        float temp = read_temperature();
        // Publish via MQTT
        mqtt_publish("sensors/temp", temp);
        // Wait 5 seconds
        vTaskDelay(pdMS_TO_TICKS(5000));
    }
}

void control_task(void *pvParameter) {
    while (1) {
        // Check threshold
        if (current_temp > THRESHOLD) {
            gpio_set_level(RELAY_PIN, 1);  // Fan ON
        } else {
            gpio_set_level(RELAY_PIN, 0);  // Fan OFF
        }
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

void app_main() {
    xTaskCreate(&sensor_task, "sensor_task", 2048, NULL, 5, NULL);
    xTaskCreate(&control_task, "control_task", 2048, NULL, 6, NULL);
}
```

---

## RTOS ရွေးချယ်မှု လမ်းညွှန်

| Requirement | အကြံပြု RTOS | အကြောင်းပြချက် |
|-------------|--------------|-----------------|
| AWS IoT | FreeRTOS | Native AWS integration |
| BLE IoT | Zephyr | Excellent BLE stack |
| Low power | Contiki | Power optimized |
| Chinese ecosystem | RT-Thread | Chinese community |
| Security critical | seL4 | Formal verification |
| Small footprint | RIOT | Minimal resources |

---

## လေ့ကျင့်ခန်း

1. FreeRTOS project ကို ESP32 တွင် setup လုပ်ပါ
2. Task ၂ ခုဖြင့် sensor reading နှင့် communication ကို parallel လုပ်ပါ
3. Zephyr RTOS ကို install လုပ်ပြီး basic application ရေးပါ

---

**နောက်အခန်း:** [IoT Protocol Stack အဆင့်မြင့် အသုံးပြုခြင်း](./03-advanced-protocols.md)
