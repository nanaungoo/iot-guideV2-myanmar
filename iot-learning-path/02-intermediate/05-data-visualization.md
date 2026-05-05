# 📊 အခန်း (၅) - Data Visualization နှင့် Monitoring

## IoT Data Visualization ဆိုတာ ဘာလဲ

IoT device များမှ ကောက်ယူထားသော ဒေတာများကို **chart, graph, dashboard** များဖြင့် မြင်သာထင်သာ ပြသခြင်းဖြစ်သည်။

---

## Visualization Tools

### 1. Grafana

Open-source data visualization နှင့် monitoring platform ဖြစ်သည်။

**Installation (Docker):**
```bash
docker run -d -p 3000:3000 --name grafana grafana/grafana
```

**Supported Data Sources:**
- InfluxDB
- Prometheus
- MySQL/PostgreSQL
- Elasticsearch
- MQTT (via plugin)

### 2. Node-RED Dashboard

Node-RED တွင် built-in dashboard UI ပါဝင်သည်။

```
MQTT In → Function → Dashboard Gauge
              ↓
         Dashboard Chart
```

### 3. KERBEROS.IO

IoT အတွက် web-based GUI ဖြစ်သည်။

- [GitHub: KERBEROS.IO](https://github.com/kerberos-io/web)

---

## Time-Series Database

### InfluxDB

IoT sensor data အတွက် အကောင်းဆုံး time-series database ဖြစ်သည်။

**Installation:**
```bash
docker run -d -p 8086:8086 \
    -v influxdb:/var/lib/influxdb \
    influxdb:latest
```

**Data Write (Python):**
```python
from influxdb_client import InfluxDBClient, Point
from influxdb_client.client.write_api import SYNCHRONOUS

client = InfluxDBClient(url="http://localhost:8086", token="my-token", org="my-org")
write_api = client.write_api(write_options=SYNCHRONOUS)

point = Point("temperature") \
    .tag("location", "living_room") \
    .field("value", 25.5) \
    .time(datetime.utcnow())

write_api.write(bucket="iot", record=point)
```

### HStreamDB

IoT data storage နှင့် real-time processing အတွက် streaming database ဖြစ်သည်။

- [GitHub: HStreamDB](https://github.com/hstreamdb/hstream)

---

## Dashboard Design

### Effective IoT Dashboard ဖန်တီးခြင်း

1. **Key Metrics** - အရေးကြီးသော ကိန်းဂဏန်းများကို ပထမ ပြပါ
2. **Real-time Updates** - အချိန်နှင့်တပြေးညီ update ဖြစ်ပါ
3. **Alerts** - သတ်မှတ်ထားသော တန်ဖိုးထက် ကျော်လွန်ပါက alert ပြပါ
4. **Historical Data** - ယခင်ဒေတာများကိုလည်း ကြည့်ရှုနိုင်ပါ

### Dashboard Widget များ

| Widget | အသုံးပြုပုံ |
|--------|------------|
| **Gauge** | လက်ရှိတန်ဖိုး ပြခြင်း |
| **Chart** | ဒေတာ trend ပြခြင်း |
| **Map** | Device တည်နေရာ ပြခြင်း |
| **Table** | ဒေတာ ဇယား ပြခြင်း |
| **Alert** | Warning/Error ပြခြင်း |

---

## Real-time Data Processing

### Stream Processing

**SensorBee** သည် IoT အတွက် lightweight stream processing engine ဖြစ်သည်။

- [GitHub: SensorBee](https://github.com/sensorbee/sensorbee)

### Data Pipeline

```
Sensor → MQTT → Stream Processor → Database → Dashboard
                                      ↓
                                  Alert System
```

---

## လေ့ကျင့်ခန်း

1. InfluxDB နှင့် Grafana ကို Docker ဖြင့် install လုပ်ပါ
2. ESP32 မှ sensor data ကို InfluxDB တွင် သိမ်းပါ
3. Grafana တွင် temperature dashboard ဖန်တီးပါ

---

**နောက်အခန်း:** [Advanced Level - Edge Computing](../../03-advanced/01-edge-computing.md)
