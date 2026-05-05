# 🔒 အခန်း (၄) - IoT Security အခြေခံများ

## IoT Security ဘာကြောင့် အရေးကြီးလဲ

IoT device များသည် အများအားဖြင့် resource-constrained ဖြစ်ပြီး security အားနည်းတတ်သည်။ Attack surface ကျယ်ပြန့်သောကြောင့် security သည် အလွန် အရေးကြီးသည်။

---

## IoT Threat Landscape

### Common Attack Vectors

| Attack | ရှင်းလင်းချက် | ကာကွယ်ခြင်း |
|--------|--------------|--------------|
| **Default Credentials** | Factory password အသုံးပြုခြင်း | Password ပြောင်း |
| **Firmware Exploits** | Firmware vulnerability အသုံးချခြင်း | Regular update |
| **Man-in-the-Middle** | Communication ကြား ဖမ်းယူခြင်း | TLS/SSL |
| **DDoS** | Service ကို overload လုပ်ခြင်း | Rate limiting |
| **Physical Tampering** | Device ကို ရုပ်ပိုင်းဆိုင်ရာ ပြင်ဆင်ခြင်း | Secure enclosure |

### Security Tools

- **IoTSeeker** - IoT device default credential scanner
- [GitHub: IoTSeeker](https://github.com/rapid7/IoTSeeker)

- **HookProbe** - Edge-first autonomous SOC and AI-native IDS for IoT
- [GitHub: HookProbe](https://github.com/hookprobe/hookprobe)

- **nShield** - Anti-DDoS solution for IoT devices
- [GitHub: nShield](https://github.com/fnzv/nShield)

---

## Security Best Practices

### 1. Authentication

```cpp
// ❌ မကောင်း - Default password
const char* password = "admin";

// ✅ ကောင်း - Strong password + certificate
const char* cert = "device_cert.pem";
const char* key = "device_key.pem";
```

### 2. Encryption (TLS/SSL)

MQTT over TLS:
```conf
listener 8883
certfile /certs/server.crt
keyfile /certs/server.key
cafile /certs/ca.crt
```

### 3. Secure Boot

**MCUBoot** သည် 32-bit MCUs အတွက် secure bootloader ဖြစ်သည်။

- [GitHub: MCUBoot](https://github.com/runtimeco/mcuboot)

### 4. Firmware Update (OTA)

Over-the-Air update ဖြင့် firmware ကို secure ဖြစ်စွာ update လုပ်ခြင်း

### 5. Network Security

- **Firewall** - Unnecessary port များ ပိတ်ခြင်း
- **VPN** - Remote access အတွက်
- **Network Segmentation** - IoT network ကို သီးခြားထားခြင်း

---

## Cryptography for IoT

### Lightweight Crypto Libraries

| Library | Feature | Use Case |
|---------|---------|----------|
| **trezor-crypto** | Optimized crypto algorithms | Embedded devices |
| **krypton** | Embedded TLS/DTLS | IoT TLS |
| **matrixssl** | Small footprint SSL/TLS | Embedded SSL |
| **XiPKI** | PKI infrastructure | Certificate management |

- [GitHub: trezor-crypto](https://github.com/trezor/trezor-crypto)
- [GitHub: krypton](https://github.com/cesanta/krypton)
- [GitHub: matrixssl](https://github.com/matrixssl/matrixssl)
- [GitHub: XiPKI](https://github.com/xipki/xipki)

### Access Control

**Ladon** library ဖြင့် access control policies သတ်မှတ်ခြင်း

- [GitHub: Ladon](https://github.com/ory-am/ladon)

---

## Security Checklist

- [ ] Default password ပြောင်းပြီးပြီ
- [ ] TLS/SSL encryption အသုံးပြုထားပြီ
- [ ] Firmware update mechanism ရှိပြီ
- [ ] Network segmentation လုပ်ထားပြီ
- [ ] Access control သတ်မှတ်ထားပြီ
- [ ] Logging နှင့် monitoring ရှိပြီ
- [ ] Physical security စီမံထားပြီ

---

## လေ့ကျင့်ခန်း

1. MQTT broker တွင် TLS/SSL configure လုပ်ပါ
2. IoTSeeker tool ဖြင့် network scan လုပ်ပါ
3. Security checklist အတိုင်း သင့် project ကို audit လုပ်ပါ

---

**နောက်အခန်း:** [Data Visualization နှင့် Monitoring](./05-data-visualization.md)
