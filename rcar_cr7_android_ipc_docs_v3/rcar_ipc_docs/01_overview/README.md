# R-Car H3: Cơ chế giao tiếp CR7 ↔ Android — Tổng quan

## 1. Kiến trúc tổng thể

Trên chip **Renesas R-Car H3 (R8A779x)**, có hai nhóm lõi xử lý chính:

| Lõi | Vai trò | OS |
|-----|---------|-----|
| Cortex-A57 / A53 (CA) | IVI chính, multimedia | Linux + Android AOSP |
| Cortex-R7 (CR7) | Safety, real-time | RTOS (FreeRTOS / AutoSAR) hoặc Bare-metal |

Hai nhóm lõi **không chạy chung OS** — chúng cần các cơ chế IPC (Inter-Processor Communication) để trao đổi lệnh, dữ liệu, và trạng thái.

---

## 2. Mô hình phân tầng IPC

```
┌──────────────────────────────────────────────────────────────────┐
│                        ANDROID SIDE (CA57)                       │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────┐   │
│  │  Java App   │  │ CarService   │  │  VehicleHAL / AudioHAL│   │
│  │ (Framework) │  │ (AIDL/HIDL)  │  │  (Native C++ daemon)  │   │
│  └──────┬──────┘  └──────┬───────┘  └────────────┬──────────┘   │
│         └────────────────┴───────────────────────┘              │
│                          │ Binder IPC (trong Android)            │
│         ┌────────────────▼───────────────────────┐              │
│         │         Native Daemon / JNI Layer       │              │
│         │   (vsomeip / rpmsg / mfis_client.so)    │              │
│         └────────────────┬───────────────────────┘              │
│                          │                                       │
│         ┌────────────────▼───────────────────────┐              │
│         │           Linux Kernel Driver           │              │
│         │  (rcar-mfis.ko / rpmsg.ko / scif.ko)    │              │
│         └────────────────┬───────────────────────┘              │
└──────────────────────────┼───────────────────────────────────────┘
                           │ Hardware IPC Bus
┌──────────────────────────┼───────────────────────────────────────┐
│         ┌────────────────▼───────────────────────┐              │
│         │         CR7 HAL / Driver Layer          │              │
│         │   (MFIS ISR / shared mem handler)       │              │
│         └────────────────┬───────────────────────┘              │
│                          │                                       │
│         ┌────────────────▼───────────────────────┐              │
│         │       CR7 Application (RTOS Task)       │              │
│         │   (Safety monitor / Audio mixer / CAN)  │              │
│         └────────────────────────────────────────┘              │
│                     CR7 SIDE (FreeRTOS)                          │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Các giao thức IPC theo từng tầng

| Tầng | Giao thức | Mục đích | Latency | Bandwidth |
|------|-----------|----------|---------|-----------|
| **Hardware Signaling** | MFIS (Message FIFO) | Gửi lệnh nhỏ, trigger interrupt | < 1 µs | 32-bit/msg |
| **Data Transfer** | Shared SRAM/DRAM | Truyền PCM buffer, CAN frame lớn | 1–5 µs | MB/s |
| **Transport** | RPMsg (virtio) | Abstraction IPC qua remoteproc | ~10 µs | Medium |
| **Application** | SOME/IP over UDP | Service-oriented API giữa ECU | 1–10 ms | Medium |
| **Debug/Fallback** | SCIF UART | Log, console, debug IPC | ~ms | Very low |
| **Boot/Lifecycle** | Remoteproc | Load firmware CR7, start/stop | N/A | N/A |

---

## 4. Mối quan hệ giữa các giao thức

```
Remoteproc          → Quản lý vòng đời firmware CR7 (load, boot, crash)
    └── RPMsg       → Transport layer trừu tượng trên shared mem
         └── SOME/IP    → Application protocol (service discovery, RPC)

MFIS                → Hardware interrupt signaling (low-level trigger)
    └── Shared Mem  → Data plane (payload thực tế đi kèm MFIS signal)

SCIF UART           → Debug/log (independent, không phụ thuộc các cơ chế trên)
```

---

## 5. File source liên quan (tổng quan)

```
Linux Kernel (Android BSP Renesas):
  drivers/soc/renesas/rcar-mfis.c          ← MFIS driver
  drivers/remoteproc/rcar_rproc.c          ← Remoteproc driver cho CR7
  drivers/rpmsg/virtio_rpmsg_bus.c         ← RPMsg bus
  drivers/tty/serial/sh-sci.c              ← SCIF UART driver

Android HAL / Services:
  vendor/renesas/hal/vehicle/              ← VehicleHAL (SOME/IP client)
  vendor/renesas/hal/audio/               ← AudioHAL
  vendor/renesas/services/mfis_service/   ← MFIS userspace daemon

CR7 Firmware (FreeRTOS):
  r7fw/src/ipc/mfis_handler.c             ← MFIS ISR trên CR7
  r7fw/src/ipc/shared_mem.c               ← Shared memory manager
  r7fw/src/someip/someip_server.c         ← SOME/IP server
```

---

## 6. Chọn giao thức theo use case

| Use case | Giao thức khuyến nghị |
|----------|----------------------|
| Android bật/tắt chức năng CR7 | MFIS command |
| Android nhận PCM audio từ CR7 | Shared Memory + MFIS notify |
| CarService query vehicle signal | SOME/IP |
| Debug CR7 firmware từ adb | SCIF UART |
| Load firmware CR7 khi boot | Remoteproc |
| CR7 báo lỗi safety lên Android | MFIS + Shared Memory |

---

> Xem chi tiết từng giao thức trong các file `.md` tương ứng trong thư mục con.
