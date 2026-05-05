# 🤖 အခန်း (၄) - Machine Learning ကို IoT တွင် အသုံးချခြင်း

## ML + IoT ဆိုတာ ဘာလဲ

**Machine Learning** ကို IoT data တွင် အသုံးချခြင်းဖြင့် pattern recognition, prediction, anomaly detection များ ပြုလုပ်နိုင်သည်။

---

## ML in IoT Use Cases

### 1. Predictive Maintenance

စက်ကိရိယာ ချို့ယွင်းမှုကို ကြိုတင်ခန့်မှန်းခြင်း

```
Sensor Data (Vibration, Temperature, Current)
        │
        ▼
   ML Model (Anomaly Detection)
        │
        ▼
   Alert: "Machine needs maintenance in 3 days"
```

### 2. Anomaly Detection

ပုံမှန်မဟုတ်သော pattern များကို ရှာဖွေခြင်း

```python
from sklearn.ensemble import IsolationForest

# Training data
X_train = sensor_data[['temperature', 'humidity', 'vibration']]

# Model training
model = IsolationForest(contamination=0.1)
model.fit(X_train)

# Anomaly detection
predictions = model.predict(X_new)
# -1 = anomaly, 1 = normal
```

### 3. Pattern Recognition

IoT data တွင် pattern များ ရှာဖွေခြင်း

### 4. Time Series Forecasting

Sensor data ကို ကြိုတင်ခန့်မှန်းခြင်း

```python
from prophet import Prophet

df = pd.DataFrame({'ds': timestamps, 'y': temperature_values})
model = Prophet()
model.fit(df)

future = model.make_future_dataframe(periods=24, freq='H')
forecast = model.predict(future)
```

---

## Edge ML Frameworks

### 1. TensorFlow Lite

ML model ကို edge device တွင် run ခြင်း

**Model Conversion:**
```python
import tensorflow as tf

# Convert to TFLite
converter = tf.lite.TFLiteConverter.from_saved_model("model")
tflite_model = converter.convert()

# Save
with open("model.tflite", "wb") as f:
    f.write(tflite_model)
```

**Inference on Edge:**
```python
import tflite_runtime.interpreter as tflite

interpreter = tflite.Interpreter(model_path="model.tflite")
interpreter.allocate_tensors()

input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

interpreter.set_tensor(input_details[0]['index'], input_data)
interpreter.invoke()
output = interpreter.get_tensor(output_details[0]['index'])
```

### 2. ONNX Runtime

Cross-platform ML inference engine ဖြစ်သည်။

### 3. Edge Impulse

IoT အတွက် ML development platform ဖြစ်သည်။

---

## ML Pipeline for IoT

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Sensor  │───▶│  Data    │───▶│  Model   │───▶│ Inference│
│  Data    │    │Collection│    │Training  │    │  (Edge)  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                     │               │               │
                 Preprocessing   Validation      Action
                     │               │               │
                  Cleaning        Testing        Alert/Control
                  Feature Eng    Evaluation
```

---

## Practical Example: Smart Agriculture

### System Design

```
Soil Sensors ──┐
               ├──▶ Edge Device ──▶ Cloud ──▶ Dashboard
Weather Station┘       │
                  ML Model
                  (Crop Yield Prediction)
```

### Data Features

| Feature | Sensor | Description |
|---------|--------|-------------|
| Soil Moisture | Capacitive sensor | မြေစိုထိုင်းဆ |
| Temperature | DHT22 | အပူချိန် |
| Humidity | DHT22 | လေထုစိုထိုင်းဆ |
| Light | BH1750 | အလင်းရောင် |
| Rainfall | Rain gauge | မိုးရွာသွန်းမှု |

### ML Model (Crop Recommendation)

```python
from sklearn.ensemble import RandomForestClassifier
import joblib

# Features: N, P, K, temperature, humidity, pH, rainfall
X = df[['N', 'P', 'K', 'temperature', 'humidity', 'ph', 'rainfall']]
y = df['crop']

model = RandomForestClassifier(n_estimators=100)
model.fit(X_train, y_train)

# Save for edge deployment
joblib.dump(model, 'crop_model.pkl')
```

---

## ML Model Optimization for Edge

### Quantization

Model size ကို လျှော့ချခြင်း

```python
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.target_spec.supported_types = [tf.float16]
```

### Pruning

Unnecessary weights များကို ဖယ်ရှားခြင်း

### Knowledge Distillation

Large model မှ small model သို့ သင်ပေးခြင်း

---

## IoT + AI Platforms

| Platform | Feature | Use Case |
|----------|---------|----------|
| AWS IoT Greengrass | Edge ML | AWS ecosystem |
| Azure IoT Edge | Edge ML | Azure ecosystem |
| Google Cloud IoT | Cloud ML | Google ecosystem |
| Edge Impulse | Edge ML | Standalone |

---

## လေ့ကျင့်ခန်း

1. Sensor data ဖြင့် anomaly detection model ကို train လုပ်ပါ
2. TensorFlow Lite model ကို ESP32 သို့ deploy လုပ်ပါ
3. Predictive maintenance system တစ်ခု design လုပ်ပါ

---

**နောက်အခန်း:** [Large-Scale IoT Architecture Design](./05-architecture-design.md)
