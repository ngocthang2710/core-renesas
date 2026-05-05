# SCIF UART — Debug Console và Fallback IPC

## 1. Tổng quan

**SCIF (Serial Communication Interface with FIFO)** là UART controller của Renesas R-Car.
Trong context IPC với CR7:

- **Debug console**: CR7 in log ra SCIF, Android đọc qua `/dev/ttySCx`
- **Fallback IPC**: Khi MFIS/RPMsg chưa sẵn sàng, dùng UART để bootstrap
- **Factory/Test**: Giao tiếp với test tools qua serial port

---

## 2. DTS khai báo

```dts
/* arch/arm64/boot/dts/renesas/r8a7795.dtsi */

/* SCIF2 — thường dùng cho CR7 debug */
scif2: serial@e6e88000 {
    compatible = "renesas,scif-r8a7795",
                 "renesas,rcar-gen3-scif",
                 "renesas,scif";
    reg = <0 0xe6e88000 0 0x40>;
    interrupts = <GIC_SPI 164 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cpg CPG_MOD 310>,
             <&cpg CPG_CORE R8A7795_CLK_S3D1>,
             <&scif_clk>;
    clock-names = "fck", "brg_int", "scif_clk";
    power-domains = <&sysc R8A7795_PD_ALWAYS_ON>;
    resets = <&cpg 310>;
    status = "okay";
};
```

---

## 3. Sử dụng từ Android

### Đọc log CR7
```bash
# Mở serial port đọc CR7 console (115200 8N1)
adb shell stty -F /dev/ttySC2 115200 cs8 -cstopb -parenb raw
adb shell cat /dev/ttySC2

# Dùng minicom
adb shell minicom -D /dev/ttySC2 -b 115200 -o

# Capture log vào file
adb shell cat /dev/ttySC2 > /sdcard/cr7_log.txt &
```

### Gửi command đơn giản lên CR7
```bash
# Gửi chuỗi command ASCII (CR7 parse)
adb shell "echo 'CMD:AUDIO_START\r\n' > /dev/ttySC2"
adb shell "echo 'CMD:STATUS_QUERY\r\n' > /dev/ttySC2"
```

---

## 4. Linux Driver (sh-sci)

```c
/* drivers/tty/serial/sh-sci.c (upstream kernel) */

/* CR7 SCIF debug thường dùng existing sh-sci driver */
/* Không cần driver mới — chỉ cần DTS config đúng */

/* Từ userspace hoặc kernel module đọc/ghi: */

/* Kernel module gửi message qua UART tới CR7 */
struct file *tty;
mm_segment_t old_fs;
char buf[64];
int len;

tty = filp_open("/dev/ttySC2", O_RDWR | O_NOCTTY, 0);

old_fs = get_fs();
set_fs(KERNEL_DS);

len = snprintf(buf, sizeof(buf), "CMD:%04X\r\n", cmd_id);
kernel_write(tty, buf, len, &tty->f_pos);

set_fs(old_fs);
filp_close(tty, NULL);
```

---

## 5. CR7 UART Output (FreeRTOS)

```c
/* r7fw/src/debug/uart_log.c */

#define SCIF2_BASE   0xE6E88000UL
#define SCIF_FTDR    (*(volatile uint8_t  *)(SCIF2_BASE + 0x0C))  /* TX FIFO */
#define SCIF_FSR     (*(volatile uint16_t *)(SCIF2_BASE + 0x10))  /* Status */
#define SCIF_FSR_TDFE  (1 << 5)   /* TX FIFO Empty */

void UART_PutChar(char c)
{
    /* Chờ TX FIFO có chỗ */
    while (!(SCIF_FSR & SCIF_FSR_TDFE));
    SCIF_FTDR = (uint8_t)c;

    /* Clear TDFE flag */
    SCIF_FSR &= ~SCIF_FSR_TDFE;
}

void UART_Print(const char *str)
{
    while (*str) {
        if (*str == '\n')
            UART_PutChar('\r');
        UART_PutChar(*str++);
    }
}

/* Ví dụ log từ CR7 */
void AudioMixer_Start(void)
{
    UART_Print("[CR7][AUDIO] Mixer started\n");
    UART_Print("[CR7][AUDIO] Sample rate: 48000 Hz, Ch: 2\n");
    /* ... */
}
```

---

## 6. Log format nhận biết

### Trên Android shell (cat /dev/ttySC2)
```
[CR7][    0.001] FreeRTOS v10.4.0 booting...
[CR7][    0.010] SharedMem_Init: magic=0xcafe1234
[CR7][    0.011] MFIS_Init: ready
[CR7][    0.012] AudioService_Init: offered on 192.168.100.2:30490
[CR7][    0.013] System ready. Waiting for CA57...
[CR7][    5.001] CA ready signal received
[CR7][    5.002] IPC handshake complete
[CR7][   10.001] MFIS CMD received: 0x0001 (AUDIO_START)
[CR7][   10.002] AudioMixer started: 48kHz stereo
[CR7][   10.003] MFIS Reply sent: 0x0001 (ACK)
```

### Dùng để debug khi MFIS chưa hoạt động
```bash
# Scenario: MFIS driver không load được
# → Vẫn xem được CR7 status qua UART

adb shell cat /dev/ttySC2 | grep -i "error\|fail\|warn"
# [CR7][  0.015] MFIS_Init: ERROR - register access failed at 0xE6260000
# → biết ngay MFIS init fail trên CR7 side
```

---

## 7. SEPolicy cho UART access

```te
# vendor/renesas/sepolicy/vendor/hal_audio_default.te
allow hal_audio_default tty_device:chr_file { read write open };

# Hoặc tạo type riêng cho CR7 UART
type cr7_uart_device, dev_type;

# file_contexts
/dev/ttySC2   u:object_r:cr7_uart_device:s0

# allow
allow hal_audio_default cr7_uart_device:chr_file { read write open };
```
