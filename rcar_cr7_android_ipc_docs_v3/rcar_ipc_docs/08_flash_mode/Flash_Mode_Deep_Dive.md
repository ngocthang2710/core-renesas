# Flash Mode — Cơ chế vào chế độ flash, xóa và ghi dữ liệu trên R-Car H3

## 1. Tổng quan: Flash mode là gì?

**Flash mode** (hay còn gọi là Download Mode / Flashing Mode) là trạng thái đặc biệt của SoC
khi nó **không chạy OS bình thường** mà thay vào đó lắng nghe lệnh từ host (PC/tool)
để ghi firmware/image mới vào bộ nhớ (eMMC, QSPI Flash, Hyper Flash, ...).

Trên R-Car H3, có nhiều cấp độ flash:

| Cấp độ | Tên | Trigger | Ghi vào đâu |
|--------|-----|---------|------------|
| **SoC Boot ROM** | SCIF Download Mode | MD pin strap | QSPI / Hyper Flash (IPL) |
| **U-Boot Fastboot** | Android Fastboot | `adb reboot bootloader` | eMMC partitions |
| **U-Boot TFTP/USB** | U-Boot Download | console command | eMMC, RAM |
| **CR7 Firmware Update** | Remote Firmware Update | Android command / SOME/IP | CR7 SRAM / Flash |

---

## 2. Cấp độ 1: SoC Boot ROM — SCIF Download Mode

### 2.1 Cơ chế vào flash mode

R-Car H3 Boot ROM đọc **MD (Mode) pins** ở power-on để quyết định boot source:

```
MD[4:0] pin strap → Boot ROM quyết định:

MD = 0b00000 → SCIF Download Mode  ← Flash mode ở cấp SoC
MD = 0b00001 → Hyper Flash boot
MD = 0b00010 → eMMC (8-bit) boot
MD = 0b00011 → QSPI Flash boot
...
```

**Phần cứng thực hiện:**
```
Trên board:
  JP1 (MODE pin header) → thay đổi vị trí jumper
  hoặc DIP switch SW1[4:0]

Ví dụ Salvator-XS board:
  SW1 = 0b00000 → vào SCIF Download Mode
  SW1 = 0b00010 → boot từ eMMC (Android bình thường)
```

**Sequence khi MD = SCIF Download:**
```
Power ON
    │
    ▼
Boot ROM (địa chỉ 0xEB100000 — ROM nội bộ)
    │  kiểm tra MD pins
    │  MD = Download Mode
    ▼
Boot ROM cấu hình SCIF0 (115200 8N1)
    │
    ▼
Boot ROM gửi character 0x55 (sync byte) lên SCIF
    │  chờ ACK từ host tool
    ▼
Host (PC) gửi flashwriter binary qua SCIF
    │
    ▼
Boot ROM load flashwriter vào SRAM (0xE6300000)
    │  verify checksum
    │  jump to flashwriter
    ▼
Flashwriter chạy trên SoC, nhận lệnh tiếp theo từ host
```

### 2.2 FlashWriter — chương trình trung gian

**FlashWriter** là chương trình nhỏ (Renesas cung cấp trong BSP) chạy hoàn toàn từ SRAM,
không cần Flash hay DRAM. Nó nhận lệnh ASCII qua SCIF để điều khiển xóa/ghi Flash.

**Source:** `tools/renesas/rcar-gen3-flashwriter/`

```c
/* tools/renesas/rcar-gen3-flashwriter/main.c (simplified) */

/* FlashWriter command loop */
void FlashWriter_Main(void)
{
    char cmd_buf[256];

    /* Gửi prompt ra SCIF */
    SCIF_Print("\r\n-- R-Car Gen3 FlashWriter --\r\n");
    SCIF_Print("Type command (XCS/XLS2/XLS3/XH/...)\r\n");
    SCIF_Print(">");

    while (1) {
        /* Nhận lệnh từ host qua SCIF */
        SCIF_ReadLine(cmd_buf, sizeof(cmd_buf));

        if (strncmp(cmd_buf, "XCS", 3) == 0) {
            /* Xóa toàn bộ Flash */
            Cmd_EraseAll();
        }
        else if (strncmp(cmd_buf, "XLS2", 4) == 0) {
            /* Write image lên Hyper Flash (2-byte address) */
            Cmd_WriteHyperFlash2();
        }
        else if (strncmp(cmd_buf, "XLS3", 4) == 0) {
            /* Write image lên Hyper Flash (3-byte address) */
            Cmd_WriteHyperFlash3();
        }
        else if (strncmp(cmd_buf, "XH", 2) == 0) {
            /* Write image lên Hyper Flash (hex record) */
            Cmd_WriteHex();
        }
        else if (strncmp(cmd_buf, "EM_DCID", 7) == 0) {
            /* eMMC Device ID */
            Cmd_eMMC_DeviceID();
        }
        else if (strncmp(cmd_buf, "EM_W", 4) == 0) {
            /* Write eMMC */
            Cmd_eMMC_Write();
        }
        else if (strncmp(cmd_buf, "EM_E", 4) == 0) {
            /* Erase eMMC */
            Cmd_eMMC_Erase();
        }
    }
}
```

### 2.3 Bản chất các lệnh gửi xuống SCIF

Lệnh từ host tool (minicom, Tera Term, hoặc script) gửi qua SCIF là **chuỗi ASCII**:

```
Host → SoC (SCIF):
  "XCS\r\n"           → Erase All Flash chips
  "XLS2\r\n"          → Write to Hyper Flash (2-byte addr mode)
  "XLS3\r\n"          → Write to Hyper Flash (3-byte addr mode)
  "EM_DCID\r\n"       → Query eMMC Device ID
  "EM_W\r\n"          → Write eMMC sectors
  "EM_E\r\n"          → Erase eMMC sectors
  "XH\r\n"            → Write Motorola S-record / binary hex
  "SUP\r\n"           → Set U-Boot Partition

SoC → Host (SCIF):
  ">"                 → Prompt (sẵn sàng nhận lệnh)
  "OK\r\n"            → Lệnh thành công
  "ERROR\r\n"         → Lệnh thất bại
  "ERASE OK\r\n"      → Erase xong
  "WRITE OK\r\n"      → Write xong
  "Please send ..."   → Đang chờ nhận binary data (Xmodem/SREC)
```

**Protocol truyền image binary:**
```
Host gửi lệnh: "XLS2\r\n"
SoC trả lời:   "Please send the image file with XMODEM\r\n"
Host gửi file: Xmodem protocol (128-byte blocks + CRC)
SoC nhận xong: "WRITE OK\r\n"
```

### 2.4 Xóa Flash — cơ chế bên trong

```c
/* FlashWriter: Xóa Hyper Flash */
void Cmd_EraseAll(void)
{
    uint32_t addr;

    SCIF_Print("Erasing Hyper Flash...\r\n");

    /* Hyper Flash erase sequence (AMD/Spansion CFI compatible) */
    /* Bước 1: Unlock sequence */
    HF_WRITE(0xAAA, 0xAA);   /* Write 0xAA to address 0x555 (word-addr) */
    HF_WRITE(0x555, 0x55);   /* Write 0x55 to address 0x2AA */

    /* Bước 2: Chip Erase command */
    HF_WRITE(0xAAA, 0x80);   /* Setup erase */
    HF_WRITE(0xAAA, 0xAA);   /* Confirm 1 */
    HF_WRITE(0x555, 0x55);   /* Confirm 2 */
    HF_WRITE(0xAAA, 0x10);   /* Chip Erase */

    /* Bước 3: Poll DQ7 (Data Polling) đến khi erase xong */
    /* Hyper Flash erase: ~60-120 giây cho 512MB */
    while ((HF_READ(0x0) & 0x80) == 0) {
        /* Bit 7 = 0: đang erase, Bit 7 = 1: xong */
        /* DQ6 toggle: hoạt động bình thường */
    }

    SCIF_Print("ERASE OK\r\n");
}

/* FlashWriter: Xóa sector đơn (granular erase) */
void HyperFlash_SectorErase(uint32_t sector_addr)
{
    HF_WRITE(0xAAA, 0xAA);
    HF_WRITE(0x555, 0x55);
    HF_WRITE(0xAAA, 0x80);
    HF_WRITE(0xAAA, 0xAA);
    HF_WRITE(0x555, 0x55);
    HF_WRITE(sector_addr, 0x30);  /* Sector Erase tại địa chỉ cụ thể */

    /* Poll DQ7 cho sector này */
    while ((HF_READ(sector_addr) & 0x80) == 0);
}
```

### 2.5 Ghi Flash — cơ chế bên trong

```c
/* FlashWriter: Ghi dữ liệu vào Hyper Flash */
void HyperFlash_WriteBuffer(uint32_t addr, const uint8_t *data, uint32_t len)
{
    uint32_t i;
    uint16_t word_count = (len / 2) - 1;  /* Word count - 1 */

    /* Write to Buffer command */
    HF_WRITE(addr, 0x25);              /* Write Buffer */
    HF_WRITE(addr, word_count);        /* Số words sẽ ghi */

    /* Load data vào write buffer của Flash chip */
    for (i = 0; i < len; i += 2) {
        uint16_t word = data[i] | (data[i+1] << 8);
        HF_WRITE(addr + i/2, word);
    }

    /* Program Buffer to Flash */
    HF_WRITE(addr, 0x29);              /* Confirm: write buffer to flash cells */

    /* Poll đến khi ghi xong (DQ7 polling) */
    while ((HF_READ(addr) & 0x80) == 0);
}

/* Ghi toàn bộ image (gọi từ lệnh XLS2) */
void Cmd_WriteHyperFlash2(void)
{
    uint32_t flash_addr;
    uint8_t  recv_buf[XMODEM_BLOCK_SIZE];
    uint32_t total_written = 0;

    /* Hỏi địa chỉ đích trên Flash */
    SCIF_Print("Please input flash write address (hex): ");
    flash_addr = SCIF_ReadHex();

    /* Nhận binary image qua Xmodem */
    SCIF_Print("Please send the image file with XMODEM\r\n");

    while (Xmodem_Receive(recv_buf, XMODEM_BLOCK_SIZE) == XMODEM_OK) {
        /* Ghi từng block vào Flash */
        HyperFlash_WriteBuffer(flash_addr + total_written,
                               recv_buf, XMODEM_BLOCK_SIZE);
        total_written += XMODEM_BLOCK_SIZE;
    }

    SCIF_Printf("WRITE OK (%d bytes)\r\n", total_written);
}
```

---

## 3. Cấp độ 2: Android Fastboot Mode

### 3.1 Vào Fastboot Mode

```bash
# Cách 1: Từ Android đang chạy
adb reboot bootloader

# Cách 2: Từ U-Boot console
=> fastboot 0

# Cách 3: Giữ Volume Down khi power on (nếu board hỗ trợ)
```

**Khi vào Fastboot, U-Boot chạy fastboot server:**
```
U-Boot starts
    │
    ├─ nếu "bootloader" reason → fastboot mode
    │
    ▼
U-Boot fastboot server:
    - Listen trên USB (USB Gadget mode) hoặc Ethernet (TCP fastboot)
    - Nhận lệnh từ host: fastboot tool (Android SDK)
    - Execute: flash / erase / reboot
```

### 3.2 Fastboot Protocol — Bản chất lệnh

Fastboot là **text-based protocol qua USB bulk transfer** (hoặc TCP port 5554):

```
Host → Device (USB bulk OUT):
  "getvar:product\0"        → Query biến
  "erase:boot\0"            → Xóa partition "boot"
  "flash:system\0"          → Bắt đầu flash partition "system"
  "download:00A00000\0"     → Báo sẽ gửi 0xA00000 bytes data
  "reboot\0"                → Reboot device
  "oem unlock\0"            → OEM unlock (nếu hỗ trợ)

Device → Host (USB bulk IN):
  "OKAY\0"                  → Thành công
  "FAIL<reason>\0"          → Thất bại
  "DATA00A00000\0"          → Sẵn sàng nhận data (sau lệnh download)
  "INFO<message>\0"         → Thông tin (progress)
```

**Toàn bộ flow flash một partition:**
```
Host:   "download:01000000\0"          (sẽ gửi 16MB)
Device: "DATA01000000\0"               (ok, gửi đi)
Host:   [gửi 16MB binary raw]
Device: "OKAY\0"                       (nhận xong)
Host:   "flash:system\0"               (ghi vào partition "system")
Device: "INFOErasing...\0"             (đang xóa)
Device: "INFOWriting...\0"             (đang ghi)
Device: "OKAY\0"                       (xong)
```

### 3.3 U-Boot Fastboot xử lý lệnh flash

```c
/* common/fb_mmc.c — U-Boot fastboot flash to eMMC */

/* Fastboot flash command handler */
void fb_mmc_flash_write(const char *cmd, void *download_buffer,
                        unsigned int download_bytes, char *response)
{
    struct blk_desc *dev_desc;
    disk_partition_t info;
    lbaint_t part_start, part_size;

    /* Tìm partition theo tên */
    if (fb_mmc_get_part_info(cmd, &dev_desc, &info, response))
        return;

    part_start = info.start;
    part_size  = info.size;

    /* Bước 1: Xóa partition */
    printf("Erasing partition '%s'...\n", cmd);
    if (blk_derase(dev_desc, part_start, part_size) != part_size) {
        fastboot_fail("failed to erase partition", response);
        return;
    }

    /* Bước 2: Ghi data vào eMMC */
    lbaint_t blkcnt = DIV_ROUND_UP(download_bytes, info.blksz);
    printf("Writing %u bytes to partition '%s'...\n", download_bytes, cmd);

    if (blk_dwrite(dev_desc, part_start, blkcnt, download_buffer) != blkcnt) {
        fastboot_fail("failed to write partition", response);
        return;
    }

    fastboot_okay("", response);
    printf("Flash '%s' done (%u bytes)\n", cmd, download_bytes);
}
```

### 3.4 eMMC xóa và ghi — cơ chế bên trong

```c
/* drivers/mmc/mmc.c — eMMC ERASE và WRITE commands */

/* eMMC Erase: dùng CMD38 */
int mmc_erase(struct mmc *mmc, uint start, uint blkcnt)
{
    struct mmc_cmd cmd;

    /* CMD35: Set Erase Start Address */
    cmd.cmdidx    = 35;   /* ERASE_GROUP_START */
    cmd.cmdarg    = start;
    cmd.resp_type = MMC_RSP_R1;
    mmc_send_cmd(mmc, &cmd, NULL);

    /* CMD36: Set Erase End Address */
    cmd.cmdidx    = 36;   /* ERASE_GROUP_END */
    cmd.cmdarg    = start + blkcnt - 1;
    mmc_send_cmd(mmc, &cmd, NULL);

    /* CMD38: Erase (TRIM hoặc SECURE ERASE tùy arg) */
    cmd.cmdidx    = 38;   /* ERASE */
    cmd.cmdarg    = MMC_TRIM_ARG;   /* 0x00000001 = TRIM */
    /* hoặc MMC_SECURE_ERASE_ARG = 0x80000000 */
    cmd.resp_type = MMC_RSP_R1b;
    mmc_send_cmd(mmc, &cmd, NULL);

    /* Chờ eMMC bận xong (R1b busy signal) */
    mmc_poll_busy(mmc);

    return 0;
}

/* eMMC Write: dùng CMD25 (Multiple Block Write) */
ulong mmc_write(struct mmc *mmc, ulong start, lbaint_t blkcnt,
                const void *src)
{
    struct mmc_cmd cmd;
    struct mmc_data data;

    /* CMD25: WRITE_MULTIPLE_BLOCK */
    cmd.cmdidx    = 25;
    cmd.cmdarg    = start;           /* Block address */
    cmd.resp_type = MMC_RSP_R1;

    data.src      = src;
    data.blocks   = blkcnt;
    data.blocksize = mmc->write_bl_len;  /* 512 bytes */
    data.flags    = MMC_DATA_WRITE;

    mmc_send_cmd(mmc, &cmd, &data);

    /* CMD12: STOP_TRANSMISSION sau khi ghi xong */
    cmd.cmdidx = 12;
    cmd.cmdarg = 0;
    cmd.resp_type = MMC_RSP_R1b;
    mmc_send_cmd(mmc, &cmd, NULL);

    return blkcnt;
}
```

---

## 4. Cấp độ 3: CR7 Firmware Update (Runtime)

### 4.1 Vào Flash Mode cho CR7 từ Android

CR7 firmware có thể được update **mà không cần tắt Android**,
thông qua remoteproc stop → ghi firmware mới → remoteproc start:

```
Android App (OTA / Service Tool)
    │
    ▼
CR7Manager.java
    │  1. Stop CR7
    │  2. Copy new firmware to /vendor/firmware/
    │  3. Start CR7 với firmware mới
    ▼
Kernel Remoteproc
    │  load ELF vào CR7 SRAM
    │  release reset
    ▼
CR7 boots với firmware mới
```

**Shell commands tương đương:**
```bash
# Dừng CR7
adb shell "echo stop > /sys/class/remoteproc/remoteproc0/state"

# Copy firmware mới vào đúng thư mục
adb push cr7_firmware_v2.elf /vendor/firmware/cr7_firmware.elf

# Chỉ định firmware mới
adb shell "echo cr7_firmware_v2.elf > /sys/class/remoteproc/remoteproc0/firmware"

# Khởi động lại CR7
adb shell "echo start > /sys/class/remoteproc/remoteproc0/state"

# Kiểm tra
adb shell cat /sys/class/remoteproc/remoteproc0/state
# → "running"
```

### 4.2 CR7 Self-Flash: ghi vào Hyper Flash từ CR7

Trong một số design, CR7 tự ghi firmware update vào Flash
sau khi nhận image qua SOME/IP từ Android:

```c
/* r7fw/src/update/fw_updater.c */

#define UPDATE_STAGING_ADDR  0x47F00000UL  /* Vùng DRAM staging */
#define CR7_FW_FLASH_ADDR    0x00040000UL  /* Địa chỉ Flash — IPL2 slot */

typedef enum {
    FW_UPDATE_CMD_BEGIN   = 0xF001,
    FW_UPDATE_CMD_DATA    = 0xF002,
    FW_UPDATE_CMD_VERIFY  = 0xF003,
    FW_UPDATE_CMD_APPLY   = 0xF004,
    FW_UPDATE_CMD_ABORT   = 0xF005,
} fw_update_cmd_t;

/* State machine nhận firmware mới */
static uint32_t s_staging_offset = 0;
static uint32_t s_expected_size  = 0;
static uint32_t s_crc_accum      = 0;

void FwUpdater_HandleMessage(struct ipc_msg_frame *msg)
{
    fw_update_cmd_t cmd = (fw_update_cmd_t)msg->type;

    switch (cmd) {
        case FW_UPDATE_CMD_BEGIN: {
            /* Android báo bắt đầu update */
            s_expected_size  = *(uint32_t *)msg->payload;
            s_staging_offset = 0;
            s_crc_accum      = 0xFFFFFFFF;

            UART_Printf("[CR7] FW update begin: expected %u bytes\n",
                        s_expected_size);

            /* Chuẩn bị staging area */
            memset((void *)UPDATE_STAGING_ADDR, 0xFF, s_expected_size);
            FwUpdater_SendAck(FW_UPDATE_CMD_BEGIN, 0);
            break;
        }

        case FW_UPDATE_CMD_DATA: {
            /* Nhận chunk dữ liệu firmware */
            if (s_staging_offset + msg->len > s_expected_size) {
                FwUpdater_SendAck(FW_UPDATE_CMD_DATA, -1);  /* Overflow */
                break;
            }
            memcpy((uint8_t *)UPDATE_STAGING_ADDR + s_staging_offset,
                   msg->payload, msg->len);
            s_crc_accum = CRC32_Update(s_crc_accum, msg->payload, msg->len);
            s_staging_offset += msg->len;

            FwUpdater_SendAck(FW_UPDATE_CMD_DATA, s_staging_offset);
            break;
        }

        case FW_UPDATE_CMD_VERIFY: {
            /* Verify CRC toàn bộ image */
            uint32_t expected_crc = *(uint32_t *)msg->payload;
            uint32_t actual_crc   = s_crc_accum ^ 0xFFFFFFFF;

            if (actual_crc != expected_crc) {
                UART_Printf("[CR7] FW verify FAILED: exp=0x%08x got=0x%08x\n",
                            expected_crc, actual_crc);
                FwUpdater_SendAck(FW_UPDATE_CMD_VERIFY, -1);
            } else {
                UART_Printf("[CR7] FW verify OK\n");
                FwUpdater_SendAck(FW_UPDATE_CMD_VERIFY, 0);
            }
            break;
        }

        case FW_UPDATE_CMD_APPLY: {
            /* Ghi từ staging vào Flash — điểm không quay lại */
            UART_Printf("[CR7] Applying FW update to Flash addr 0x%08x\n",
                        CR7_FW_FLASH_ADDR);

            /* Erase sector chứa CR7 firmware */
            HyperFlash_SectorErase(CR7_FW_FLASH_ADDR);

            /* Ghi image mới */
            HyperFlash_WriteBuffer(CR7_FW_FLASH_ADDR,
                                   (uint8_t *)UPDATE_STAGING_ADDR,
                                   s_expected_size);

            UART_Printf("[CR7] FW applied. Rebooting CR7...\n");
            FwUpdater_SendAck(FW_UPDATE_CMD_APPLY, 0);

            /* Reboot CR7 để chạy firmware mới */
            /* (CA sẽ nhận MFIS notify, sau đó remoteproc reload) */
            System_TriggerSoftReset();
            break;
        }
    }
}
```

### 4.3 Android gửi firmware update lên CR7

```cpp
/* vendor/renesas/hal/update/cr7_fw_updater.cpp */

#include "mfis_client.h"
#include "shm_client.h"

#define CHUNK_SIZE  4096  /* 4KB per IPC message */

int CR7FirmwareUpdater::update(const std::string& fw_path)
{
    /* Đọc firmware file */
    std::vector<uint8_t> fw_data = readFile(fw_path);
    if (fw_data.empty()) return -1;

    uint32_t total_size = fw_data.size();
    uint32_t crc32      = CRC32_Compute(fw_data.data(), total_size);

    ALOGI("CR7 FW update: file=%s size=%u CRC=0x%08x",
          fw_path.c_str(), total_size, crc32);

    /* Bước 1: Gửi BEGIN command */
    uint32_t reply;
    struct { uint16_t type; uint32_t size; } begin_msg = {
        FW_UPDATE_CMD_BEGIN, total_size
    };
    if (rcar_shm_write_ca_msg(FW_UPDATE_CMD_BEGIN, &total_size, 4) < 0)
        return -1;
    mfis_send_command(0xF001, &reply);  /* MFIS trigger */
    if (reply != 0) { ALOGE("CR7 rejected FW_BEGIN"); return -1; }

    /* Bước 2: Gửi từng chunk dữ liệu */
    uint32_t offset = 0;
    while (offset < total_size) {
        uint32_t chunk = std::min((uint32_t)CHUNK_SIZE, total_size - offset);

        rcar_shm_write_ca_msg(FW_UPDATE_CMD_DATA,
                              fw_data.data() + offset, chunk);
        mfis_send_command(0xF002, &reply);

        if ((int32_t)reply < 0) {
            ALOGE("CR7 FW_DATA failed at offset %u", offset);
            return -1;
        }

        offset += chunk;
        ALOGD("FW update progress: %u/%u bytes", offset, total_size);
    }

    /* Bước 3: Verify CRC */
    rcar_shm_write_ca_msg(FW_UPDATE_CMD_VERIFY, &crc32, 4);
    mfis_send_command(0xF003, &reply);
    if ((int32_t)reply != 0) { ALOGE("CR7 FW verify failed"); return -1; }

    /* Bước 4: Apply — trigger ghi Flash trên CR7 */
    mfis_send_command(0xF004, &reply);
    ALOGI("CR7 FW apply command sent, reply=0x%08x", reply);

    /* Chờ CR7 reboot xong */
    sleep(2);
    /* Kiểm tra CR7 đã restart chưa */
    if (waitForCR7Ready(5000) < 0) {
        ALOGE("CR7 did not come back after FW update");
        return -1;
    }

    ALOGI("CR7 firmware update complete");
    return 0;
}
```

---

## 5. Cấp độ 4: JTAG Flash (Hardware Debug)

### 5.1 Cơ chế

JTAG là cơ chế debug/flash ở **hardware level**, bypass hoàn toàn software:

```
JTAG Probe (J-Link / OpenOCD)
    │ JTAG TCK/TDI/TDO/TMS
    ▼
R-Car H3 JTAG TAP controller
    │  dừng CPU (halt)
    │  access memory map trực tiếp
    ▼
Ghi trực tiếp vào:
  - SRAM
  - Hyper Flash (qua memory-mapped interface)
  - eMMC (qua MMIO registers của eMMC controller)
```

### 5.2 OpenOCD commands

```tcl
# openocd/rcar_h3.cfg

# Kết nối và halt CA57
proc rcar_flash_setup {} {
    init
    halt
    wait_halt 5000
    echo "R-Car H3 halted"
}

# Flash IPL (ATF BL2) vào Hyper Flash
proc flash_ipl { filename } {
    # Xóa sector 0 (IPL region)
    flash erase_sector 0 0 15          ;# sector 0-15 (2MB đầu)

    # Write image
    flash write_image erase $filename 0x00000000
    echo "IPL flashed OK"
}

# Load và chạy flashwriter trong SRAM
proc run_flashwriter {} {
    load_image flashwriter.srec
    resume 0xE6300000
    echo "FlashWriter running"
}
```

---

## 6. So sánh tổng hợp các Flash Mode

| | SCIF Download | Fastboot | CR7 Remote Update | JTAG |
|--|--------------|----------|-------------------|------|
| **Trigger** | MD pin strap | `adb reboot bootloader` | SOME/IP / MFIS | JTAG probe |
| **Transport** | UART 115200 | USB Bulk / TCP | MFIS + Shared Mem | JTAG TAP |
| **Giao thức** | ASCII lệnh + Xmodem | Fastboot binary protocol | Custom IPC | JTAG DR/IR scan |
| **Xóa** | Chip/Sector erase CFI | CMD38 eMMC | Flash sector erase | Direct MMIO |
| **Ghi** | Write Buffer Flash | CMD25 eMMC | Flash write buffer | Direct MMIO |
| **Cần Android?** | Không | U-Boot chỉ | Android running | Không |
| **Use case** | Factory bring-up, unbrick | OTA Android partitions | CR7 firmware OTA | Debug, unbrick hoàn toàn |

---

## 7. Log nhận biết từng Flash Mode

### SCIF Download Mode (minicom hoặc Tera Term)
```
SCIF download mode
Work RAM(H'E6300000-H'E632FFFF) was cleared.

-- Load Program to SystemRAM ---------------
please send ! (xmodem)
...
Flash writer for R-Car H3 Series Vx.xx ...

>XCS
erase all of HyperFlash! (SPI-Flash and HyperFlash)
 erase SPI-Flash...COMPLETE!
 erase HyperFlash...COMPLETE!

>XLS2
===== Qspi/HyperFlash writing of Gen3 Board Command =============
Load Program to Spiflash
Writes to any of QSPI-SPI,SpiFlash+HyperFlash
Program Top Address & Sector Offset>
  Please Input Top Address(8 Hex X4 Byte): xxxxxxxx
  Please Input Program Start Address(8 Hex): 00000000
please send ! (xmodem)
```

### Fastboot Mode (host terminal)
```bash
$ fastboot devices
R8A7795XXXXXXXX        fastboot

$ fastboot erase boot
Erasing 'boot'...
OKAY [  0.532s]
Finished. Total time: 0.532s

$ fastboot flash system system.img
Sending 'system' (1048576 KB)...
OKAY [  8.231s]
Writing 'system'...
OKAY [ 12.445s]
Finished. Total time: 20.676s

$ fastboot reboot
Rebooting...
```

### CR7 Remote FW Update (logcat + UART)
```
# logcat
CR7FwUpdater: CR7 FW update: size=524288 CRC=0xABCD1234
CR7FwUpdater: FW update progress: 4096/524288 bytes
CR7FwUpdater: FW update progress: 524288/524288 bytes
CR7FwUpdater: CR7 FW apply command sent, reply=0x00000000
CR7FwUpdater: CR7 firmware update complete

# UART (/dev/ttySC2)
[CR7] FW update begin: expected 524288 bytes
[CR7] FW verify OK
[CR7] Applying FW update to Flash addr 0x00040000
[CR7] FW applied. Rebooting CR7...
[CR7][    0.001] FreeRTOS v10.4.1 booting...  ← firmware mới
```

---

## 8. Bảo mật Flash Mode

### SCIF Download có thể bị khóa qua OTP (eFuse):

```
R-Car H3 Security Fuse:
  MDIO[7:0] — MD Input Override (ghi 1 lần, không đảo ngược)

Nếu fuse MDIO[0]=1:
  → SCIF Download Mode bị disable dù MD pin = 0
  → Boot ROM bỏ qua download mode
  → Chỉ boot từ Flash
```

### Fastboot Unlock:
```bash
# Kiểm tra bootloader lock state
fastboot getvar unlocked
# unlocked: no  → không thể flash arbitrary images

# Unlock (xóa toàn bộ user data!)
fastboot oem unlock
```

### Secure Boot chain:
```
Boot ROM (immutable)
    │ verify signature
    ▼
ATF BL2 (signed)
    │ verify signature
    ▼
U-Boot (signed)
    │ verify signature
    ▼
Android Verified Boot (AVB)
    │ verify partition hash
    ▼
Android OS
```
