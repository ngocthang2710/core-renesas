# SOME/IP — Service-Oriented IPC giữa CR7 và Android

## 1. Tổng quan

**SOME/IP (Scalable service-Oriented MiddlewarE over IP)** là giao thức application-level
trong automotive, dùng UDP/TCP. Trong R-Car H3:

- **CR7** chạy SOME/IP server (AutoSAR SOME/IP hoặc custom stack trên FreeRTOS + lwIP)
- **Android** chạy SOME/IP client (vsomeip library)

```
Android App
    │ Binder
VehicleHAL / CarAudioService (Java/AIDL)
    │ JNI
vsomeip C++ daemon (native service)
    │ UDP 30490 (SOME/IP)
    ▼
[Internal Ethernet Switch hoặc loopback]
    ▼
CR7 lwIP + SOME/IP server stack
    │
CAN / GPIO / Audio HW
```

SOME/IP phù hợp khi cần **service discovery** (ai cung cấp service gì), **method call** (RPC),
và **event notification** (subscribe/publish).

---

## 2. Định nghĩa Service (từ ARXML)

```
Service: AudioControl
  Service ID:   0x1001
  Instance ID:  0x0001

  Methods:
    SetVolume     method_id=0x0001  (req/resp)
    SetMute       method_id=0x0002  (req/resp)
    GetStatus     method_id=0x0003  (req/resp)

  Events:
    VolumeChanged event_id=0x8001  (notify subscribers)
    ErrorOccurred event_id=0x8002

  Eventgroups:
    AudioStatus   eventgroup_id=0x0001
      contains: VolumeChanged, ErrorOccurred
```

---

## 3. vsomeip Config (Android side)

```json
/* /vendor/etc/vsomeip/vsomeip_audio.json */
{
    "unicast": "192.168.100.1",
    "logging": {
        "level": "debug",
        "console": true
    },
    "applications": [{
        "name": "AudioHAL",
        "id": "0x1314"
    }],
    "services": [{
        "service": "0x1001",
        "instance": "0x0001",
        "unreliable": "30490"
    }],
    "routing": "AudioHAL",
    "service-discovery": {
        "enable": "true",
        "multicast": "224.0.0.1",
        "port": "30490",
        "protocol": "udp",
        "initial_delay_min": "10",
        "initial_delay_max": "100",
        "repetitions_max": "3"
    }
}
```

---

## 4. Android SOME/IP Client (vsomeip C++)

```cpp
/* vendor/renesas/hal/audio/someip_audio_client.cpp */

#include <vsomeip/vsomeip.hpp>
#include <android/log.h>
#define ALOG_TAG "SomeipAudio"

/* Service định nghĩa */
static constexpr vsomeip::service_t  SERVICE_ID   = 0x1001;
static constexpr vsomeip::instance_t INSTANCE_ID  = 0x0001;
static constexpr vsomeip::method_t   METHOD_SET_VOLUME = 0x0001;
static constexpr vsomeip::event_t    EVENT_VOLUME_CHANGED = 0x8001;
static constexpr vsomeip::eventgroup_t EG_AUDIO_STATUS = 0x0001;

class AudioSomeipClient {
public:
    AudioSomeipClient() {
        app_ = vsomeip::runtime::get()->create_application("AudioHAL");
    }

    bool init() {
        if (!app_->init()) {
            ALOGE("vsomeip app init failed");
            return false;
        }

        /* Đăng ký callback khi service sẵn sàng */
        app_->register_availability_handler(
            SERVICE_ID, INSTANCE_ID,
            [this](vsomeip::service_t s, vsomeip::instance_t i, bool available) {
                ALOGI("AudioControl service %s", available ? "AVAILABLE" : "UNAVAILABLE");
                if (available) {
                    /* Subscribe event từ CR7 */
                    app_->subscribe(SERVICE_ID, INSTANCE_ID,
                                   EG_AUDIO_STATUS, vsomeip::DEFAULT_MAJOR);
                }
            }
        );

        /* Đăng ký handler nhận event VolumeChanged từ CR7 */
        app_->register_message_handler(
            SERVICE_ID, INSTANCE_ID, EVENT_VOLUME_CHANGED,
            [this](const std::shared_ptr<vsomeip::message>& msg) {
                auto payload = msg->get_payload();
                uint8_t volume = payload->get_data()[0];
                ALOGD("VolumeChanged event from CR7: volume=%d", volume);
                onVolumeChanged(volume);
            }
        );

        /* Đăng ký handler nhận response SetVolume */
        app_->register_message_handler(
            SERVICE_ID, INSTANCE_ID, METHOD_SET_VOLUME,
            [this](const std::shared_ptr<vsomeip::message>& resp) {
                ALOGD("SetVolume response: return_code=%d",
                      (int)resp->get_return_code());
            }
        );

        app_->request_service(SERVICE_ID, INSTANCE_ID);
        return true;
    }

    /* Gọi method SetVolume trên CR7 */
    void setVolume(uint8_t volume_pct) {
        auto request = vsomeip::runtime::get()->create_request();
        request->set_service(SERVICE_ID);
        request->set_instance(INSTANCE_ID);
        request->set_method(METHOD_SET_VOLUME);

        /* Payload: 1 byte volume (0-100) */
        auto payload = vsomeip::runtime::get()->create_payload();
        std::vector<vsomeip::byte_t> data = { volume_pct };
        payload->set_data(data);
        request->set_payload(payload);

        ALOGD("Sending SetVolume(%d) to CR7 via SOME/IP", volume_pct);
        app_->send(request);
    }

    void start() {
        app_->start();  /* Blocking — chạy trong thread riêng */
    }

private:
    std::shared_ptr<vsomeip::application> app_;
    void onVolumeChanged(uint8_t vol) { /* notify Android layer */ }
};
```

---

## 5. CR7 SOME/IP Server (FreeRTOS + lwIP)

```c
/* r7fw/src/someip/audio_service.c */

#include "someip_server.h"
#include "audio_mixer.h"

#define SERVICE_AUDIO_ID       0x1001
#define INSTANCE_ID            0x0001
#define METHOD_SET_VOLUME      0x0001
#define METHOD_SET_MUTE        0x0002
#define EVENT_VOLUME_CHANGED   0x8001

/* Handler cho method SetVolume */
static void HandleSetVolume(someip_msg_t *req, someip_msg_t *resp)
{
    uint8_t volume = req->payload[0];

    /* Áp dụng volume vào audio mixer */
    int ret = AudioMixer_SetVolume(volume);

    /* Trả response */
    resp->return_code = (ret == 0) ? SOMEIP_RC_OK : SOMEIP_RC_GENERAL_ERROR;
    resp->payload_len = 0;

    SOMEIP_LOG("SetVolume(%d) → rc=%d", volume, resp->return_code);
}

/* Gửi event VolumeChanged tới tất cả subscribers (Android) */
void AudioService_NotifyVolumeChanged(uint8_t new_volume)
{
    uint8_t payload[1] = { new_volume };
    SomeIP_SendEvent(SERVICE_AUDIO_ID, INSTANCE_ID,
                     EVENT_VOLUME_CHANGED, payload, sizeof(payload));
}

/* Đăng ký service */
void AudioService_Init(void)
{
    someip_service_t svc = {
        .service_id  = SERVICE_AUDIO_ID,
        .instance_id = INSTANCE_ID,
        .methods = {
            { METHOD_SET_VOLUME, HandleSetVolume },
            { METHOD_SET_MUTE,   HandleSetMute   },
            { 0 }
        }
    };

    SomeIP_RegisterService(&svc);
    SomeIP_OfferService(SERVICE_AUDIO_ID, INSTANCE_ID);
    SOMEIP_LOG("AudioControl service offered");
}
```

---

## 6. Android VehicleHAL Integration

```cpp
/* hardware/interfaces/automotive/vehicle/2.0/default/VehicleHalImpl.cpp */

/* Ánh xạ vehicle property → SOME/IP call */
StatusCode VehicleHalImpl::set(const VehiclePropValue& propValue)
{
    if (propValue.prop == toInt(VehicleProperty::AUDIO_VOLUME)) {
        float vol = propValue.value.floatValues[0];
        uint8_t vol_pct = (uint8_t)(vol * 100.0f);

        /* Gọi SOME/IP client để forward sang CR7 */
        mSomeipClient->setVolume(vol_pct);
        return StatusCode::OK;
    }
    /* ... other properties */
}
```

---

## 7. Cấu hình Network (Android)

```bash
# Android init.rc — setup loopback hoặc internal interface cho SOME/IP
# /vendor/etc/init/vsomeip.rc

service vsomeip-daemon /vendor/bin/vsomeipd
    class hal
    user audioserver
    group net_admin inet
    oneshot

on property:sys.boot_completed=1
    # Setup IP cho internal interface (kết nối với CR7 qua switch nội bộ)
    exec -- /vendor/bin/ifconfig eth1 192.168.100.1 netmask 255.255.255.0 up
```

---

## 8. Log nhận biết SOME/IP

### vsomeip logs (logcat)
```bash
adb logcat -s vsomeip

# Service discovery:
# vsomeip: OFFER(0x1001.0x0001) from 192.168.100.2:30490 (CR7 IP)
# vsomeip: REQUEST(0x1001.0x0001) → SUBSCRIBED

# Method call:
# SomeipAudio: Sending SetVolume(75) to CR7 via SOME/IP
# SomeipAudio: SetVolume response: return_code=0

# Event:
# SomeipAudio: VolumeChanged event from CR7: volume=75
```

### Network debug
```bash
# Xem SOME/IP UDP traffic
adb shell tcpdump -i eth1 -n udp port 30490 -X

# Kiểm tra socket
adb shell cat /proc/net/udp | grep "7698"  # 0x7698 = port 30490 little-endian

# vsomeip log file (nếu có)
adb shell cat /data/vendor/log/vsomeip.log
```

### CR7 side logs (qua UART)
```
[CR7] AudioControl service offered on 192.168.100.2:30490
[CR7] SOME/IP SD: Received FindService from 192.168.100.1
[CR7] SOME/IP SD: Sending OfferService response
[CR7] SetVolume(75) → rc=0
[CR7] Sending VolumeChanged event to 1 subscriber(s)
```

---

## 9. Bảng so sánh SOME/IP vs MFIS

| Tiêu chí | SOME/IP | MFIS |
|----------|---------|------|
| Latency | 1–10 ms | < 1 µs |
| Payload | Lớn (KB) | 32-bit |
| Service discovery | Có (SD protocol) | Không |
| Pub/Sub | Có | Không |
| Standard | AUTOSAR | Renesas proprietary |
| Dùng khi | Vehicle signals, config | Real-time trigger |
