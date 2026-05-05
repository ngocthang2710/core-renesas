# Memory Map & Partition Planning — Flash nhiều file vào R-Car H3

## 1. Tổng quan vấn đề

Khi flash một hệ thống Android Automotive lên R-Car H3, có rất nhiều file cần ghi:

```
bl2.srec          ← ATF BL2 (ARM Trusted Firmware stage 2)
bl31.srec         ← ATF BL31 (EL3 runtime firmware)
u-boot.bin        ← Bootloader
tee.bin           ← OP-TEE (Trusted Execution Environment)
boot.img          ← Android kernel + ramdisk
system.img        ← Android system partition
vendor.img        ← Vendor partition
userdata.img      ← User data partition
dtb.img           ← Device Tree Blob
cr7_firmware.elf  ← CR7 RTOS firmware
...
```

**Câu hỏi cốt lõi:** File nào đi vào địa chỉ nào? Ai quyết định? Nếu không xóa trước thì sao?

---

## 2. Hai loại bộ nhớ — Hai cách quy hoạch khác nhau

```
┌─────────────────────────────────────────────────────────┐
│  R-Car H3 Storage                                       │
│                                                         │
│  ┌───────────────────┐    ┌──────────────────────────┐  │
│  │   Hyper Flash     │    │         eMMC             │  │
│  │   (NOR Flash)     │    │   (NAND-based, ~32GB)    │  │
│  │   ~64MB / 128MB   │    │                          │  │
│  │                   │    │  Có partition table       │  │
│  │  Raw address map  │    │  (GPT hoặc raw offset)   │  │
│  │  (không partition)│    │                          │  │
│  └───────────────────┘    └──────────────────────────┘  │
│                                                         │
│  Hyper Flash = IPL chain    eMMC = Android OS images    │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Hyper Flash — Quy hoạch địa chỉ tuyệt đối (Raw Address Map)

Hyper Flash **không có partition table**. Địa chỉ mỗi file được **hard-code** bởi:
- Boot ROM của Renesas (biết IPL nằm ở đâu)
- ATF (biết BL31, BL33 nằm ở đâu)
- Tài liệu thiết kế hệ thống (System Design Document)

### 3.1 Layout Hyper Flash chuẩn R-Car H3

```
Hyper Flash Physical Address Map (128MB = 0x00000000 → 0x07FFFFFF):

0x00000000 ┌──────────────────────────────┐
           │  IPL (Initial Program Loader)│  ~512KB
           │  = BL2 (ATF stage 2)        │
           │  file: bl2.srec              │
0x00040000 ├──────────────────────────────┤
           │  BL31 (ATF EL3 runtime)     │  ~512KB
           │  file: bl31.srec             │
0x00080000 ├──────────────────────────────┤
           │  OP-TEE (Trusted OS)        │  ~1MB
           │  file: tee.bin               │
0x001C0000 ├──────────────────────────────┤
           │  U-Boot                     │  ~1MB
           │  file: u-boot.bin            │
0x00300000 ├──────────────────────────────┤
           │  Device Tree (board DTB)    │  ~64KB
           │  file: r8a7795-salvator.dtb  │
0x00310000 ├──────────────────────────────┤
           │  CR7 Firmware               │  ~1MB
           │  file: cr7_firmware.bin      │
0x00400000 ├──────────────────────────────┤
           │  (Reserved / spare)         │
           │                             │
0x07FFFFFF └──────────────────────────────┘
```

> **Lưu ý:** Layout trên là ví dụ tham khảo từ BSP Renesas Salvator-XS.
> Board custom sẽ có layout khác nhưng nguyên tắc giống nhau.

### 3.2 Ai quy định địa chỉ này?

```
Bước thiết kế hệ thống:
┌─────────────────────────────────────────────────────────────┐
│  1. Chip architect / BSP team đọc:                          │
│     - R-Car H3 Hardware Manual (Boot ROM chapter)           │
│       → Boot ROM đọc IPL từ offset 0x0 của Flash            │
│     - ATF source: plat/renesas/rcar/platform.mk             │
│       → BL31_BASE, BL33_BASE định nghĩa load address        │
│     - OP-TEE: plat/renesas/rcar/conf.mk                     │
│       → CFG_TEE_LOAD_ADDR                                   │
│                                                             │
│  2. Kết quả: một bảng Memory Map được ghi vào:             │
│     - System Design Document (SDD)                          │
│     - Makefile / build script                               │
│     - FlashWriter script                                    │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Địa chỉ được embed vào build

**ATF (arm-trusted-firmware):**
```makefile
# plat/renesas/rcar/platform.mk

# BL2 load address (Boot ROM copy BL2 vào SRAM rồi jump vào đây)
BL2_BASE  := 0xE6304000

# BL31 load address trong DRAM (sau khi DRAM init)
BL31_BASE := 0x44000000

# BL33 = U-Boot entry point
BL33_BASE := 0x50000000

# Flash layout (offset trong Hyper Flash)
RCAR_LOSSY_ENABLE       := 0
BL2_IMAGE_OFFSET        := 0x00040000
BL31_IMAGE_OFFSET       := 0x00080000
BL33_IMAGE_OFFSET       := 0x001C0000
```

**U-Boot environment:**
```bash
# include/configs/rcar3.h hoặc configs/r8a7795_salvator-xs_defconfig

# Flash offsets cho từng image
CONFIG_ENV_OFFSET       = 0x00390000   # U-Boot environment trong Flash
CONFIG_SYS_FLASH_BASE   = 0x08000000   # Base address của Hyper Flash trong memory map CPU
```

---

## 4. eMMC — Quy hoạch theo Partition Table (GPT)

eMMC có **partition table** — đây là sự khác biệt căn bản so với Hyper Flash.

### 4.1 Cấu trúc eMMC

```
eMMC Physical Structure:
┌─────────────────────────────────────────────────────────────┐
│  Boot Area 1 (Boot0, ~4MB)  ← hardware special partition   │
│  Boot Area 2 (Boot1, ~4MB)  ← hardware special partition   │
│  RPMB Area (Replay Protected Memory Block)                  │
│                                                             │
│  User Data Area (toàn bộ dung lượng còn lại, vd 32GB):     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ LBA 0-33: GPT Header + Partition Table              │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │ Partition: xloader   (offset: 0x100000, ~1MB)       │   │
│  │ Partition: bootloader(offset: 0x300000, ~4MB)       │   │
│  │ Partition: boot      (offset: 0x700000, ~64MB)      │   │
│  │ Partition: dtb       (~8MB)                         │   │
│  │ Partition: recovery  (~64MB)                        │   │
│  │ Partition: system    (~2GB)                         │   │
│  │ Partition: vendor    (~512MB)                       │   │
│  │ Partition: userdata  (phần còn lại)                 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 GPT Partition Table — ai tạo ra?

**Bước 1: Định nghĩa partition layout trong build system**

```
android/device/renesas/rcar-h3/
└── BoardConfig.mk                 ← khai báo partition sizes
└── partition_table.mk             ← chi tiết partition
```

```makefile
# device/renesas/rcar-h3/BoardConfig.mk

BOARD_BOOTIMAGE_PARTITION_SIZE      := 67108864     # 64MB
BOARD_RECOVERYIMAGE_PARTITION_SIZE  := 67108864     # 64MB
BOARD_SYSTEMIMAGE_PARTITION_SIZE    := 2147483648   # 2GB
BOARD_VENDORIMAGE_PARTITION_SIZE    := 536870912    # 512MB
BOARD_USERDATAIMAGE_PARTITION_SIZE  := 4294967296   # 4GB

# Offset cố định cho bootloader stages (ngoài GPT, raw eMMC)
BOARD_BOOTLOADER_OFFSET             := 0x300000
BOARD_XLOADER_OFFSET                := 0x100000
```

**Bước 2: Android build tạo `partition-table.img`**

```bash
# Build command tạo ra partition table image
make -C device/renesas/rcar-h3 partition_table

# Tool: sgdisk hoặc mkgpt
sgdisk --clear \
       --new=1:2048:+1M    --change-name=1:xloader \
       --new=2:4096:+4M    --change-name=2:bootloader \
       --new=3:12288:+64M  --change-name=3:boot \
       --new=4:143360:+64M --change-name=4:recovery \
       --new=5:274432:+2G  --change-name=5:system \
       --new=6:4472832:+512M --change-name=6:vendor \
       --new=7:5521408:0   --change-name=7:userdata \
       /dev/mmcblk0
```

**Bước 3: Flash partition table trước, rồi flash từng image**

```bash
# Fastboot: flash GPT trước tiên
fastboot flash partition partition-table.img

# Sau đó flash từng partition
fastboot flash xloader    MLO
fastboot flash bootloader u-boot.img
fastboot flash boot       boot.img
fastboot flash system     system.img
fastboot flash vendor     vendor.img
fastboot flash userdata   userdata.img
```

### 4.3 Cách fastboot biết file nào vào partition nào?

Khi bạn chạy `fastboot flash boot boot.img`, fastboot:
1. Gửi lệnh `flash:boot` xuống U-Boot
2. U-Boot tra GPT partition table trên eMMC, tìm partition tên `"boot"`
3. Đọc `LBA start` và `LBA size` của partition đó
4. Ghi data vào đúng LBA range đó

```c
/* U-Boot: common/fb_mmc.c */
static int fb_mmc_get_part_info(const char *part_name,
                                 struct blk_desc **dev_desc,
                                 disk_partition_t *info, char *response)
{
    int r;

    /* Lấy block device eMMC */
    *dev_desc = blk_get_dev("mmc", CONFIG_FASTBOOT_FLASH_MMC_DEV);

    /* Tìm partition theo tên trong GPT */
    r = part_get_info_by_name(*dev_desc, part_name, info);
    if (r < 0) {
        /* Tên không tìm thấy trong GPT */
        fastboot_fail("partition not found", response);
        return -1;
    }

    /* info->start = LBA start của partition */
    /* info->size  = số LBA blocks của partition */
    return 0;
}
```

---

## 5. Script flash tổng thể — ai viết, ở đâu?

Thông thường có một **flash script** hoặc **flashall.sh** để tự động hóa:

### 5.1 Script cho Hyper Flash (SCIF FlashWriter)

```bash
#!/bin/bash
# tools/flash/flash_hyperflash.sh
# Dùng với minicom hoặc cu để giao tiếp với FlashWriter

SCIF_PORT=/dev/ttyUSB0
BAUD=115200

send_cmd() {
    echo -e "$1\r" > $SCIF_PORT
    sleep 0.5
}

wait_prompt() {
    # Chờ ký tự ">" từ FlashWriter
    timeout 30 grep -q ">" <(cat $SCIF_PORT)
}

flash_image() {
    local flash_addr=$1
    local image_file=$2

    echo "Flashing $image_file to address 0x$flash_addr"
    send_cmd "XLS2"                # Lệnh ghi Hyper Flash
    sleep 1
    send_cmd "$flash_addr"         # Địa chỉ đích
    send_cmd "00000000"            # Start address trong file
    # Gửi file qua Xmodem
    sx --xmodem "$image_file" < $SCIF_PORT > $SCIF_PORT
    wait_prompt
}

# ==== Thứ tự flash và địa chỉ ====
# Địa chỉ lấy từ System Design Document / ATF platform.mk

send_cmd "XCS"      # Xóa toàn bộ Flash trước
sleep 120           # Chip erase ~2 phút

flash_image "00040000" bl2.srec
flash_image "00080000" bl31.srec
flash_image "001C0000" u-boot.bin
flash_image "00300000" r8a7795-salvator-xs.dtb
flash_image "00310000" cr7_firmware.bin

echo "Hyper Flash done!"
```

### 5.2 Script cho eMMC (Fastboot)

```bash
#!/bin/bash
# device/renesas/rcar-h3/flashall.sh
# Android standard flash script

FASTBOOT="fastboot"
OUT_DIR="$ANDROID_BUILD_TOP/out/target/product/rcar_h3"

echo "=== R-Car H3 Android Flash Script ==="

# Bước 1: Flash partition table (GPT)
echo "[1/8] Flashing partition table..."
$FASTBOOT flash partition "$OUT_DIR/partition-table.img"

# Bước 2: Flash bootloader (U-Boot) vào raw eMMC offset
echo "[2/8] Flashing bootloader..."
$FASTBOOT flash bootloader "$OUT_DIR/u-boot.img"

# Bước 3: Flash kernel + ramdisk
echo "[3/8] Flashing boot image..."
$FASTBOOT flash boot "$OUT_DIR/boot.img"

# Bước 4: Flash recovery
echo "[4/8] Flashing recovery..."
$FASTBOOT flash recovery "$OUT_DIR/recovery.img"

# Bước 5: Flash Android system
echo "[5/8] Flashing system..."
$FASTBOOT flash system "$OUT_DIR/system.img"

# Bước 6: Flash vendor
echo "[6/8] Flashing vendor..."
$FASTBOOT flash vendor "$OUT_DIR/vendor.img"

# Bước 7: Wipe userdata (xóa sạch data)
echo "[7/8] Wiping userdata..."
$FASTBOOT erase userdata
$FASTBOOT erase cache

# Bước 8: Reboot
echo "[8/8] Rebooting..."
$FASTBOOT reboot

echo "=== Flash complete ==="
```

### 5.3 Android-info.txt — mapping file → partition

Android build system tạo ra file `android-info.txt` (hay `flash-info.txt`) mô tả toàn bộ mapping:

```
# out/target/product/rcar_h3/android-info.txt
require board=rcar_h3
require version-bootloader=2024.01

# Format: partition_name=filename
partition-table=partition-table.img
bootloader=u-boot.img
boot=boot.img
recovery=recovery.img
system=system.img
vendor=vendor.img
userdata=userdata.img
dtb=dtb.img
```

---

## 6. Điều gì xảy ra nếu KHÔNG xóa trước khi ghi?

### 6.1 Đối với NOR Flash (Hyper Flash / QSPI)

NOR Flash có đặc tính **chỉ có thể ghi 0, không thể ghi 1**.

```
Bit state transitions:
  Erased cell:  1  (charge removed = logic 1)
  Written cell: 0  (charge added   = logic 0)

  1 → 0 : CÓ THỂ (ghi)
  0 → 1 : KHÔNG THỂ (chỉ erase mới làm được)
  0 → 0 : Vẫn 0 (ghi 0 vào 0, không có gì thay đổi)
  1 → 1 : Vẫn 1 (ghi 1 vào 1, không có gì thay đổi)
```

**Kết quả nếu ghi đè không xóa:**

```
Flash sector hiện tại (cũ):
  Offset 0x00: FF FF FF FF AB CD EF 01 23 45 ...
                             ^^^^^^^^^^^^^^^^^
                             Dữ liệu cũ còn sót

Ghi image mới (không erase):
  Offset 0x00: 7F 45 4C 46 02 01 01 00 00 00 ...
               (ELF header của firmware mới)

Kết quả thực tế trên Flash:
  Offset 0x00: 7F 45 4C 46 02 01 01 00 00 00 ...
                                              AND logic!
  Bit-by-bit AND của cũ và mới:
  0xFF AND 0x7F = 0x7F  ✓ (may mắn đúng)
  0xFF AND 0x45 = 0x45  ✓
  0xAB AND 0x02 = 0x02  ✓ (0xAB = 1010 1011, 0x02 = 0000 0010 → AND = 0000 0010)
  0xEF AND 0x01 = 0x01  ✓ (may mắn)
  0x01 AND 0x00 = 0x00  ← Vẫn đúng vì ghi 0 vào 0/1 đều ra 0

  NHƯNG:
  0x00 AND 0xFF = 0x00  ← SAI! Muốn ghi 0xFF nhưng bit đã là 0, ra 0x00

→ Image bị corrupt tại những byte mà cũ=0x00, mới≠0x00
```

**Minh họa cụ thể:**

```
Tình huống: Flash sector chứa firmware cũ, muốn ghi firmware mới không erase

Old firmware bytes: 00 00 00 00 (section đã bị ghi 0)
New firmware bytes: 7F 45 4C 46 (ELF magic: \x7fELF)

Kết quả ghi:
  0x00 AND 0x7F = 0x00  ← Mất 0x7F → ELF magic bị sai!
  0x00 AND 0x45 = 0x00  ← Mất 0x45
  0x00 AND 0x4C = 0x00  ← Mất 0x4C
  0x00 AND 0x46 = 0x00  ← Mất 0x46

→ Boot ROM đọc 0x00 0x00 0x00 0x00 thay vì 7f 45 4C 46
→ Firmware không boot được
```

### 6.2 Đối với eMMC / NAND Flash

eMMC là NAND-based. Cơ chế khác NOR:

```
eMMC ghi đè không erase:
  - Controller eMMC tự quản lý erase ở level block/page
  - Khi CMD24/CMD25 (write) được gửi:
    → Controller thực hiện "Read-Modify-Write" nội bộ
    → Đọc block cũ → merge với data mới → erase block → ghi lại

→ Về mặt kỹ thuật: eMMC CÓ THỂ ghi đè mà không cần host erase trước
→ Controller tự lo
```

**Nhưng vẫn có vấn đề với eMMC:**

```
Vấn đề 1: Partition table chưa flash nhưng đã flash system.img
  → Fastboot tìm partition "system" trong GPT
  → GPT không tồn tại hoặc lỗi
  → Flash vào sai địa chỉ → system bị ghi đè lên bootloader!

Vấn đề 2: Flash system.img mới lên system cũ (kích thước khác)
  Old system: 1.5GB, New system: 2.0GB
  Nếu chỉ write mà không erase:
  → Bytes 0 → 1.5GB: ghi đè OK (data mới)
  → Bytes 1.5GB → 2.0GB: ghi vào vùng userdata hoặc vendor!
  → Partition overlap → data corruption

Vấn đề 3: Metadata không nhất quán
  ext4/f2fs có superblock, inode table ở offset cố định
  Nếu ghi image mới lên image cũ (không erase):
  → Old superblock ở offset 0x400 vẫn còn
  → New superblock cũng ở offset 0x400 → ghi đè
  → Nếu size thay đổi: superblock mới đúng, nhưng inode table cũ bị sót
  → fsck lỗi, mount lỗi
```

### 6.3 Bảng tổng hợp hậu quả

| Storage | Không xóa trước | Hậu quả | Severity |
|---------|----------------|---------|----------|
| Hyper Flash (NOR) | Ghi AND logic | Image corrupt, không boot | **Critical** |
| QSPI Flash (NOR) | Ghi AND logic | IPL/BL2 corrupt, brick | **Critical** |
| eMMC (raw sector) | Controller tự handle | Thường OK, nhưng stale data | Medium |
| eMMC (GPT partition) | Metadata không nhất quán | Mount lỗi, data corruption | **High** |
| eMMC userdata | Data cũ còn sót | Security risk (data leak) | Medium |

---

## 7. Quy trình đúng: Flash theo thứ tự

### 7.1 Thứ tự bắt buộc cho Hyper Flash

```
1. XCS (Chip Erase toàn bộ)   ← BẮT BUỘC trước khi ghi bất kỳ file nào
   └── Lý do: NOR Flash chỉ ghi 0→, không thể 0→1 không có erase

2. Flash từng file theo địa chỉ:
   bl2.srec     → 0x00040000
   bl31.srec    → 0x00080000
   tee.bin      → 0x000C0000
   u-boot.bin   → 0x001C0000
   dtb          → 0x00300000
   cr7fw.bin    → 0x00310000

3. Power cycle board → kiểm tra boot
```

### 7.2 Thứ tự bắt buộc cho eMMC (Fastboot)

```
1. Flash partition table trước  ← BẮT BUỘC ĐẦU TIÊN
   fastboot flash partition partition-table.img
   └── Lý do: Tất cả lệnh flash sau đều tra tên partition từ GPT

2. Flash bootloader (raw offset, không phụ thuộc GPT)
   fastboot flash bootloader u-boot.img

3. Flash các partition theo thứ tự (độc lập với nhau):
   fastboot flash boot       boot.img
   fastboot flash recovery   recovery.img
   fastboot flash system     system.img
   fastboot flash vendor     vendor.img

4. Erase userdata CUỐI CÙNG (tránh mất data không cần thiết nếu bước trước lỗi)
   fastboot erase userdata

5. Reboot
```

---

## 8. Công cụ kiểm tra địa chỉ và mapping

### 8.1 Kiểm tra GPT partition table trên eMMC

```bash
# Từ Android shell
adb shell sgdisk --print /dev/block/mmcblk0

# Kết quả:
# Disk /dev/block/mmcblk0: 61071360 sectors, 29.1 GiB
# Sector size (logical/physical): 512/512 bytes
#
# Number  Start (sector)    End (sector)  Size       Name
#    1            2048            4095   1024.0 KiB  xloader
#    2            4096           12287   4.0 MiB     bootloader
#    3           12288          143359   64.0 MiB    boot
#    4          143360          274431   64.0 MiB    recovery
#    5          274432         4468735   2.0 GiB     system
#    6         4468736         5517311   512.0 MiB   vendor
#    7         5517312        61071326   26.5 GiB    userdata

# Kiểm tra từng partition
adb shell cat /proc/partitions
adb shell ls -la /dev/block/by-name/
# lrwxrwxrwx system → /dev/block/mmcblk0p5
# lrwxrwxrwx boot   → /dev/block/mmcblk0p3
```

### 8.2 Kiểm tra Hyper Flash map từ U-Boot

```
U-Boot console:
=> flinfo

Flash: ... HyperFlash
  Size: 128 MB in 256 Sectors
  Sector Start Addresses:
    08000000    08040000    08080000    080C0000
    ...
  Sector Size: 256 KB

=> iminfo 0x08040000    # Kiểm tra image tại địa chỉ BL2
   Image Name:   ATF BL2
   Created:      2024-01-15  10:30:00 UTC
   Load Address: 0xe6304000
   Entry Point:  0xe6304000
```

### 8.3 Kiểm tra xem Flash có data hợp lệ không

```bash
# Đọc 16 bytes đầu của từng vùng Flash (qua /dev/mem trong U-Boot)
# BL2 tại 0x08040000 (Hyper Flash mapped tại 0x08000000)
md.b 0x08040000 16
# Output:
# 08040000: aa 64 01 00 00 40 30 e6 xx xx ...  ← BL2 header
# Nếu ra: ff ff ff ff ff ff ff ff             ← Vùng trống (đã erase, chưa ghi)
# Nếu ra: 00 00 00 00 00 00 00 00             ← Lỗi (ghi AND vào vùng đã có data)
```

---

## 9. Tóm tắt: Ai quy định địa chỉ ở bước nào?

```
Giai đoạn          Quyết định bởi              Kết quả
─────────────────────────────────────────────────────────────────
SoC Design         Chip architect Renesas       Boot ROM biết IPL ở Flash offset 0
                   (cố định trong silicon)

Platform Design    BSP/ATF engineer             ATF platform.mk: BL2/BL31 offsets
                   (trong source code)           FlashWriter script: địa chỉ Hyper Flash

Android Build      Android Build engineer       BoardConfig.mk: partition sizes
                   (trong build config)          partition-table.img: GPT layout

Factory Flash      Manufacturing engineer       flashall.sh: thứ tự flash, tên file
                   (trong production script)     android-info.txt: file↔partition map

OTA Update         OTA system                   update_engine: delta patch per partition
                   (runtime, tự động)            AVB: verify hash sau khi flash
```

---

## 10. Bảo vệ chống flash sai — các cơ chế an toàn

```
1. AVB (Android Verified Boot):
   Sau mỗi lần flash, khi boot AVB đọc dm-verity hash table
   → Nếu data không khớp hash → boot loop hoặc fallback

2. Fastboot getvar:
   fastboot getvar partition-type:system
   # ext4 → đúng type
   # raw  → sai, cần đặt lại

3. Rollback protection (eMMC RPMB):
   Mỗi flash ghi counter vào RPMB
   → Không thể rollback về firmware cũ sau khi đã flash mới

4. FlashWriter verify:
   Sau khi ghi, FlashWriter đọc lại và compare CRC
   → Báo lỗi nếu verify fail
```
