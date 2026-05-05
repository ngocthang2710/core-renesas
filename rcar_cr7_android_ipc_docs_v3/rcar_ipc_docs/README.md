# R-Car H3: CR7 ↔ Android IPC — Tài liệu kỹ thuật

## Cấu trúc tài liệu

```
rcar_ipc_docs/
├── README.md                               ← File này
├── 01_overview/
│   └── README.md                           ← Kiến trúc tổng thể + bảng so sánh
├── 02_mfis/
│   └── MFIS_IPC.md                         ← MFIS: hardware signaling, source, log
├── 03_shared_memory/
│   └── SharedMemory_IPC.md                 ← Shared SRAM: ring buffer, DTS, driver
├── 04_someip/
│   └── SOMEIP_IPC.md                       ← SOME/IP: vsomeip, CR7 server, log
├── 05_uart/
│   └── UART_Debug_IPC.md                   ← SCIF UART: CR7 debug console
├── 06_remoteproc/
│   └── Remoteproc_RPMsg.md                 ← CR7 boot lifecycle, RPMsg transport
├── 07_android_integration/
│   └── Android_Full_Integration.md         ← Full flow, source map, debug checklist
├── 08_flash_mode/
│   └── Flash_Mode_Deep_Dive.md             ← Flash mode: SCIF/Fastboot/CR7 OTA/JTAG
└── 09_memory_map_and_partitioning/
    └── Memory_Map_Partitioning.md          ← File→địa chỉ, GPT, NOR AND-write, thứ tự flash
```

## Đọc theo thứ tự

| Bước | File | Nội dung |
|------|------|----------|
| 1 | `01_overview/README.md` | Kiến trúc tổng thể, chọn giao thức |
| 2 | `06_remoteproc/Remoteproc_RPMsg.md` | Boot CR7 trước — prerequisite của tất cả |
| 3 | `02_mfis/MFIS_IPC.md` | Hardware IPC cơ bản nhất |
| 4 | `03_shared_memory/SharedMemory_IPC.md` | Data plane đi kèm MFIS |
| 5 | `04_someip/SOMEIP_IPC.md` | Application-level service calls |
| 6 | `05_uart/UART_Debug_IPC.md` | Debug khi các cơ chế trên chưa hoạt động |
| 7 | `07_android_integration/Android_Full_Integration.md` | Ghép tất cả, debug checklist |
| 8 | `08_flash_mode/Flash_Mode_Deep_Dive.md` | Flash mode: xóa/ghi/bản chất lệnh 4 cấp độ |
| 9 | `09_memory_map_and_partitioning/Memory_Map_Partitioning.md` | File→địa chỉ, GPT layout, hậu quả không erase |

## Chip target

- **Renesas R-Car H3** (R8A7795, R8A7796)
- Android AOSP 11–14 trên CA57/CA53
- FreeRTOS hoặc Bare-metal trên CR7

## Tác giả

Tài liệu được tổng hợp cho Android Automotive Audio PIC.
