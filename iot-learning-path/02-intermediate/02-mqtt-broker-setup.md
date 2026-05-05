# 🔌 အခန်း (၂) - MQTT Broker တည်ဆောက်ခြင်း

## MQTT Broker ဆိုတာ ဘာလဲ

**MQTT Broker** သည် publisher နှင့် subscriber ကြား message ပို့ဆောင်ပေးသော server ဖြစ်သည်။

---

## Mosquitto MQTT Broker

### Installation (Docker)

```bash
docker run -d -p 1883:1883 -p 9001:9001 \
    --name mosquitto \
    eclipse-mosquitto:latest
```

### Configuration (mosquitto.conf)

```conf
# Listener
listener 1883
listener 9001
protocol websockets

# Security
allow_anonymous false
password_file /mosquitto/config/passwd

# Persistence
persistence true
persistence_location /mosquitto/data/

# Logging
log_dest stdout
log_type all
```

### Authentication Setup

```bash
# Password file ဖန်တီး
docker exec -it mosquitto mosquitto_passwd -c /mosquitto/config/passwd username

# User ထပ်ထည့်
docker exec -it mosquitto mosquitto_passwd -b /mosquitto/config/passwd user2 password2
```

---

## MQTT Client Tools

### MQTTX

Cross-platform MQTT desktop client ဖြစ်သည်။

- [GitHub: MQTTX](https://github.com/emqx/MQTTX)
- macOS, Linux, Windows support
- MQTT/MQTTS connection support

### mosquitto_sub / mosquitto_pub

Command-line MQTT client tools များဖြစ်သည်။

```bash
# Subscribe
mosquitto_sub -h localhost -t "sensors/#" -u user -P password

# Publish
mosquitto_pub -h localhost -t "sensors/temp" -m '{"value": 25}' -u user -P password
```

---

## HiveMQ MQTT Broker

Open-source MQTT platform ဖြစ်သည်။

- [GitHub: HiveMQ](https://github.com/hivemq/hivemq-community-edition)
- Enterprise-grade features
- MQTT 3.1.1 and 5.0 support
- Cluster support

---

## EMQ X

High-performance MQTT broker ဖြစ်သည်။

**အဓိက feature များ:**
- 100M+ connections support
- MQTT 5.0 support
- Rule Engine
- Bridge support
- WebSocket support

---

## MQTT Best Practices

### Topic Design

```
# ကောင်းသော topic structure
{organization}/{location}/{device_type}/{device_id}/{data_type}

# ဥပမာ
acme/factory1/sensor/temp_001/temperature
acme/office/light/light_001/status
home/livingroom/climate/dht22/humidity
```

### Security Best Practices

1. **Authentication** - Username/password သို့မဟုတ် X.509 certificate
2. **Authorization** - Topic-level access control
3. **Encryption** - TLS/SSL အသုံးပြု
4. **Network** - Firewall rules, VPN

### TLS/SSL Configuration

```conf
listener 8883
certfile /mosquitto/certs/server.crt
keyfile /mosquitto/certs/server.key
cafile /mosquitto/certs/ca.crt
require_certificate true
```

---

## MQTT Bridge

Broker ၂ ခုကြား message ဖလှယ်ခြင်း

```conf
# Bridge configuration
connection remote-broker
address remote.example.com:1883
topic sensors/# both 0
remote_username bridge_user
remote_password bridge_password
```

---

## လေ့ကျင့်ခန်း

1. Docker ဖြင့် Mosquitto broker ကို install လုပ်ပါ
2. Authentication ကို configure လုပ်ပါ
3. MQTTX client ဖြင့် publish/subscribe စမ်းပါ
4. TLS/SSL certificate ဖြင့် secure connection လုပ်ပါ

---

**နောက်အခန်း:** [Home Automation System တည်ဆောက်ခြင်း](./03-home-automation.md)
