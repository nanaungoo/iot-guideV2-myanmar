# ⚡ အခန်း (၁) - Edge Computing နှင့် Fog Computing

## Edge Computing ဆိုတာ ဘာလဲ

**Edge Computing** သည် data processing ကို cloud မဟုတ်ဘဲ data source နီးရာ (edge) တွင် လုပ်ဆောင်ခြင်းဖြစ်သည်။

---

## Cloud vs Edge vs Fog Computing

```
┌─────────────────────────────────────────────────┐
│                   Cloud                         │
│          (Centralized Processing)               │
│     AWS, Azure, Google Cloud                    │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────┐
│                Fog Layer                         │
│          (Local Network Processing)             │
│     Gateway, Local Server                       │
└─────────────────────┬───────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────┐
│                Edge Layer                        │
│          (Device-level Processing)              │
│     Sensors, Microcontrollers, Gateways         │
└─────────────────────────────────────────────────┘
```

| Feature | Cloud | Fog | Edge |
|---------|-------|-----|------|
| Latency | High | Medium | Low |
| Bandwidth | High | Medium | Low |
| Processing | Centralized | Distributed | Local |
| Cost | Variable | Medium | Low |
| Reliability | Internet dependent | Local network | Device dependent |

---

## Edge Computing Benefits

1. **Low Latency** - Real-time processing
2. **Bandwidth Saving** - Raw data ကို edge တွင် filter လုပ်
3. **Privacy** - Sensitive data ကို local တွင် ထားရှိ
4. **Reliability** - Internet မရှိလည်း အလုပ်လုပ်

---

## IoT Edge Platforms

### 1. Azure IoT Edge

Cloud intelligence ကို edge device တွင် run ခြင်း

- [GitHub: Azure IoT Edge](https://github.com/Azure/iot-edge)
- Docker container support
- ML model deployment
- Offline capability

### 2. Liota

IoT gateway အတွက် open-source edge framework ဖြစ်သည်။

- [GitHub: Liota](https://github.com/vmware/liota)
- Device-to-cloud communication
- Edge analytics

### 3. macchina.io

Embedded IoT application အတွက် toolkit ဖြစ်သည်။

- [GitHub: macchina.io](https://github.com/macchina-io/macchina.io)

---

## Edge Architecture Patterns

### Pattern 1: Simple Edge Gateway

```
Sensors → Edge Gateway → Cloud
              ↓
        Local Processing
        Data Filtering
        Alert Generation
```

### Pattern 2: AI at the Edge

```
Camera → Edge Device (with ML Model) → Cloud
              ↓
        Object Detection
        Anomaly Detection
        Local Decision
```

### Pattern 3: Multi-tier Edge

```
Sensors → Fog Nodes → Edge Aggregator → Cloud
              ↓
        Regional Processing
        Data Aggregation
        Policy Enforcement
```

---

## Edge Computing Use Cases

| Use Case | Requirement | Solution |
|----------|-------------|----------|
| Autonomous Vehicle | < 10ms latency | Edge AI |
| Industrial Monitoring | Real-time alert | Edge Analytics |
| Video Surveillance | Bandwidth saving | Edge ML |
| Smart Grid | Reliability | Fog Computing |

---

## Edge AI Framework များ

### TensorFlow Lite for Microcontrollers

ML model ကို microcontroller တွင် run ခြင်း

```python
# Model loading
import tflite_runtime.interpreter as tflite

interpreter = tflite.Interpreter(model_path="model.tflite")
interpreter.allocate_tensors()

# Inference
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

interpreter.set_tensor(input_details[0]['index'], input_data)
interpreter.invoke()
output = interpreter.get_tensor(output_details[0]['index'])
```

### Edge ML Applications

- **Anomaly Detection** - Sensor data တွင် ပုံမှန်မဟုတ်သော pattern ရှာဖွေခြင်း
- **Object Detection** - Camera image တွင် object ရှာဖွေခြင်း
- **Predictive Maintenance** - စက်ကိရိယာ ချို့ယွင်းမှု ကြိုတင်ခန့်မှန်းခြင်း

---

## GlowBarn - Edge Anomaly Detection

Rust-based multi-sensor anomaly detection system ဖြစ်သည်။

- EMF, temperature, barometric, humidity, UV sensor support
- Real-time WebSocket streaming
- [GitHub: GlowBarn](https://github.com/bad-antics/glowbarn-rs)

---

## လေ့ကျင့်ခန်း

1. Raspberry Pi ကို edge gateway အဖြစ် configure လုပ်ပါ
2. Local MQTT broker တွင် data filter လုပ်ပြီး cloud သို့ summary ပို့ပါ
3. TensorFlow Lite model ကို Raspberry Pi တွင် run ပါ

---

**နောက်အခန်း:** [RTOS (Real-Time Operating System) များ](./02-rtos.md)
