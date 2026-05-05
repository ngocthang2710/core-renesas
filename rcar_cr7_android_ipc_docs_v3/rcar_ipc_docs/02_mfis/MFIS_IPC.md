# MFIS — Message FIFO Inter-processor Signaling

## 1. Tổng quan

**MFIS (Message FIFO Inter-processor Signaling)** là cơ chế IPC **phần cứng native** của Renesas R-Car,
cho phép CA57 (Linux/Android) và CR7 (RTOS) gửi tín hiệu interrupt và message nhỏ cho nhau.

- Không cần shared memory để hoạt động (self-contained)
- Latency cực thấp: < 1 µs
- Message size: 32-bit per register (ASMR0–ASMR7)
- Hai chiều độc lập: CA→CR7 và CR7→CA

---

## 2. Cơ chế hoạt động

```
CA57 (Linux)                                CR7 (FreeRTOS)
     │                                           │
     │  1. writel(data, MFIS_ASMR0)              │
     │  2. writel(1, MFIS_ASIMR)  ──IRQ─────────►│
     │                                           │  3. ISR: đọc MFIS_ASMR0
     │                                           │  4. process_command(data)
     │◄─────────────────────────IRQ──────────────│  5. writel(reply, MFIS_ASMR1)
     │  6. ISR: đọc MFIS_ASMR1                  │  6. trigger CA interrupt
     │  7. notify userspace (via misc dev)        │
```

---

## 3. Register Map (R8A7795)

| Register | Offset | Mô tả |
|----------|--------|-------|
| ASIMR    | 0x000  | Interrupt Mask Register (CA→CR7 trigger) |
| ASMR0    | 0x010  | Message Register 0 (payload chính) |
| ASMR1–7  | 0x014–0x02C | Message Register 1–7 |
| ASSSR    | 0x100  | Status/Source Register |
| ASIER    | 0x104  | Interrupt Enable Register |

---

## 4. Linux Kernel Driver

### 4.1 DTS khai báo

```dts
/* arch/arm64/boot/dts/renesas/r8a7795.dtsi */
mfis: mfis@e6260000 {
    compatible = "renesas,mfis-r8a7795";
    reg = <0 0xe6260000 0 0x400>;
    interrupts = <GIC_SPI 180 IRQ_TYPE_LEVEL_HIGH>,  /* CA←CR7 */
                 <GIC_SPI 181 IRQ_TYPE_LEVEL_HIGH>;  /* CA←CR7 channel 1 */
    clocks = <&cpg CPG_MOD 213>;
    power-domains = <&sysc R8A7795_PD_ALWAYS_ON>;
    #mbox-cells = <1>;
};
```

### 4.2 Driver source: `drivers/soc/renesas/rcar-mfis.c`

```c
#include <linux/io.h>
#include <linux/irq.h>
#include <linux/platform_device.h>
#include <linux/miscdevice.h>
#include <linux/interrupt.h>

/* Register offsets */
#define MFIS_ASIMR   0x000
#define MFIS_ASMR0   0x010
#define MFIS_ASMR1   0x014
#define MFIS_ASSSR   0x100
#define MFIS_ASIER   0x104

struct rcar_mfis {
    void __iomem    *base;
    int              irq;
    spinlock_t       lock;
    wait_queue_head_t wq;
    u32              rx_msg;
    bool             msg_pending;
    struct miscdevice miscdev;
};

/* ---- ISR: CA nhận interrupt từ CR7 ---- */
static irqreturn_t mfis_isr(int irq, void *dev_id)
{
    struct rcar_mfis *mfis = dev_id;
    unsigned long flags;

    spin_lock_irqsave(&mfis->lock, flags);

    /* Đọc message từ CR7 */
    mfis->rx_msg = readl(mfis->base + MFIS_ASMR1);
    mfis->msg_pending = true;

    /* Clear interrupt status */
    writel(0, mfis->base + MFIS_ASSSR);

    spin_unlock_irqrestore(&mfis->lock, flags);

    /* Wake up userspace reader */
    wake_up_interruptible(&mfis->wq);

    pr_debug("rcar-mfis: received msg=0x%08x from CR7\n", mfis->rx_msg);
    return IRQ_HANDLED;
}

/* ---- Gửi message lên CR7 từ Linux ---- */
static ssize_t mfis_write(struct file *filp, const char __user *buf,
                          size_t count, loff_t *ppos)
{
    struct rcar_mfis *mfis = filp->private_data;
    u32 msg;
    unsigned long flags;

    if (count < sizeof(u32))
        return -EINVAL;

    if (copy_from_user(&msg, buf, sizeof(u32)))
        return -EFAULT;

    spin_lock_irqsave(&mfis->lock, flags);

    /* Ghi payload */
    writel(msg, mfis->base + MFIS_ASMR0);

    /* Trigger interrupt sang CR7 */
    writel(1, mfis->base + MFIS_ASIMR);

    spin_unlock_irqrestore(&mfis->lock, flags);

    pr_debug("rcar-mfis: sent msg=0x%08x to CR7\n", msg);
    return sizeof(u32);
}

/* ---- Userspace đọc reply từ CR7 ---- */
static ssize_t mfis_read(struct file *filp, char __user *buf,
                         size_t count, loff_t *ppos)
{
    struct rcar_mfis *mfis = filp->private_data;
    unsigned long flags;
    u32 msg;
    int ret;

    ret = wait_event_interruptible(mfis->wq, mfis->msg_pending);
    if (ret)
        return ret;

    spin_lock_irqsave(&mfis->lock, flags);
    msg = mfis->rx_msg;
    mfis->msg_pending = false;
    spin_unlock_irqrestore(&mfis->lock, flags);

    if (copy_to_user(buf, &msg, sizeof(u32)))
        return -EFAULT;

    return sizeof(u32);
}

static const struct file_operations mfis_fops = {
    .owner   = THIS_MODULE,
    .open    = mfis_open,
    .read    = mfis_read,
    .write   = mfis_write,
    .release = mfis_release,
};

static int rcar_mfis_probe(struct platform_device *pdev)
{
    struct rcar_mfis *mfis;
    struct resource *res;
    int ret;

    mfis = devm_kzalloc(&pdev->dev, sizeof(*mfis), GFP_KERNEL);
    if (!mfis)
        return -ENOMEM;

    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    mfis->base = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(mfis->base))
        return PTR_ERR(mfis->base);

    mfis->irq = platform_get_irq(pdev, 0);
    ret = devm_request_irq(&pdev->dev, mfis->irq, mfis_isr,
                           IRQF_SHARED, "rcar-mfis", mfis);
    if (ret)
        return ret;

    spin_lock_init(&mfis->lock);
    init_waitqueue_head(&mfis->wq);

    /* Enable IRQ từ CR7 */
    writel(0x1, mfis->base + MFIS_ASIER);

    /* Đăng ký misc device: /dev/mfis */
    mfis->miscdev.minor  = MISC_DYNAMIC_MINOR;
    mfis->miscdev.name   = "mfis";
    mfis->miscdev.fops   = &mfis_fops;
    ret = misc_register(&mfis->miscdev);
    if (ret)
        return ret;

    platform_set_drvdata(pdev, mfis);
    dev_info(&pdev->dev, "MFIS IPC driver ready\n");
    return 0;
}

static const struct of_device_id rcar_mfis_of_match[] = {
    { .compatible = "renesas,mfis-r8a7795" },
    { .compatible = "renesas,mfis-r8a7796" },
    { }
};

static struct platform_driver rcar_mfis_driver = {
    .probe  = rcar_mfis_probe,
    .remove = rcar_mfis_remove,
    .driver = {
        .name           = "rcar-mfis",
        .of_match_table = rcar_mfis_of_match,
    },
};
module_platform_driver(rcar_mfis_driver);
```

---

## 5. CR7 Firmware Side (FreeRTOS)

```c
/* r7fw/src/ipc/mfis_handler.c */

#define MFIS_BASE    0xE6260000UL
#define MFIS_ASIMR   (*(volatile uint32_t *)(MFIS_BASE + 0x000))
#define MFIS_ASMR0   (*(volatile uint32_t *)(MFIS_BASE + 0x010))
#define MFIS_ASMR1   (*(volatile uint32_t *)(MFIS_BASE + 0x014))
#define MFIS_ASIER   (*(volatile uint32_t *)(MFIS_BASE + 0x104))

/* Command định nghĩa (chia sẻ với CA) */
#define CMD_AUDIO_START    0x0001
#define CMD_AUDIO_STOP     0x0002
#define CMD_CAN_FORWARD    0x0010
#define CMD_QUERY_STATUS   0x00FF

/* ISR xử lý interrupt từ CA57 */
void MFIS_CA_IRQHandler(void)
{
    uint32_t cmd = MFIS_ASMR0;     /* Đọc lệnh từ CA */
    uint32_t reply = 0xDEAD;

    switch (cmd) {
        case CMD_AUDIO_START:
            AudioMixer_Start();
            reply = 0x0001;  /* ACK */
            break;

        case CMD_AUDIO_STOP:
            AudioMixer_Stop();
            reply = 0x0002;
            break;

        case CMD_QUERY_STATUS:
            reply = System_GetHealthStatus();
            break;

        default:
            reply = 0xFFFF;  /* Unknown command */
            break;
    }

    /* Gửi reply ngược về CA */
    MFIS_ASMR1 = reply;

    /* Trigger interrupt CA */
    MFIS_ASIMR = (1 << 16);  /* bit 16: CR7→CA trigger */

    /* Clear own interrupt */
    /* (tùy chip variant — xem datasheet) */
}

/* Khởi tạo MFIS trên CR7 */
void MFIS_Init(void)
{
    /* Enable interrupt từ CA57 */
    MFIS_ASIER = 0x1;

    /* Đăng ký ISR với RTOS */
    R_INTC_RegistIntFunc(INTC_ID_MFIS, MFIS_CA_IRQHandler);
    R_INTC_SetPriority(INTC_ID_MFIS, 5);
    R_INTC_Enable(INTC_ID_MFIS);
}
```

---

## 6. Android Userspace Client

```c
/* vendor/renesas/hal/ipc/mfis_client.c */

#include <fcntl.h>
#include <unistd.h>
#include <stdint.h>

#define MFIS_DEV  "/dev/mfis"

int mfis_send_command(uint32_t cmd, uint32_t *reply)
{
    int fd = open(MFIS_DEV, O_RDWR);
    if (fd < 0) {
        ALOGE("mfis_client: failed to open %s: %s", MFIS_DEV, strerror(errno));
        return -1;
    }

    /* Gửi command sang CR7 */
    if (write(fd, &cmd, sizeof(cmd)) != sizeof(cmd)) {
        ALOGE("mfis_client: write failed");
        close(fd);
        return -1;
    }

    /* Chờ reply từ CR7 (blocking) */
    if (read(fd, reply, sizeof(*reply)) != sizeof(*reply)) {
        ALOGE("mfis_client: read reply failed");
        close(fd);
        return -1;
    }

    ALOGD("mfis_client: cmd=0x%04x → reply=0x%04x", cmd, *reply);
    close(fd);
    return 0;
}
```

---

## 7. Log nhận biết MFIS

### Kernel boot log (dmesg)
```
[    2.341] rcar-mfis e6260000.mfis: MFIS IPC driver ready
[    2.342] rcar-mfis e6260000.mfis: IRQ 180 registered
```

### Runtime log (khi giao tiếp)
```bash
# Xem MFIS debug log
adb shell dmesg | grep -i "rcar-mfis"

# Kết quả mong đợi:
[  123.456] rcar-mfis: sent msg=0x00000001 to CR7
[  123.457] rcar-mfis: received msg=0x00000001 from CR7
```

### Kiểm tra device node
```bash
adb shell ls -la /dev/mfis
# crw------- 1 root root 10, 121 /dev/mfis

# Test thủ công gửi command 0x01 (CMD_AUDIO_START)
adb shell "printf '\x01\x00\x00\x00' > /dev/mfis"
```

### SELinux (nếu bị block)
```bash
adb shell dmesg | grep "avc.*mfis"
# avc: denied { read write } for comm="audioserver" name="mfis" ...
# → Cần thêm rule trong sepolicy
```

---

## 8. SEPolicy cho Android

```te
# vendor/renesas/sepolicy/vendor/audioserver.te
allow audioserver mfis_device:chr_file { read write open ioctl };

# file_contexts
/dev/mfis    u:object_r:mfis_device:s0
```
