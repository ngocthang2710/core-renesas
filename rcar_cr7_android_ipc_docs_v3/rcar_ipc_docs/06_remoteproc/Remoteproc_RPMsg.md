# Remoteproc & RPMsg — Boot và Transport Layer cho CR7

## 1. Remoteproc: Quản lý vòng đời CR7

**Remoteproc** là Linux framework để:
- Load firmware CR7 từ Android file system
- Boot / Stop CR7
- Phát hiện crash (coredump)
- Cung cấp transport layer qua virtio (RPMsg)

```
Android init
    │
    ▼
/sys/class/remoteproc/remoteproc0/state = "start"
    │
    ▼
Linux Remoteproc Core (remoteproc.ko)
    │  load firmware từ /vendor/firmware/cr7.elf
    ▼
rcar_rproc driver (rcar-remoteproc.ko)
    │  parse ELF, copy sections vào CR7 SRAM
    │  release reset của CR7
    ▼
CR7 starts executing
    │
    ▼
CR7 sends resource table → Linux setup virtio/RPMsg
```

---

## 2. CR7 Firmware ELF — Resource Table

CR7 firmware phải embed **resource table** để remoteproc biết cần cấp phát vùng nhớ nào
và setup virtio ring nào.

```c
/* r7fw/src/resource_table.c */

#include <remoteproc.h>

/* Resource table được embed vào ELF section ".resource_table" */
struct cr7_resource_table {
    struct resource_table hdr;
    uint32_t              offset[2];        /* 2 resources */

    /* Resource 0: Carve-out vùng code/data */
    struct fw_rsc_carveout code_mem;

    /* Resource 1: VirtIO device cho RPMsg */
    struct fw_rsc_vdev     vdev;
    struct fw_rsc_vdev_vring vring[2];      /* TX + RX */
} __attribute__((packed));

/* Đặt trong section đặc biệt */
__attribute__((section(".resource_table")))
struct cr7_resource_table cr7_rsc_table = {
    .hdr = {
        .ver      = 1,
        .num      = 2,
        .reserved = { 0 },
    },
    .offset = { offsetof(struct cr7_resource_table, code_mem),
                offsetof(struct cr7_resource_table, vdev) },

    /* Carve-out: 1MB cho CR7 code */
    .code_mem = {
        .type   = RSC_CARVEOUT,
        .da     = 0x48000000,   /* Device address (CR7 view) */
        .pa     = 0x48000000,   /* Physical address */
        .len    = 0x100000,     /* 1 MB */
        .flags  = 0,
        .name   = "CR7_CODE",
    },

    /* VirtIO RPMsg device */
    .vdev = {
        .type        = RSC_VDEV,
        .id          = VIRTIO_ID_RPMSG,
        .notifyid    = 0,
        .dfeatures   = 1,
        .num_of_vrings = 2,
    },
    .vring[0] = {   /* CA→CR7 vring (TX from CA view) */
        .da      = 0x47FE0000,
        .align   = 4096,
        .num     = 16,
        .notifyid = 0,
    },
    .vring[1] = {   /* CR7→CA vring (RX from CA view) */
        .da      = 0x47FF0000,
        .align   = 4096,
        .num     = 16,
        .notifyid = 1,
    },
};
```

---

## 3. Linux Remoteproc Driver

### DTS
```dts
/* arch/arm64/boot/dts/renesas/r8a7795.dtsi */
cr7_rproc: remoteproc@0 {
    compatible = "renesas,rcar-cr7-rproc";
    reg = <0 0xE6180000 0 0x10000>;  /* Reset controller */
    memory-region = <&cr7_fw_region>, <&cr7_ipc_region>;
    firmware-name = "cr7_firmware.elf";
    mboxes = <&mfis 0>, <&mfis 1>;  /* Dùng MFIS làm kick mechanism */
    mbox-names = "tx", "rx";
    power-domains = <&sysc R8A7795_PD_CR7>;
    resets = <&cpg 222>;
};
```

### Driver: `drivers/remoteproc/rcar_rproc.c`
```c
#include <linux/remoteproc.h>
#include <linux/mailbox_client.h>

struct rcar_cr7_rproc {
    struct rproc         *rproc;
    struct mbox_client    mbox_cl;
    struct mbox_chan     *mbox_tx;   /* MFIS channel: CA→CR7 kick */
    struct mbox_chan     *mbox_rx;   /* MFIS channel: CR7→CA kick */
    void __iomem         *reset_base;
};

/* Kick CR7 khi có dữ liệu mới trên vring */
static void rcar_rproc_kick(struct rproc *rproc, int vqid)
{
    struct rcar_cr7_rproc *cr7 = rproc->priv;
    uint32_t kick_msg = (uint32_t)vqid;

    /* Dùng MFIS để notify CR7 có virtqueue pending */
    mbox_send_message(cr7->mbox_tx, &kick_msg);
}

/* Callback khi CR7 kick CA (có dữ liệu trên vring) */
static void rcar_mbox_rx_callback(struct mbox_client *cl, void *data)
{
    struct rcar_cr7_rproc *cr7 = container_of(cl, struct rcar_cr7_rproc, mbox_cl);
    uint32_t vqid = *(uint32_t *)data;

    /* Notify remoteproc core → xử lý RPMsg */
    rproc_vq_interrupt(cr7->rproc, vqid);
}

/* Boot CR7: release reset */
static int rcar_rproc_start(struct rproc *rproc)
{
    struct rcar_cr7_rproc *cr7 = rproc->priv;

    /* Release CR7 reset via CPG */
    writel(0x0, cr7->reset_base + CPG_CR7_RESET);

    dev_info(&rproc->dev, "CR7 boot initiated\n");
    return 0;
}

/* Stop CR7: assert reset */
static int rcar_rproc_stop(struct rproc *rproc)
{
    struct rcar_cr7_rproc *cr7 = rproc->priv;
    writel(0x1, cr7->reset_base + CPG_CR7_RESET);
    return 0;
}

static const struct rproc_ops rcar_cr7_ops = {
    .start        = rcar_rproc_start,
    .stop         = rcar_rproc_stop,
    .kick         = rcar_rproc_kick,
    .get_boot_addr = rcar_rproc_get_boot_addr,
};

static int rcar_rproc_probe(struct platform_device *pdev)
{
    struct rcar_cr7_rproc *cr7;
    struct rproc *rproc;
    int ret;

    rproc = rproc_alloc(&pdev->dev, dev_name(&pdev->dev),
                        &rcar_cr7_ops, "cr7_firmware.elf",
                        sizeof(*cr7));
    if (!rproc)
        return -ENOMEM;

    cr7 = rproc->priv;
    cr7->rproc = rproc;

    /* Setup MFIS mailbox */
    cr7->mbox_cl.dev        = &pdev->dev;
    cr7->mbox_cl.rx_callback = rcar_mbox_rx_callback;
    cr7->mbox_tx = mbox_request_channel_byname(&cr7->mbox_cl, "tx");
    cr7->mbox_rx = mbox_request_channel_byname(&cr7->mbox_cl, "rx");

    ret = rproc_add(rproc);
    if (ret) {
        rproc_free(rproc);
        return ret;
    }

    platform_set_drvdata(pdev, rproc);
    dev_info(&pdev->dev, "R-Car CR7 remoteproc registered\n");
    return 0;
}
```

---

## 4. RPMsg — Messaging trên virtio transport

Sau khi remoteproc boot CR7 thành công, **RPMsg** cung cấp channel-based messaging
trừu tượng hóa trên virtio ring buffers.

### Linux RPMsg driver (channel endpoint)
```c
/* drivers/rpmsg/rcar_rpmsg_audio.c */

#include <linux/rpmsg.h>

#define RPMSG_AUDIO_CHANNEL  "rpmsg-audio"

struct rcar_rpmsg_audio {
    struct rpmsg_device *rpdev;
    struct mutex         lock;
};

/* Nhận message từ CR7 qua RPMsg */
static int rcar_rpmsg_audio_cb(struct rpmsg_device *rpdev,
                                void *data, int len,
                                void *priv, u32 src)
{
    struct ipc_msg_frame *msg = data;

    switch (msg->type) {
        case IPC_MSG_PCM_DATA:
            /* forward PCM data lên AudioFlinger */
            audio_hal_receive_pcm(msg->payload, msg->len);
            break;

        case IPC_MSG_STATUS:
            pr_info("rpmsg-audio: CR7 status=0x%04x\n",
                    *(uint16_t *)msg->payload);
            break;

        default:
            pr_warn("rpmsg-audio: unknown msg type=0x%04x\n", msg->type);
    }
    return 0;
}

/* Gửi message sang CR7 qua RPMsg */
int rcar_rpmsg_audio_send(uint16_t type, const void *payload, uint16_t len)
{
    struct rcar_rpmsg_audio *ctx = /* get context */;
    struct ipc_msg_frame *frame;
    uint8_t buf[256];

    frame = (struct ipc_msg_frame *)buf;
    frame->type = type;
    frame->len  = len;
    if (payload) memcpy(frame->payload, payload, len);

    return rpmsg_send(ctx->rpdev->ept, buf, sizeof(*frame) + len);
}

static struct rpmsg_driver rcar_rpmsg_audio_driver = {
    .drv.name = KBUILD_MODNAME,
    .id_table = rcar_rpmsg_audio_id_table,
    .probe    = rcar_rpmsg_audio_probe,
    .callback = rcar_rpmsg_audio_cb,
};
```

---

## 5. Android: Load firmware CR7 khi boot

```bash
# /vendor/etc/init/cr7.rc

on property:vendor.cr7.boot=1
    write /sys/class/remoteproc/remoteproc0/firmware cr7_firmware.elf
    write /sys/class/remoteproc/remoteproc0/state start

on property:vendor.cr7.boot=0
    write /sys/class/remoteproc/remoteproc0/state stop
```

```java
// vendor/renesas/CarService/src/CR7Manager.java
public class CR7Manager {
    private static final String RPROC_STATE =
        "/sys/class/remoteproc/remoteproc0/state";

    public void bootCR7() {
        try {
            FileWriter fw = new FileWriter(RPROC_STATE);
            fw.write("start");
            fw.close();
            Log.i(TAG, "CR7 boot command sent");
        } catch (IOException e) {
            Log.e(TAG, "Failed to boot CR7: " + e.getMessage());
        }
    }
}
```

---

## 6. Log nhận biết Remoteproc / RPMsg

### Boot sequence
```bash
adb shell dmesg | grep -i "remoteproc\|rproc\|cr7"

# [    2.100] rcar-cr7-rproc: R-Car CR7 remoteproc registered
# [    4.230] remoteproc remoteproc0: powering up cr7
# [    4.231] remoteproc remoteproc0: Booting fw image cr7_firmware.elf, size 524288
# [    4.240] remoteproc remoteproc0: cr7 is now up
# [    4.241] virtio_rpmsg_bus virtio0: rpmsg host is online
# [    4.242] rpmsg_audio virtio0.rpmsg-audio.-1.0: probing rpmsg-audio channel
```

### RPMsg runtime
```bash
adb shell dmesg | grep -i "rpmsg"

# [  12.345] rpmsg-audio: CR7 status=0x0001 (READY)
# [  15.001] rpmsg-audio: received PCM frame len=1024 from CR7
```

### Crash detection
```bash
adb shell dmesg | grep -i "remoteproc.*crash\|rproc.*error"

# [  99.999] remoteproc remoteproc0: crash detected in cr7!
# [  100.00] remoteproc remoteproc0: collecting dump
# → Coredump ở /sys/class/remoteproc/remoteproc0/coredump
```

### Kiểm tra trạng thái
```bash
adb shell cat /sys/class/remoteproc/remoteproc0/state
# running

adb shell cat /sys/class/remoteproc/remoteproc0/firmware
# cr7_firmware.elf

# Liệt kê RPMsg channels active
adb shell ls /sys/bus/rpmsg/devices/
# virtio0.rpmsg-audio.-1.0
# virtio0.rpmsg-can.-1.1
```
