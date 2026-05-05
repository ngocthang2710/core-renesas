# Shared Memory — Data Plane IPC giữa CR7 và Android

## 1. Tổng quan

Shared Memory là cơ chế truyền **dữ liệu lớn** (PCM audio buffer, CAN frames, telemetry)
giữa CR7 và CA57. MFIS chỉ làm tín hiệu "có dữ liệu mới", còn payload thực tế đi qua Shared Memory.

```
MFIS = "chuông cửa" (interrupt/signal)
Shared Memory = "hộp thư" (data payload)
```

---

## 2. Kiến trúc bộ nhớ

```
Physical Memory Map (ví dụ R-Car H3):
┌─────────────────────────────────────┐  0x47FFFFFF
│        Shared SRAM (512 KB)         │
│                                     │
│  [0x000] IPC Control Block          │ ← magic, version, sequence
│  [0x040] CR7 → CA Ring Buffer Hdr   │ ← write_idx, read_idx, size
│  [0x080] CA → CR7 Ring Buffer Hdr   │
│  [0x100] CR7→CA Data Region (256KB) │ ← PCM, status, CAN frames
│  [0x40100] CA→CR7 Data (128KB)      │ ← commands, config
└─────────────────────────────────────┘  0x47FC0000

Ghi chú: Địa chỉ cụ thể phụ thuộc BSP và memory map của board.
         Xem linker script CR7 và DTS carve-out trên CA.
```

---

## 3. Layout IPC Control Block

```c
/* Chia sẻ giữa CR7 firmware và Linux driver */
/* File: include/rcar_ipc_shm.h */

#define IPC_SHM_MAGIC   0xCAFE1234U
#define IPC_SHM_VERSION 0x0001U

/* Header đặt ở đầu shared memory */
struct ipc_shm_header {
    uint32_t magic;         /* IPC_SHM_MAGIC */
    uint32_t version;       /* IPC_SHM_VERSION */
    uint32_t cr7_ready;     /* CR7 set = 1 khi sẵn sàng */
    uint32_t ca_ready;      /* CA set = 1 khi sẵn sàng */
    uint32_t reserved[4];
} __attribute__((packed));

/* Ring buffer descriptor */
struct ipc_ring_desc {
    uint32_t base_offset;   /* Offset từ đầu shared mem */
    uint32_t size;          /* Kích thước vùng data (bytes) */
    volatile uint32_t write_idx;  /* Producer tăng */
    volatile uint32_t read_idx;   /* Consumer tăng */
    uint32_t reserved[4];
} __attribute__((packed));

/* Message frame trong ring buffer */
struct ipc_msg_frame {
    uint16_t type;          /* Loại message (xem enum bên dưới) */
    uint16_t len;           /* Độ dài payload (bytes) */
    uint32_t seq;           /* Sequence number */
    uint32_t timestamp_us;  /* Timestamp từ CR7 */
    uint8_t  payload[0];    /* Dữ liệu thực tế (flexible array) */
} __attribute__((packed));

/* Message types */
enum ipc_msg_type {
    IPC_MSG_PCM_DATA      = 0x0001,  /* Audio PCM frame */
    IPC_MSG_CAN_FRAME     = 0x0002,  /* CAN raw frame */
    IPC_MSG_STATUS        = 0x0010,  /* CR7 health status */
    IPC_MSG_ERROR         = 0x0011,  /* Error report */
    IPC_MSG_AUDIO_ROUTE   = 0x0020,  /* Routing change notify */
    IPC_MSG_AUDIO_VOLUME  = 0x0021,  /* Volume change */
};
```

---

## 4. DTS khai báo Carve-out (CA57 side)

```dts
/* arch/arm64/boot/dts/renesas/r8a7795-salvator-xs.dts */

/ {
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;

        /* Shared SRAM với CR7 — không được Linux allocate */
        cr7_ipc_region: cr7-ipc@47fc0000 {
            compatible = "shared-dma-pool";
            reg = <0x0 0x47fc0000 0x0 0x40000>;  /* 256 KB */
            no-map;                               /* Không map vào page allocator */
        };

        /* CR7 firmware load region */
        cr7_fw_region: cr7-fw@48000000 {
            compatible = "shared-dma-pool";
            reg = <0x0 0x48000000 0x0 0x100000>; /* 1 MB cho firmware */
            no-map;
        };
    };

    /* Remoteproc node tham chiếu vùng này */
    cr7_rproc: cr7-rproc {
        compatible = "renesas,rcar-cr7-rproc";
        memory-region = <&cr7_fw_region>, <&cr7_ipc_region>;
        /* ... */
    };
};
```

---

## 5. Linux Kernel Driver — Shared Memory Access

```c
/* drivers/soc/renesas/rcar-cr7-shm.c */

#include <linux/io.h>
#include <linux/platform_device.h>
#include <linux/of_reserved_mem.h>

#define SHM_PHYS_BASE  0x47FC0000UL
#define SHM_SIZE       0x40000UL    /* 256 KB */

struct rcar_cr7_shm {
    void __iomem              *base;        /* Kernel virtual address */
    struct ipc_shm_header     *hdr;
    struct ipc_ring_desc      *cr7_to_ca;  /* CR7→CA ring */
    struct ipc_ring_desc      *ca_to_cr7;  /* CA→CR7 ring */
    void                      *data_region;
    struct mutex               lock;
};

static struct rcar_cr7_shm *g_shm;

int rcar_shm_init(struct platform_device *pdev)
{
    struct rcar_cr7_shm *shm;

    shm = devm_kzalloc(&pdev->dev, sizeof(*shm), GFP_KERNEL);
    if (!shm)
        return -ENOMEM;

    /* Map shared SRAM vào kernel address space */
    shm->base = devm_ioremap(&pdev->dev, SHM_PHYS_BASE, SHM_SIZE);
    if (!shm->base) {
        dev_err(&pdev->dev, "Failed to ioremap shared memory\n");
        return -ENOMEM;
    }

    /* Setup pointers tới các vùng cố định */
    shm->hdr       = (struct ipc_shm_header *)(shm->base + 0x000);
    shm->cr7_to_ca = (struct ipc_ring_desc  *)(shm->base + 0x040);
    shm->ca_to_cr7 = (struct ipc_ring_desc  *)(shm->base + 0x080);
    shm->data_region = shm->base + 0x100;

    mutex_init(&shm->lock);

    /* Chờ CR7 ready (set bởi CR7 sau khi boot xong) */
    dev_info(&pdev->dev, "Waiting for CR7 ready signal...\n");
    while (readl(&shm->hdr->cr7_ready) != 1) {
        msleep(10);
    }
    dev_info(&pdev->dev, "CR7 is ready, IPC shared memory initialized\n");

    /* Báo CA ready cho CR7 biết */
    writel(1, &shm->hdr->ca_ready);

    /* Verify magic */
    if (readl(&shm->hdr->magic) != IPC_SHM_MAGIC) {
        dev_err(&pdev->dev, "Invalid shared memory magic: 0x%08x\n",
                readl(&shm->hdr->magic));
        return -EIO;
    }

    g_shm = shm;
    return 0;
}

/* Đọc message từ CR7 (gọi từ MFIS ISR sau khi nhận interrupt) */
int rcar_shm_read_cr7_msg(struct ipc_msg_frame *out_frame, size_t max_size)
{
    struct ipc_ring_desc *ring = g_shm->cr7_to_ca;
    uint32_t write_idx, read_idx;
    void *data_base;
    struct ipc_msg_frame *frame;

    write_idx = readl(&ring->write_idx);
    read_idx  = readl(&ring->read_idx);

    if (write_idx == read_idx)
        return 0;  /* Ring rỗng */

    data_base = g_shm->data_region + ring->base_offset;
    frame     = data_base + (read_idx % ring->size);

    if (frame->len > max_size)
        return -EMSGSIZE;

    memcpy_fromio(out_frame, frame, sizeof(*frame) + frame->len);

    /* Advance read index */
    writel(read_idx + 1, &ring->read_idx);

    return frame->len;
}

/* Gửi message lên CR7 qua ring buffer */
int rcar_shm_write_ca_msg(uint16_t type, const void *payload, uint16_t len)
{
    struct ipc_ring_desc *ring;
    struct ipc_msg_frame *frame;
    uint32_t write_idx;
    void *data_base;

    if (!g_shm)
        return -ENODEV;

    ring      = g_shm->ca_to_cr7;
    write_idx = readl(&ring->write_idx);
    data_base = g_shm->data_region + ring->base_offset;
    frame     = data_base + (write_idx % ring->size);

    frame->type = type;
    frame->len  = len;
    frame->seq  = write_idx;

    if (payload && len > 0)
        memcpy_toio(frame->payload, payload, len);

    /* Advance write index — CR7 sẽ thấy qua memory read */
    writel(write_idx + 1, &ring->write_idx);

    return 0;
}
```

---

## 6. CR7 Firmware — Shared Memory Side

```c
/* r7fw/src/ipc/shared_mem.c */

#define SHM_BASE     0x47FC0000UL

static volatile struct ipc_shm_header  *shm_hdr;
static volatile struct ipc_ring_desc   *cr7_to_ca_ring;
static volatile struct ipc_ring_desc   *ca_to_cr7_ring;

void SharedMem_Init(void)
{
    shm_hdr        = (struct ipc_shm_header  *)(SHM_BASE + 0x000);
    cr7_to_ca_ring = (struct ipc_ring_desc   *)(SHM_BASE + 0x040);
    ca_to_cr7_ring = (struct ipc_ring_desc   *)(SHM_BASE + 0x080);

    /* Khởi tạo header */
    shm_hdr->magic   = IPC_SHM_MAGIC;
    shm_hdr->version = IPC_SHM_VERSION;

    /* Setup ring buffer descriptors */
    cr7_to_ca_ring->base_offset = 0x100;
    cr7_to_ca_ring->size        = 0x10000; /* 64 KB */
    cr7_to_ca_ring->write_idx   = 0;
    cr7_to_ca_ring->read_idx    = 0;

    ca_to_cr7_ring->base_offset = 0x10100;
    ca_to_cr7_ring->size        = 0x8000;  /* 32 KB */
    ca_to_cr7_ring->write_idx   = 0;
    ca_to_cr7_ring->read_idx    = 0;

    /* Barrier đảm bảo CA thấy data trước khi thấy cr7_ready */
    __DSB();

    /* Báo sẵn sàng cho CA */
    shm_hdr->cr7_ready = 1;
}

/* CR7 gửi PCM data lên CA (gọi sau khi mix xong) */
void SharedMem_SendPCM(const int16_t *pcm_buf, uint32_t num_frames)
{
    struct ipc_msg_frame *frame;
    uint32_t write_idx  = cr7_to_ca_ring->write_idx;
    void    *data_base  = (void *)(SHM_BASE + cr7_to_ca_ring->base_offset);
    uint16_t payload_sz = num_frames * sizeof(int16_t) * 2; /* stereo */

    frame = (struct ipc_msg_frame *)(data_base + (write_idx % cr7_to_ca_ring->size));
    frame->type         = IPC_MSG_PCM_DATA;
    frame->len          = payload_sz;
    frame->timestamp_us = Timer_GetUs();

    memcpy(frame->payload, pcm_buf, payload_sz);

    __DSB();  /* Data barrier trước khi tăng index */
    cr7_to_ca_ring->write_idx = write_idx + 1;

    /* Trigger MFIS interrupt để CA biết có data mới */
    MFIS_TriggerCA();
}
```

---

## 7. Log và Debug

### Kernel: Kiểm tra shared memory init
```bash
adb shell dmesg | grep -i "cr7\|shared\|ipc"

# Mong đợi:
# [    3.123] rcar-cr7-shm: Waiting for CR7 ready signal...
# [    3.456] rcar-cr7-shm: CR7 is ready, IPC shared memory initialized
# [    3.457] rcar-cr7-shm: magic=0xcafe1234 version=0x0001
```

### Kiểm tra vùng nhớ raw từ adb
```bash
# Đọc 64 bytes đầu của shared SRAM
adb shell devmem2 0x47FC0000 w

# Hoặc dùng /dev/mem (nếu CONFIG_STRICT_DEVMEM=n)
adb shell "dd if=/dev/mem bs=4 count=16 skip=$((0x47FC0000/4)) 2>/dev/null | xxd"

# Kết quả:
# 00000000: 3412feca 01000000 01000000 01000000  ...
#            ^ magic  ^ version ^ cr7_ready ^ ca_ready
```

### Kiểm tra ring buffer stats
```bash
# Nếu có debugfs entry (tùy BSP)
adb shell cat /sys/kernel/debug/rcar-cr7-shm/ring_stats

# Kết quả mong đợi:
# cr7_to_ca: write=1245 read=1245 (in sync)
# ca_to_cr7: write=32 read=32
```

### Phát hiện vấn đề
```bash
# Ring buffer bị stuck (write != read lâu)
adb shell dmesg | grep "rcar-cr7-shm.*stuck\|overflow\|timeout"

# Memory mapping check
adb shell cat /proc/iomem | grep -i "47fc"
# 47fc0000-47ffffff : cr7-ipc (reserved)
```
