# Android Integration — Toàn bộ flow CR7 ↔ Android

## 1. Tổng quan tích hợp

Tài liệu này mô tả cách tất cả các cơ chế IPC được kết hợp với nhau
trong một hệ thống Android Automotive thực tế trên R-Car H3.

---

## 2. Boot sequence hoàn chỉnh

```
Power ON
   │
   ▼
[1] ATF (ARM Trusted Firmware) — EL3
   │  - Khởi tạo DRAM, bảo mật
   │
   ▼
[2] U-Boot (CA57) — EL2
   │  - Load Android kernel + ramdisk
   │  - Setup device tree
   │
   ▼ (song song)
[3a] Android Boot (CA57)              [3b] CR7 còn trong reset
   │  kernel init
   │  drivers probe:
   │    - rcar-mfis.ko       ✓
   │    - rcar-cr7-rproc.ko  ✓
   │    - sh-sci (UART)      ✓
   │
   ▼
[4] Android userspace starts
   │  - init.rc executes
   │  - vendor services start
   │
   ▼
[5] CR7Manager service boots CR7:
   │  write "cr7_firmware.elf" → /sys/class/remoteproc/remoteproc0/firmware
   │  write "start" → /sys/class/remoteproc/remoteproc0/state
   │
   ▼
[6] Remoteproc loads ELF, releases CR7 reset
   │
   ▼
[7] CR7 executes:
   │  SharedMem_Init()     → set cr7_ready=1 in SRAM
   │  MFIS_Init()          → enable MFIS interrupts
   │  AudioService_Init()  → SOME/IP offer service
   │  UART_Print("CR7 ready")
   │
   ▼
[8] Linux detects cr7_ready=1:
   │  setup virtio rings (RPMsg)
   │  notify Android: vendor.cr7.ready=1
   │
   ▼
[9] vsomeip daemon starts:
   │  - Service discovery finds CR7 AudioControl service
   │  - Subscribes to events
   │
   ▼
[10] System fully operational — IPC layers active
```

---

## 3. Luồng dữ liệu Audio: Android → CR7 → Speaker

```
User tăng volume trong Android

Android App (Settings)
    │ Intent / ContentResolver
    ▼
AudioManager.setStreamVolume()
    │ Binder
    ▼
AudioService (system_server)
    │ Binder
    ▼
AudioPolicyService (native)
    │ AIDL → AudioHAL
    ▼
Audio HAL implementation
    │ calls setVolume() AIDL method
    ▼
AudioHAL Native (C++)
    │ mfis_send_command(CMD_SET_VOLUME, vol)    ← MFIS path (fast)
    │   hoặc
    │ someip_client->setVolume(vol)             ← SOME/IP path (service)
    │
    ▼ [MFIS interrupt crosses to CR7]
    ▼
CR7 MFIS_CA_IRQHandler()
    │ AudioMixer_SetVolume(vol)
    │ HW register write → I2S DAC volume
    │ MFIS reply ACK → CA
    ▼
Speaker volume updated
```

---

## 4. Luồng ngược: CR7 → Android (Error / Event)

```
CR7 phát hiện lỗi audio hardware

CR7 FreeRTOS task
    │ detect: DAC I2C unresponsive
    │
    ▼
SharedMem_SendError(ERROR_DAC_FAIL)     ← ghi vào shared mem ring
MFIS_TriggerCA()                        ← báo CA có message mới
    │
    ▼ [MFIS interrupt CA side]
    ▼
Linux mfis_isr()
    │ wake_up(wq)
    │
    ▼
rcar_shm_read_cr7_msg()
    │ type = IPC_MSG_ERROR
    │ payload = ERROR_DAC_FAIL
    │
    ▼
HAL daemon reads from /dev/mfis
    │ ALOGE("CR7 reported DAC failure")
    │
    ▼
AudioHAL returns error to AudioFlinger
    │
    ▼
AudioFlinger notifies AudioService
    │
    ▼
Android plays error tone / shows notification
```

---

## 5. Source file map tổng thể

```
ANDROID BSP (vendor/renesas/):
├── hal/
│   ├── audio/
│   │   ├── AudioHAL.cpp               ← AIDL Audio HAL entry point
│   │   ├── mfis_client.cpp            ← MFIS userspace wrapper
│   │   └── someip_audio_client.cpp    ← SOME/IP AudioControl client
│   ├── vehicle/
│   │   ├── VehicleHalImpl.cpp         ← SOME/IP → VehicleHAL bridge
│   │   └── someip_vehicle_client.cpp
│   └── ipc/
│       ├── mfis_client.h / .cpp       ← MFIS low-level send/recv
│       └── shm_client.h / .cpp        ← Shared memory ring buffer
├── services/
│   └── cr7_manager/
│       ├── CR7Manager.java            ← Boot/lifecycle CR7
│       └── cr7_manager.rc
├── sepolicy/
│   └── vendor/
│       ├── hal_audio_default.te
│       └── file_contexts
└── etc/
    ├── vsomeip/
    │   ├── vsomeip_audio.json
    │   └── vsomeip_vehicle.json
    └── init/
        └── cr7.rc

LINUX KERNEL (drivers/):
├── soc/renesas/
│   ├── rcar-mfis.c                    ← MFIS interrupt + /dev/mfis
│   └── rcar-cr7-shm.c                 ← Shared memory IPC driver
├── remoteproc/
│   └── rcar_rproc.c                   ← CR7 lifecycle via remoteproc
├── rpmsg/
│   └── rcar_rpmsg_audio.c             ← RPMsg channel for audio
└── tty/serial/
    └── sh-sci.c                       ← SCIF UART (upstream)

DEVICE TREE (arch/arm64/boot/dts/renesas/):
├── r8a7795.dtsi                       ← SoC level: MFIS, SCIF, CPG
└── r8a7795-salvator-xs.dts            ← Board level: memory carve-out, CR7 rproc

CR7 FIRMWARE (r7fw/):
├── src/
│   ├── main.c                         ← FreeRTOS tasks setup
│   ├── ipc/
│   │   ├── mfis_handler.c             ← MFIS ISR + command dispatch
│   │   ├── shared_mem.c               ← Ring buffer manager
│   │   └── rpmsg_endpoint.c           ← Virtio RPMsg endpoint
│   ├── someip/
│   │   ├── audio_service.c            ← SOME/IP AudioControl server
│   │   └── someip_server.c            ← Generic SOME/IP stack
│   ├── audio/
│   │   └── audio_mixer.c              ← Real-time audio processing
│   └── debug/
│       └── uart_log.c                 ← SCIF UART logging
├── include/
│   └── rcar_ipc_shm.h                 ← Shared header (CA + CR7)
└── resource_table.c                   ← Remoteproc resource table
```

---

## 6. Bảng tổng hợp log theo use case

| Vấn đề | Nơi kiểm tra | Command | Dấu hiệu bình thường |
|--------|-------------|---------|----------------------|
| CR7 không boot | dmesg | `dmesg \| grep remoteproc` | `cr7 is now up` |
| MFIS không hoạt động | dmesg | `dmesg \| grep mfis` | `MFIS IPC driver ready` |
| SOME/IP không kết nối | logcat | `logcat -s vsomeip` | `OFFER(0x1001.0x0001)` |
| Shared mem không init | dmesg | `dmesg \| grep cr7-shm` | `CR7 is ready` |
| CR7 crash | dmesg | `dmesg \| grep crash` | Không có dòng này |
| Audio silent | logcat | `logcat -s AudioHAL` | `SetVolume reply ACK` |
| CR7 log debug | UART | `cat /dev/ttySC2` | `[CR7] System ready` |

---

## 7. Debug checklist khi audio không hoạt động

```bash
# Bước 1: CR7 có boot không?
adb shell cat /sys/class/remoteproc/remoteproc0/state
# Expected: "running"

# Bước 2: MFIS driver đã probe chưa?
adb shell ls /dev/mfis
# Expected: file tồn tại

# Bước 3: Shared memory handshake OK?
adb shell dmesg | grep "CR7 is ready"
# Expected: dòng này xuất hiện sau ~5s boot

# Bước 4: SOME/IP service available?
adb logcat -d -s vsomeip | grep "OFFER.*1001"
# Expected: OFFER(0x1001.0x0001) from <CR7 IP>

# Bước 5: RPMsg channel up?
adb shell ls /sys/bus/rpmsg/devices/
# Expected: virtio0.rpmsg-audio.-1.0

# Bước 6: CR7 có nhận command không?
adb shell cat /dev/ttySC2 | grep "CMD received"
# Expected: [CR7] MFIS CMD received: 0x0001
```

---

## 8. Tóm tắt mối quan hệ các tầng IPC

```
┌─────────────────────────────────────────────────────┐
│                  APPLICATION LAYER                   │
│   CarAudioService, VehicleHAL, AudioManager (Java)  │
└────────────────────────┬────────────────────────────┘
                         │ Binder (trong Android)
┌────────────────────────▼────────────────────────────┐
│                   HAL / NATIVE LAYER                 │
│   AudioHAL (AIDL C++), vsomeip daemon, CR7Manager   │
└──────┬──────────────────┬──────────────────┬────────┘
       │                  │                  │
  SOME/IP (UDP)      MFIS (/dev/mfis)   Remoteproc
  [service calls]    [fast signal]      [lifecycle]
       │                  │                  │
┌──────▼──────────────────▼──────────────────▼────────┐
│               LINUX KERNEL DRIVERS                   │
│   vsomeip sock | rcar-mfis.ko | rcar-rproc.ko        │
│                | rcar-cr7-shm.ko | rpmsg             │
└──────┬──────────────────┬──────────────────┬────────┘
       │                  │                  │
   Ethernet/IP        MFIS HW          CPG Reset
   (internal)       registers          + ELF load
       │                  │                  │
┌──────▼──────────────────▼──────────────────▼────────┐
│                  CR7 FIRMWARE (FreeRTOS)              │
│   someip_server | mfis_handler | shared_mem | uart   │
└─────────────────────────────────────────────────────┘
```
