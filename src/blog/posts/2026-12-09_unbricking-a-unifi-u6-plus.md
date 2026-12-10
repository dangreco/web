---
title: Unbricking a UniFi U6+ on four data lines
image: /assets/unbricking-a-unifi-u6-plus/thumbnail.png
tags:
  - post
---

Our apartment had a planned power outage. The notice went up days in advance,
the power went off on schedule, and it came back on schedule. Everything came
back with it except my UniFi U6+ access point, which apparently took the outage
as its cue to retire. The LED sat at solid white, the controller showed it as
disconnected, and holding the reset button did nothing.

I did this one with Claude Code. I handled everything physical: the PoE cable,
the serial adapter, and the decisions about what was allowed to touch the
device. Claude ran the commands, read the logs, dug through source code, and
wrote the scripts. I'll point out where I steered it along the way, because how
you direct an agent around real hardware turned out to matter as much as the
technical fix.

Under two hours later the AP was back on my network, adopted by the UniFi
controller and broadcasting all my Wi-Fi networks. It now runs OpenWrt on top of
a bootloader we patched and compiled that afternoon.

## Ethernet recovery went nowhere

Most UniFi APs have a TFTP recovery mode. You hold reset while powering on, the
AP shows up at `192.168.1.20`, and you push a firmware image to it. I plugged
the AP into my laptop through a PoE injector and asked Claude to check whether
TFTP would work.

It gave my laptop a static address on that subnet and probed the AP. Nothing
came back. No ping, no ARP reply, and the interface counters showed zero bytes
received even though the link was up.

I already had a hunch about why. Other people had been reporting bricked U6+
units after a power outage, and I pointed Claude at that. It found the reports
([one summary](https://borncity.com/blog/2026/04/21/ubiquiti-firmware-update-brickt-u6-devices/),
and a
[long OpenWrt forum thread](https://forum.openwrt.org/t/how-to-unbrick-unifi6-plus-ap-through-usb-to-serial-ttl/233103)).
It was the same story every time: a firmware update, a reboot, then solid white
forever. Most people blamed the eMMC, the small flash chip the AP boots from.

If the AP never got far enough to start its network stack, TFTP had nothing to
talk to. Claude's advice was to RMA it, but considering Survivor was on that
night, I had no option but to crack it open.

## Listening on the serial port

The U6+ board has four unlabeled UART pads. My USB to TTL adapter is a common
5-pin CP2102 board (`+5V`, `GND`, `RXD`, `TXD`, `3V3`), and I asked Claude which
pad was which. It found that UniFi boards use the same order (square pad 3.3 V,
then RX, TX, GND), and gave me multimeter checks to confirm it before I
committed to anything.

<figure>
<svg class="u6fig" viewBox="0 0 760 340" width="100%" role="img" aria-label="Wiring between the USB to TTL adapter and the U6+ serial pads">
<style>
.u6fig text{font-family:var(--font-sans);fill:var(--ink);font-size:14px}
.u6fig .mono{font-family:var(--font-mono);font-size:13px}
.u6fig .mute{fill:var(--ink-mute)}
.u6fig .small{font-size:12px}
.u6fig .title{font-weight:600;font-size:15px}
.u6fig .box{fill:var(--panel);stroke:var(--rule-strong);stroke-width:1.5}
.u6fig .hot{fill:var(--panel);stroke:var(--accent);stroke-width:2}
.u6fig .dim{opacity:.4}
.u6fig .pin{fill:var(--paper);stroke:var(--ink);stroke-width:1.5}
.u6fig .wire{fill:none;stroke:var(--ink);stroke-width:2}
.u6fig .later{fill:none;stroke:var(--accent);stroke-width:2;stroke-dasharray:6 5}
.u6fig .bad{fill:none;stroke:var(--accent);stroke-width:2;stroke-dasharray:6 5}
.u6fig .good{fill:none;stroke:var(--ink);stroke-width:2}
.u6fig .life{stroke:var(--rule-strong);stroke-width:1;stroke-dasharray:3 4}
.u6fig .head{fill:var(--ink)}
.u6fig .headacc{fill:var(--accent)}
.u6fig .acctext{fill:var(--accent)}
.u6fig .x{stroke:var(--accent);stroke-width:3}
</style>
<rect class="box" x="40" y="40" width="220" height="240" rx="6"/>
<text class="title" x="150" y="70" text-anchor="middle">USB to TTL adapter</text>
<text class="mute small" x="150" y="90" text-anchor="middle">CP2102, 3.3 V logic</text>
<text class="mono" x="244" y="124" text-anchor="end">+5V</text>
<text class="mono" x="244" y="154" text-anchor="end">GND</text>
<text class="mono" x="244" y="184" text-anchor="end">RXD</text>
<text class="mono" x="244" y="214" text-anchor="end">TXD</text>
<text class="mono" x="244" y="244" text-anchor="end">3V3</text>
<circle class="pin" cx="260" cy="120" r="5"/>
<circle class="pin" cx="260" cy="150" r="5"/>
<circle class="pin" cx="260" cy="180" r="5"/>
<circle class="pin" cx="260" cy="210" r="5"/>
<circle class="pin" cx="260" cy="240" r="5"/>
<text class="mute small" x="274" y="124">not connected</text>
<text class="mute small" x="274" y="244">not connected</text>
<rect class="box" x="500" y="60" width="220" height="210" rx="6"/>
<text class="title" x="610" y="90" text-anchor="middle">U6+ serial pads</text>
<text class="mute small" x="610" y="110" text-anchor="middle">no labels on the board</text>
<rect class="pin" x="495" y="135" width="10" height="10"/>
<circle class="pin" cx="500" cy="170" r="5"/>
<circle class="pin" cx="500" cy="200" r="5"/>
<circle class="pin" cx="500" cy="230" r="5"/>
<text class="mono" x="518" y="144">1  3V3 (square)</text>
<text class="mono" x="518" y="174">2  RX</text>
<text class="mono" x="518" y="204">3  TX</text>
<text class="mono" x="518" y="234">4  GND</text>
<path class="wire" d="M265 150 C380 150 380 230 495 230"/>
<path class="wire" d="M265 180 C380 180 380 200 495 200"/>
<path class="later" d="M265 210 C380 210 380 170 495 170"/>
<line class="wire" x1="60" y1="312" x2="100" y2="312"/>
<text class="small" x="110" y="316">enough to read the boot log</text>
<line class="later" x1="330" y1="312" x2="370" y2="312"/>
<text class="small" x="380" y="316">added later, to send commands</text>
</svg>
<figcaption>Two wires are enough to listen. The third lets the laptop talk back. The AP runs on PoE, so the adapter's power pins stay unconnected.</figcaption>
</figure>

Listening is safe: if you pick the wrong pad, you just see nothing. So I started
with only GND and the AP's TX line.

This is where I set the main rule for the rest of the session. Claude got ahead
of me and started a capture before the AP was even wired up. Harmless, since it
was only listening, but I told it to stop and not to start anything until I said
"go". From then on it would prepare every step, tell me exactly what to do with
the hardware, and then wait. When I said go, it started the capture and I
plugged in PoE:

```bash
stty -F /dev/ttyUSB0 115200 cs8 -cstopb -parenb raw -echo -crtscts clocal
timeout 180 cat /dev/ttyUSB0 | tr -d '\r' | tee u6-boot.log
```

The interesting part was at the very end:

```
F0: 102B 0000
...
Jump to BL

NOTICE:  BL2: v2.7(release):1.1.71
NOTICE:  BL2: Built : 11:23:21, Dec 30 2025
NOTICE:  EMI: Using DDR3 settings
NOTICE:  EMI: Detected DRAM size: 256MB
NOTICE:  EMI: complex R/W mem test passed
NOTICE:  CPU: MT7981 (1300MHz)
ERROR:   MSDC: CRC error occured while reading data with cmd=18, arg=0x3400
ERROR:   BL2: Failed to load image id 3 (-2)
```

And then nothing.

## Reading the boot log

The U6+ uses a MediaTek MT7981. When it powers on, it runs a chain of small
programs, and each one loads the next:

1. The **boot ROM** is burned into the chip and can't be changed. It loads BL2.
2. **BL2** sets up the RAM, then loads the next stage from the eMMC.
3. The **FIP** holds BL31 (secure firmware) and **U-Boot**, the real bootloader.
4. U-Boot loads the **Linux kernel**, which mounts the **root filesystem**.

So the boot ROM was fine, the RAM was fine, and BL2 ran. Then BL2 tried to read
the FIP from eMMC block `0x3400`, got a CRC error, and gave up. U-Boot never
started, which is why TFTP recovery couldn't work: that lives in U-Boot.

<figure>
<svg class="u6fig" viewBox="0 0 900 330" width="100%" role="img" aria-label="The MT7981 boot chain before and after the fix">
<defs>
<marker id="u6arrA" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<text class="title" x="20" y="40">Before: stock firmware 6.7.54</text>
<rect class="box" x="20" y="60" width="140" height="70" rx="6"/>
<text x="90" y="91" text-anchor="middle">Boot ROM</text>
<text class="mute small" x="90" y="111" text-anchor="middle">inside the SoC</text>
<rect class="box" x="200" y="60" width="140" height="70" rx="6"/>
<text x="270" y="91" text-anchor="middle">BL2</text>
<text class="mute small" x="270" y="111" text-anchor="middle">boot0, stock v2.7</text>
<g class="dim">
<rect class="box" x="380" y="60" width="140" height="70" rx="6"/>
<text x="450" y="91" text-anchor="middle">BL31 + U-Boot</text>
<text class="mute small" x="450" y="111" text-anchor="middle">u-boot partition</text>
<rect class="box" x="560" y="60" width="140" height="70" rx="6"/>
<text x="630" y="91" text-anchor="middle">Linux kernel</text>
<text class="mute small" x="630" y="111" text-anchor="middle">kernel0</text>
<rect class="box" x="740" y="60" width="140" height="70" rx="6"/>
<text x="810" y="91" text-anchor="middle">Root filesystem</text>
<text class="mute small" x="810" y="111" text-anchor="middle">kernel1</text>
<line class="wire" x1="520" y1="95" x2="556" y2="95" marker-end="url(#u6arrA)"/>
<line class="wire" x1="700" y1="95" x2="736" y2="95" marker-end="url(#u6arrA)"/>
</g>
<line class="wire" x1="160" y1="95" x2="196" y2="95" marker-end="url(#u6arrA)"/>
<line class="bad" x1="340" y1="95" x2="376" y2="95"/>
<line class="x" x1="351" y1="84" x2="369" y2="106"/>
<line class="x" x1="369" y1="84" x2="351" y2="106"/>
<text class="acctext small" x="360" y="156" text-anchor="middle">CRC error reading block 0x3400</text>
<text class="acctext small" x="360" y="174" text-anchor="middle">over an 8-bit bus</text>
<text class="title" x="20" y="220">After: patched BL2 + OpenWrt</text>
<rect class="box" x="20" y="240" width="140" height="70" rx="6"/>
<text x="90" y="271" text-anchor="middle">Boot ROM</text>
<text class="mute small" x="90" y="291" text-anchor="middle">unchanged</text>
<rect class="hot" x="200" y="240" width="140" height="70" rx="6"/>
<text x="270" y="271" text-anchor="middle">BL2</text>
<text class="acctext small" x="270" y="291" text-anchor="middle">patched, 4-bit bus</text>
<rect class="box" x="380" y="240" width="140" height="70" rx="6"/>
<text x="450" y="271" text-anchor="middle">BL31 + U-Boot</text>
<text class="mute small" x="450" y="291" text-anchor="middle">Ubiquiti, unchanged</text>
<rect class="box" x="560" y="240" width="140" height="70" rx="6"/>
<text x="630" y="271" text-anchor="middle">OpenWrt kernel</text>
<text class="mute small" x="630" y="291" text-anchor="middle">kernel0</text>
<rect class="box" x="740" y="240" width="140" height="70" rx="6"/>
<text x="810" y="271" text-anchor="middle">OpenWrt root</text>
<text class="mute small" x="810" y="291" text-anchor="middle">kernel1 + overlay</text>
<line class="wire" x1="160" y1="275" x2="196" y2="275" marker-end="url(#u6arrA)"/>
<line class="wire" x1="340" y1="275" x2="376" y2="275" marker-end="url(#u6arrA)"/>
<line class="wire" x1="520" y1="275" x2="556" y2="275" marker-end="url(#u6arrA)"/>
<line class="wire" x1="700" y1="275" x2="736" y2="275" marker-end="url(#u6arrA)"/>
</svg>
<figcaption>The boot chain died at the second step. By the end, only that one piece had changed.</figcaption>
</figure>

The BL2 build date was also telling. December 30, 2025 meant a recent firmware
update had rewritten the start of the boot chain. That matched the reports: the
update itself went fine, and the trouble started on the next cold boot, when the
new BL2 had to read the eMMC on its own.

Claude laid out two options at this point: RMA with the log as evidence, or try
to rescue the eMMC by booting the AP from RAM over serial. I told it Survivor
was starting soon and to hurry the hell up with the RAM boot.

## Booting from RAM

MediaTek boot ROMs listen on the serial port for a moment after power on. If
something answers with the right handshake, the boot ROM will accept a program
over serial and run it from the chip's internal SRAM. Nothing gets written to
flash.

[`mtk_uartboot`](https://github.com/981213/mtk_uartboot) handles that side of
things. It sends a BL2, and if that BL2 was built with UART download support, it
can send a FIP after it. OpenWrt publishes everything needed for the MT7981:

| Part                   | File from OpenWrt 25.12.6 (`mediatek/filogic`)                         |
| ---------------------- | ---------------------------------------------------------------------- |
| BL2 that runs from RAM | `mt7981-ram-ddr3-bl2.bin`                                              |
| BL31 + U-Boot          | `mediatek_mt7981-rfb-emmc-bl31-uboot.fip` (MediaTek's reference board) |
| Linux, all in RAM      | `ubnt_unifi-6-plus-initramfs-kernel.bin`                               |

Claude verified all three against OpenWrt's checksums, and also read the
reference board U-Boot's default config to make sure it wouldn't write to the
U6+'s eMMC on its own. It only saves its environment on an explicit `saveenv`,
so it was safe to run.

I connected the third wire (adapter TXD to the AP's RX pad), said go, and
plugged in PoE when told:

```bash
./mtk_uartboot -s /dev/ttyUSB0 \
  -p mt7981-ram-ddr3-bl2.bin --aarch64 \
  -f openwrt-25.12.6-mediatek-filogic-mediatek_mt7981-rfb-emmc-bl31-uboot.fip
```

```
mtk_uartboot - 0.1.1
Using serial port: /dev/ttyUSB0
Handshake...
hw code: 0x7981
hw sub code: 0x8a00
hw ver: 0xca00
sw ver: 0x1
Baud rate set to 460800
sending payload to 0x201000...
Jumping to 0x201000 in aarch64...
NOTICE:  EMI: Detected DRAM size: 256MB
NOTICE:  EMI: complex R/W mem test passed
...
```

The chip answered, which also meant secure boot was off and it would run code
Ubiquiti hadn't signed.

U-Boot has a 2 second autoboot delay, so Claude wrote a few Python helpers
around the serial port: read until a pattern like the `MT7981>` prompt shows up,
send a command, and log every byte to a file.

```python
import os, re, select, termios, time

fd = os.open("/dev/ttyUSB0", os.O_RDWR | os.O_NOCTTY | os.O_NONBLOCK)

def sopen(baud=termios.B115200):
    a = termios.tcgetattr(fd)
    a[0] = a[1] = a[3] = 0                       # raw: no input/output/local processing
    a[2] = termios.CS8 | termios.CREAD | termios.CLOCAL
    a[4] = a[5] = baud
    a[6][termios.VMIN] = a[6][termios.VTIME] = 0
    termios.tcsetattr(fd, termios.TCSANOW, a)

def rd(timeout=1.0, until=None):
    buf, end = b"", time.time() + timeout
    while time.time() < end:
        if select.select([fd], [], [], 0.1)[0]:
            buf += os.read(fd, 4096)
            if until and re.search(until, buf.decode("latin1")):
                break
    return buf.decode("latin1").replace("\r", "")

def cmd(line, until=r"MT7981> $", timeout=10):
    os.write(fd, line.encode() + b"\r")
    return rd(timeout, until)

# Stop autoboot: keep sending Ctrl-C until the prompt shows up.
sopen()
out, end = "", time.time() + 12
while time.time() < end and "MT7981> " not in out:
    os.write(fd, b"\x03 ")
    out += rd(0.2)
```

<figure>
<svg class="u6fig" viewBox="0 0 760 470" width="100%" role="img" aria-label="Sequence of the RAM boot over serial">
<defs>
<marker id="u6arrB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker>
<marker id="u6arrC" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path class="headacc" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<rect class="box" x="70" y="20" width="160" height="46" rx="6"/>
<text class="title" x="150" y="48" text-anchor="middle">Laptop</text>
<rect class="box" x="530" y="20" width="160" height="46" rx="6"/>
<text class="title" x="610" y="48" text-anchor="middle">U6+ boot ROM</text>
<line class="life" x1="150" y1="66" x2="150" y2="450"/>
<line class="life" x1="610" y1="66" x2="610" y2="450"/>
<text x="380" y="102" text-anchor="middle">1. Handshake, right after power on</text>
<line class="wire" x1="150" y1="112" x2="606" y2="112" marker-end="url(#u6arrB)"/>
<text class="mono" x="380" y="144" text-anchor="middle">hw code: 0x7981, secure boot off</text>
<line class="wire" x1="610" y1="154" x2="154" y2="154" marker-end="url(#u6arrB)"/>
<text x="380" y="188" text-anchor="middle">2. RAM BL2 at 460800 baud, runs from SRAM</text>
<line class="wire" x1="150" y1="198" x2="606" y2="198" marker-end="url(#u6arrB)"/>
<text x="380" y="232" text-anchor="middle">3. FIP (BL31 + U-Boot) at 921600 baud</text>
<line class="wire" x1="150" y1="242" x2="606" y2="242" marker-end="url(#u6arrB)"/>
<text class="mono" x="380" y="276" text-anchor="middle">MT7981&gt; prompt</text>
<line class="wire" x1="610" y1="286" x2="154" y2="286" marker-end="url(#u6arrB)"/>
<text x="380" y="320" text-anchor="middle">4. loady: OpenWrt initramfs over YMODEM (9.8 MB, 3 min)</text>
<line class="wire" x1="150" y1="330" x2="606" y2="330" marker-end="url(#u6arrB)"/>
<text class="mono" x="380" y="364" text-anchor="middle">5. bootm 0x46000000</text>
<line class="wire" x1="150" y1="374" x2="606" y2="374" marker-end="url(#u6arrB)"/>
<text class="acctext" x="380" y="410" text-anchor="middle">OpenWrt running in RAM, SSH over Ethernet</text>
<line class="later" x1="610" y1="420" x2="154" y2="420" marker-end="url(#u6arrC)"/>
</svg>
<figcaption>The full RAM boot. In all of these steps the eMMC is only read, never written.</figcaption>
</figure>

With a prompt up, the first commands were all read-only. I wanted to know
whether the eMMC was actually dead:

```
MT7981> mmc info
Device: mmc@11230000
Manufacturer ID: 70
OEM: 0
Name: MK2704
Bus Speed: 26000000
Mode: MMC High Speed (26MHz)
Rd Block Len: 512
MMC version 5.0
High Capacity: Yes
Capacity: 3.5 GiB
Bus Width: 4-bit
...
MT7981> mmc read 0x48000000 0x3400 0x1
MMC read: dev # 0, block # 13312, count 1 ... 1 blocks read: OK
MT7981> md.b 0x48000000 0x40
48000000: 01 00 64 aa 78 56 34 12 00 00 00 00 00 00 00 00  ..d.xV4.........
...
```

Block `0x3400`, the exact block the stock BL2 choked on, read back fine. Those
first bytes, `01 00 64 aa`, are the FIP header magic (`0xAA640001`). Every boot
critical partition (`bl2`, `u-boot-env`, `factory`, `u-boot`, `EEPROM`, `bs`)
also read in full with no errors.

So the chip wasn't dead. Something about how the stock BL2 read it was the
problem. Note the `Bus Width: 4-bit` line.

## "switch to bus width 8 failed"

Next came the OpenWrt initramfs over YMODEM. At 921600 baud, 9.8 MB takes about
three minutes, which is a long time to stare at a quiet terminal with Survivor
on the way. Partway through I asked Claude for a status update. It was still
just the transfer. After that U-Boot checked the image hashes and booted it, and
I had a full Linux system in RAM that I could SSH into over Ethernet. During
boot, the kernel printed this:

```
[    1.994090] mmc0: switch to bus width 8 failed
[    2.011752] mmcblk0: mmc0:0001 MK2704 3.53 GiB
[    2.030711]  mmcblk0: p1 p2 p3 p4 p5 p6 p7 p8 p9 p10
```

An eMMC talks to the SoC over a clock line, a command line, and up to eight data
lines. The U6+ is wired for all eight. Linux tested 8-bit mode, it failed, and
Linux quietly fell back to 4-bit, where everything worked.

<figure>
<svg class="u6fig" viewBox="0 0 920 400" width="100%" role="img" aria-label="eMMC bus lines with DAT4 to DAT7 broken">
<rect class="box" x="40" y="40" width="180" height="340" rx="6"/>
<text class="title" x="130" y="70" text-anchor="middle">MT7981 SoC</text>
<text class="mute small" x="130" y="90" text-anchor="middle">eMMC controller (MSDC)</text>
<rect class="box" x="540" y="40" width="180" height="340" rx="6"/>
<text class="title" x="630" y="70" text-anchor="middle">eMMC chip</text>
<text class="mute small" x="630" y="90" text-anchor="middle">MK2704, 3.5 GiB</text>
<g class="mono small">
<text x="210" y="124" text-anchor="end">CLK</text>
<text x="210" y="149" text-anchor="end">CMD</text>
<text x="210" y="184" text-anchor="end">DAT0</text>
<text x="210" y="209" text-anchor="end">DAT1</text>
<text x="210" y="234" text-anchor="end">DAT2</text>
<text x="210" y="259" text-anchor="end">DAT3</text>
<text x="210" y="294" text-anchor="end">DAT4</text>
<text x="210" y="319" text-anchor="end">DAT5</text>
<text x="210" y="344" text-anchor="end">DAT6</text>
<text x="210" y="369" text-anchor="end">DAT7</text>
</g>
<line class="good" x1="220" y1="120" x2="540" y2="120"/>
<line class="good" x1="220" y1="145" x2="540" y2="145"/>
<line class="good" x1="220" y1="180" x2="540" y2="180"/>
<line class="good" x1="220" y1="205" x2="540" y2="205"/>
<line class="good" x1="220" y1="230" x2="540" y2="230"/>
<line class="good" x1="220" y1="255" x2="540" y2="255"/>
<line class="bad" x1="220" y1="290" x2="540" y2="290"/>
<line class="bad" x1="220" y1="315" x2="540" y2="315"/>
<line class="bad" x1="220" y1="340" x2="540" y2="340"/>
<line class="bad" x1="220" y1="365" x2="540" y2="365"/>
<line class="x" x1="372" y1="282" x2="388" y2="298"/>
<line class="x" x1="388" y1="282" x2="372" y2="298"/>
<line class="x" x1="372" y1="307" x2="388" y2="323"/>
<line class="x" x1="388" y1="307" x2="372" y2="323"/>
<line class="x" x1="372" y1="332" x2="388" y2="348"/>
<line class="x" x1="388" y1="332" x2="372" y2="348"/>
<line class="x" x1="372" y1="357" x2="388" y2="373"/>
<line class="x" x1="388" y1="357" x2="372" y2="373"/>
<path class="good" d="M735 175 h10 v85 h-10"/>
<text x="758" y="212">working</text>
<text class="mute small" x="758" y="231">enough for 4-bit mode</text>
<path class="bad" d="M735 285 h10 v85 h-10"/>
<text x="758" y="322">broken</text>
<text class="acctext small" x="758" y="341">8-bit mode needs these</text>
</svg>
<figcaption>Half the data bus is broken. Anything that sticks to four lines works. Anything that insists on eight fails.</figcaption>
</figure>

That explained everything. Ubiquiti's new BL2 used all eight data lines. DAT4
through DAT7 were broken somewhere between the SoC and the chip, so its reads
failed the CRC check. The U-Boot from the RAM boot happened to use four lines,
and so did Linux after its fallback.

Claude also pulled the chip's own health registers (`EXT_CSD`) through debugfs:

| Register                                | Value  | Meaning                       |
| --------------------------------------- | ------ | ----------------------------- |
| `PRE_EOL_INFO` (byte 267)               | `0x01` | Normal, not near end of life  |
| `DEVICE_LIFE_TIME_EST_TYP_A` (byte 268) | `0x02` | 10% to 20% of rated wear used |
| `DEVICE_LIFE_TIME_EST_TYP_B` (byte 269) | `0x01` | 0% to 10% of rated wear used  |
| `BUS_WIDTH` (byte 183)                  | `0x01` | Currently running at 4-bit    |

The chip itself was healthy. The fault was in the connection between the SoC and
the chip, most likely a cracked solder joint or a damaged pin, not wear.

## Backups first

Before anything got written, Claude made full backups over Ethernet. It stopped
the DHCP server that the OpenWrt initramfs starts by default, then pulled every
partition plus the whole 3.5 GB eMMC and compared checksums on both ends:

```bash
S="ssh root@192.168.1.1"
parts="mtd0 mtd1 mmcblk0boot0 mmcblk0boot1 mmcblk0p1 mmcblk0p2 mmcblk0p3 mmcblk0p4 mmcblk0p5 mmcblk0p8 mmcblk0p9"
for p in $parts; do $S "cat /dev/$p" > $p.bin; done
$S "cd /dev && sha256sum $parts" | sed 's|  \(.*\)$|  \1.bin|' > remote.sha256
sha256sum -c remote.sha256

$S 'dd if=/dev/mmcblk0 bs=1M' > mmcblk0-full.bin
$S 'sha256sum /dev/mmcblk0'; sha256sum mmcblk0-full.bin
```

`mtd0` and `mtd1` live on a separate SPI NOR chip and hold the MAC addresses and
U-Boot's environment. The `factory` partition on the eMMC holds the Wi-Fi
calibration data, which is unique to each unit. Those are the parts you really
don't want to lose. Everything matched.

## Ubiquiti's own fix didn't help

The forum thread had a rescue step from Ubiquiti support. It bumps the drive
strength on the eMMC pins and rebinds the driver:

```bash
devmem 0x11C10000 32 0x0a249249
echo 11230000.mmc > /sys/bus/platform/drivers/mtk-msdc/unbind
echo 11230000.mmc > /sys/bus/platform/drivers/mtk-msdc/bind
```

On a board with a marginal signal that might be enough. On mine the register
already held `0x0A249249`, and the rebind still failed. More drive strength
doesn't fix a broken connection.

## A BL2 that only uses four lines

If the only problem was the stock BL2 asking for eight lines, a BL2 that asked
for four should boot. MediaTek's BL2 comes from
[their fork of Trusted Firmware A](https://github.com/mtk-openwrt/arm-trusted-firmware).
Claude matched the version string of the RAM BL2 that had already worked on this
board to the `mtksoc-20250711` branch and cloned that.

The MT7981 eMMC settings live in a small table in
`plat/mediatek/mt7981/bl2/bl2_dev_mmc.c`, bus width included. There was one more
catch: upstream BL2 finds the FIP by looking for a GPT partition named `fip`,
and on the U6+ it's called `u-boot`:

```
 1  0x00000022  0x00001fff  "bl2"
 2  0x00002000  0x000023ff  "u-boot-env"
 3  0x00002400  0x000033ff  "factory"
 4  0x00003400  0x000043ff  "u-boot"
 5  0x00004400  0x0000447f  "EEPROM"
 6  0x00004480  0x0004447f  "kernel0"
 7  0x00044480  0x0008447f  "kernel1"
 8  0x00084480  0x00084483  "bs"
 9  0x00084484  0x00085483  "cfg"
10  0x00085484  0x00185483  "log"
```

The whole patch was three lines in two files:

```
--- a/plat/mediatek/mt7981/bl2/bl2_dev_mmc.c
+++ b/plat/mediatek/mt7981/bl2/bl2_dev_mmc.c
@@ -59,7 +59,7 @@ static const struct mt7981_msdc_conf {
 		.base = MSDC0_BASE,
 		.top_base = MSDC0_TOP_BASE,
-		.bus_width = MMC_BUS_WIDTH_8,
+		.bus_width = MMC_BUS_WIDTH_4, /* U6+: DAT4-7 broken */
 		.type = MMC_IS_EMMC,
--- a/plat/mediatek/apsoc_common/bl2/bl2_boot_mmc.c
+++ b/plat/mediatek/apsoc_common/bl2/bl2_boot_mmc.c
@@ -362,7 +362,7 @@
-	mmc_dev_handles[0] = fill_io_block_spec_gpt(&mmc_dev_fip_spec, "fip");
+	mmc_dev_handles[0] = fill_io_block_spec_gpt(&mmc_dev_fip_spec, "u-boot");
@@ -422,7 +422,7 @@
-	*dev_handle = fill_io_block_spec_gpt(&mmc_dev_fip_spec, "fip");
+	*dev_handle = fill_io_block_spec_gpt(&mmc_dev_fip_spec, "u-boot");
```

My laptop runs NixOS, so the cross compiler came from `nix shell`, with the same
DDR3 settings as the RAM BL2. The TF-A makefile calls plain `ar`, `objcopy` and
`objdump`, which broke the first two builds until every tool was named
explicitly:

```bash
nix shell nixpkgs#pkgsCross.aarch64-multiplatform.buildPackages.gcc \
          nixpkgs#ubootTools nixpkgs#gnumake nixpkgs#openssl nixpkgs#dtc -c bash -c '
X=aarch64-unknown-linux-gnu-
make -j$(nproc) CROSS_COMPILE=$X AR=${X}ar OC=${X}objcopy OD=${X}objdump NM=${X}nm \
  PLAT=mt7981 BOOT_DEVICE=emmc DDR3_FREQ_1866=1 BOARD_BGA=1 \
  HAVE_DRAM_OBJ_FILE=yes USE_MKIMAGE=1 MKIMAGE=$(command -v mkimage) all'
```

The resulting `bl2.img` started with the same `EMMC_BOOT` header as the stock
BL2, which was a good sign the boot ROM would take it.

## Testing it without writing anything

I didn't want a new bootloader written to the chip on a guess, and neither did
Claude. `mtk_uartboot` can run any BL2 from SRAM, so it sent the patched one
over serial with no FIP and let it find the real FIP on the eMMC:

```bash
./mtk_uartboot -s /dev/ttyUSB0 -p atf/build/mt7981/release/bl2.bin --aarch64
```

```
NOTICE:  CPU: MT7981 (1300MHz)
NOTICE:  Located partition 'u-boot' at 0x680000, size 0x200000
NOTICE:  BL2: Booting BL31
NOTICE:  BL31: v2.7(release):1.1.71
NOTICE:  Hello BL31!!!

U-Boot 2022.04 (Jul 22 2025 - 03:01:55 -0600), Build: jenkins-Bootloaders-BL_mtk_multi-1.1.69-1
```

`0x680000` is block `0x3400` times 512 bytes, the same spot the stock BL2 failed
on. Over four lines it read cleanly, and Ubiquiti's own BL31 and U-Boot came up.

Then a new problem. Ubiquiti's U-Boot booted Ubiquiti's Linux kernel, and that
kernel couldn't use the eMMC at all:

```
[    1.343994] mmc0: error -110 whilst initialising MMC card
[    1.756789] mmc0: error -110 whilst initialising MMC card
[    1.901874] mmc0: error -110 whilst initialising MMC card
```

OpenWrt's 6.12 kernel falls back to 4-bit. Ubiquiti's 5.4 kernel doesn't. The
stock firmware still ran from its ramdisk, but with no storage: no saved config,
no updates, re-adopt after every power cut. And the next Ubiquiti update would
put the 8-bit BL2 back and brick it again.

## Picking where to land

Claude stopped here and asked me how I wanted the AP to end up. It gave three
options:

1. OpenWrt for good: patched BL2, Ubiquiti's U-Boot kept, OpenWrt installed to
   the kernel partitions. Fully working, but managed from OpenWrt, not UniFi.
2. Stock UniFi firmware with only BL2 patched. Boots, but forgets everything on
   every reboot.
3. Write nothing and RMA it.

It recommended the first. I wanted something it hadn't offered: OpenWrt with
[unifi-openwrt](https://github.com/antoniocosta/unifi-openwrt) (`uow`), a small
daemon that speaks the UniFi inform protocol. The controller adopts the OpenWrt
AP as a real UniFi model and pushes its Wi-Fi settings to it. OpenWrt
underneath, and the same UniFi dashboard as before on top.

I came across `uow` while reading up on this failure, and it was exactly what I
wanted: OpenWrt's 6.12 kernel, which copes with the broken bus, without giving
up the UniFi dashboard.

## Building the image

OpenWrt's [Attended Sysupgrade server](https://sysupgrade.openwrt.org) (ASU)
builds custom images on request. You send a target, a device profile, a package
list and an optional first-boot script, and you get back a sysupgrade image.

The first-boot script turns the AP into a plain bridged access point. My gateway
owns the LAN, so the AP must never hand out DHCP or router advertisements.
Radios on, but no networks until the controller sends some. SSH by key only.
Trimmed a little (the hostname and password lines are left out), it looks like
this, with the placeholders filled in at build time:

```bash
#!/bin/sh
uci -q get network.lan >/dev/null || exit 1

# LAN is a DHCP client of the gateway, never a server.
uci -q delete network.lan.ipaddr
uci -q delete network.lan.netmask
uci set network.lan.proto='dhcp'
uci commit network
uci set dhcp.lan.ignore='1'
uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ra='disabled'
uci commit dhcp
/etc/init.d/dnsmasq disable
/etc/init.d/odhcpd disable

# Radios on, but no Wi-Fi networks until the controller sends some.
for radio in $(uci -q show wireless | sed -n "s/^wireless\.\([^.=]*\)=wifi-device$/\1/p"); do
	uci set "wireless.$radio.disabled=0"
	uci set "wireless.$radio.country=@COUNTRY@"
done
for iface in $(uci -q show wireless | sed -n "s/^wireless\.\([^.=]*\)=wifi-iface$/\1/p"); do
	uci set "wireless.$iface.disabled=1"
done
uci commit wireless

# SSH by key only.
cat >/etc/dropbear/authorized_keys <<'EOF'
@SSH_PUBKEY@
EOF
uci set dropbear.@dropbear[0].PasswordAuth='off'
uci set dropbear.@dropbear[0].RootPasswordAuth='off'
uci commit dropbear
exit 0
```

A bug in this script would only show up after flashing, on a board that's a pain
to get at. So Claude tested it first: it unpacked an OpenWrt 25.12.6 x86 root
filesystem, faked a U6+ `board.json` and wireless config, and ran the script
inside it with `unshare -r chroot`. 50 checks covered the network, DHCP, radios,
SSH, and a case where the script should bail out and change nothing. All passed.

The build request is one JSON document:

```bash
pkgs="-wpad-basic-mbedtls wpad-mbedtls hostapd-utils kmod-nft-bridge kmod-veth iw usteer uboot-envtools"
jq -n --rawfile defaults build/99-u6-ap --arg pkgs "$pkgs" '{
  target: "mediatek/filogic",
  profile: "ubnt_unifi-6-plus",
  version: "25.12.6",
  packages: ($pkgs | split(" ")),
  defaults: $defaults
}' | curl -sS -H 'Content-Type: application/json' -d @- \
  https://sysupgrade.openwrt.org/api/v1/build
```

Small gotcha: passing the packages with `jq --args` doesn't work, because `jq`
reads `-wpad-basic-mbedtls` (the leading minus means "remove this package") as
one of its own options. One string, split inside the filter, avoids that.

The image came back in about 40 seconds. Claude checked its sha256 and unpacked
the squashfs to confirm the embedded first-boot script was byte for byte the one
it had tested.

## Writing it

Up to this point nothing had been written. Another RAM boot got OpenWrt running
in memory, and Claude copied over the sysupgrade image and `bl2.img` and checked
their hashes on the AP side.

The U6+ has two kernel partitions and a `bs` (boot select) partition that tells
Ubiquiti's U-Boot which one to use. OpenWrt's
[U6+ support](http://lists.infradead.org/pipermail/lede-commits/2023-December/019752.html)
puts the kernel in `kernel0` and the root filesystem in `kernel1`. `bs` already
pointed at `kernel0`.

Ubiquiti's U-Boot also checks a signature on whatever it boots. OpenWrt's
install steps work around that with two environment variables on the SPI NOR
that delete the `/signature` node from U-Boot's device tree before booting.

Everything went into one script that stops at the first problem, with the
bootloader written last so an earlier failure would leave `boot0` alone. Every
write is read back and compared against a known hash:

```bash
set -e
chk() {  # device, size, expected sha256
  got=$(head -c "$2" "$1" | sha256sum | cut -d' ' -f1)
  [ "$got" = "$3" ] && echo "OK   $1" || { echo "FAIL $1: $got"; exit 1; }
}

# Make sure the partition numbers mean what we think they mean.
grep -q PARTNAME=kernel0 /sys/block/mmcblk0/mmcblk0p6/uevent
grep -q PARTNAME=kernel1 /sys/block/mmcblk0/mmcblk0p7/uevent

tar xf /tmp/openwrt.bin sysupgrade-ubnt_unifi-6-plus/kernel -O | dd of=/dev/mmcblk0p6 bs=1M conv=fsync
tar xf /tmp/openwrt.bin sysupgrade-ubnt_unifi-6-plus/root   -O | dd of=/dev/mmcblk0p7 bs=1M conv=fsync
sync; echo 3 > /proc/sys/vm/drop_caches     # read back from the chip, not the page cache
chk /dev/mmcblk0p6 "$KERNEL_SIZE" "$KERNEL_SHA"
chk /dev/mmcblk0p7 "$ROOT_SIZE"   "$ROOT_SHA"

fw_setenv boot_openwrt 'fdt addr $(fdtcontroladdr); fdt rm /signature; bootubnt'
fw_setenv bootcmd_real 'run boot_openwrt'

echo 0 > /sys/block/mmcblk0boot0/force_ro   # boot0 is read-only by default
dd if=/tmp/bl2.img of=/dev/mmcblk0boot0 bs=512 conv=fsync
echo 1 > /sys/block/mmcblk0boot0/force_ro
sync; echo 3 > /proc/sys/vm/drop_caches
chk /dev/mmcblk0boot0 "$BL2_SIZE" "$BL2_SHA"
```

```
partitions confirmed: p6=kernel0 p7=kernel1 p8=bs
OK   kernel (/dev/mmcblk0p6, 4346304 bytes)
OK   root (/dev/mmcblk0p7, 5864448 bytes)
boot_openwrt=fdt addr $(fdtcontroladdr); fdt rm /signature; bootubnt
bootcmd_real=run boot_openwrt
OK   bl2 (/dev/mmcblk0boot0, 221505 bytes)
```

Even if this had gone wrong, the boot ROM's serial loader can't be overwritten.
The same RAM boot could always bring the board back, and the backups could put
every byte back where it was.

## The cold boot

The real test. I pulled PoE, waited a few seconds and plugged it back in, with
nothing sent over serial this time:

```
NOTICE:  BL2: v2.13.0(release):78a0dfd-dirty
NOTICE:  BL2: Built : 19:13:18, Dec  9 2026
NOTICE:  WDT: Cold boot
NOTICE:  EMI: Detected DRAM size: 256MB
NOTICE:  EMI: complex R/W mem test passed
NOTICE:  CPU: MT7981 (1300MHz)
NOTICE:  Located partition 'u-boot' at 0x680000, size 0x200000
NOTICE:  BL2: Booting BL31
NOTICE:  Hello BL31!!!

U-Boot 2022.04 (Jul 22 2025 - 03:01:55 -0600), Build: jenkins-Bootloaders-BL_mtk_multi-1.1.69-1
...
   Verifying Hash Integrity ... crc32+ sha1+ OK
Starting kernel ...

[    0.000000] Linux version 6.12.112 (builder@buildhost) ...
[    1.443099] mmc0: switch to bus width 8 failed
[    1.457119] mmcblk0: mmc0:0001 MK2704 3.53 GiB
[    1.468180]  mmcblk0: p1 p2 p3 p4 p5 p6 p7 p8 p9 p10
[    6.746561] mount_root: overlay filesystem in /dev/loop0 has not been formatted yet
[    7.572002] mount_root: switching to f2fs overlay
...
Please press Enter to activate this console.
```

A BL2 built that afternoon loaded from the chip on its own. Ubiquiti's U-Boot
accepted an unsigned OpenWrt kernel. Linux found all ten partitions, set up its
writable overlay, and ran the first-boot script.

## Two bumps on the bench

With no DHCP server on the bench, the AP's LAN never got an address, so Claude
added a temporary one from the serial console. Then:

- SSH was refused. Dropbear had started while the LAN had no address. A restart
  got it listening everywhere, but SSH was still refused.
- The firewall was rejecting everything. With no DHCP lease, `br-lan` wasn't
  part of OpenWrt's `lan` zone yet, so traffic hit the default reject rule. A
  runtime-only rule fixed it, and disappears on the next reboot:

```bash
nft insert rule inet fw4 input iifname br-lan accept comment bench-temp
```

Then `uow` went on from its release `.apk` (checked against the release's
`SHA256SUMS`):

```bash
apk add --allow-untrusted /tmp/uow.apk
uci set unifi-openwrt.main.model='UAPL6'          # report itself as a U6+
uci set unifi-openwrt.main.inform_url='http://<controller>:8080/inform'
uci set unifi-openwrt.main.apply='0'              # log the plan, change nothing
uci set unifi-openwrt.main.enabled='1'
uci commit unifi-openwrt
/etc/init.d/unifi-openwrt enable
/etc/init.d/unifi-openwrt start
```

`UAPL6` is the U6+'s own model code, a perfect match for this hardware. Because
the AP kept its original MAC address, Claude suggested removing the old offline
U6+ from the controller first so the two records wouldn't clash.

## Adopting it, one safe step at a time

Claude set `uow` to log-only mode first (`apply='0'`). In that mode it adopts
the AP, gets the controller's settings and logs every change it would make,
without making any. That made adoption a test I could check before anything
changed on the AP.

I moved the AP back to its usual PoE port and clicked Adopt. It adopted cleanly
and, as planned, no networks appeared yet. To check the plan, Claude needed to
reach the AP, so I moved my laptop onto the main network and told it to carry
on. It found the AP through the controller, read the plan `uow` had logged,
checked it against my networks and VLANs, and switched it on:

```bash
uci set unifi-openwrt.main.apply=1
uci commit unifi-openwrt
/etc/init.d/unifi-openwrt restart
```

The 2.4 GHz networks came up within seconds. 5 GHz took about a minute longer,
because the controller had picked a DFS channel, and the radio has to listen for
radar for 60 seconds before it's allowed to transmit:

```
DFS-CAC-COMPLETED success=1 ... radar_detected=0
```

`uow` confirmed the change on its own. If the radios or the controller link
hadn't come back within five minutes, it would have rolled back. Each network
was bridged onto its own VLAN, same as on the stock firmware.

I asked for apply mode to be the default going forward. It already was: the
setting is saved on the eMMC overlay and the service starts at boot.

The final layout:

| Location                         | Contents                                                   |
| -------------------------------- | ---------------------------------------------------------- |
| eMMC `boot0`                     | Patched BL2 (4-bit bus, FIP partition `u-boot`)            |
| eMMC `u-boot`                    | Ubiquiti's BL31 and U-Boot, unchanged                      |
| eMMC `kernel0`                   | OpenWrt 25.12.6 kernel                                     |
| eMMC `kernel1`                   | OpenWrt root filesystem, plus an f2fs overlay for settings |
| SPI NOR `u-boot-env`             | Two new variables: `boot_openwrt` and `bootcmd_real`       |
| eMMC `factory`, SPI NOR `EEPROM` | Wi-Fi calibration and MAC addresses, untouched             |

## How reliable is it?

The last thing I asked Claude was how much I should trust this. Before
answering, it checked the running AP for new eMMC errors (none) and how a
factory reset would behave.

In its favour: the new BL2 only uses the four working lines, and a full 3.5 GB
read plus every boot so far went through them without trouble. OpenWrt is easy
on storage too, with a read-only root, logs in RAM, and an overlay that only
changes when settings do. And since the boot ROM's serial loader can't be
overwritten and I have verified backups, a re-brick just means repeating the
same steps.

Against it: nobody knows why DAT4 through DAT7 failed. If the other data lines,
the clock or the command line go next, no software will save it. There was one
read timeout during the 3.5 GB backup that a retry got past. Ubiquiti firmware
must never touch it again either, since any stock update or TFTP recovery would
put the 8-bit BL2 back. And a factory reset removes `uow`, because it lives in
the overlay rather than the image.

The quick health check is counting eMMC errors after each boot. The 8-bit probe
at startup always logs 12 lines, so anything higher means new errors:

```bash
dmesg | grep -c msdc_track_cmd_data
```

Claude's recommendation was not to make it the AP the whole apartment depends
on. Fair enough: I'm still ordering a replacement, in case the other four lines
decide to go too.

## Fixing your own U6+

> **Use at your own risk.** This is unofficial firmware, and flashing it writes
> to your access point's boot flash. It worked on my unit, but I can't promise
> it will work on yours, and **I take no responsibility for any damage**, data
> loss, voided warranty or bricked hardware that comes from following this. If
> your AP is still under warranty, an RMA is the safer choice.

If your U6+ died the same way, everything I used is in
[dangreco/u6plus-bl2](https://github.com/dangreco/u6plus-bl2): the patch, the
patched BL2, a script that does the writes, and a full step-by-step guide in the
README.

I know "flash this bootloader a stranger built" is a big ask, so everything in
it is meant to be checked rather than trusted:

- **The change is the three-line patch above, and nothing else.** It applies to
  MediaTek's own source at a fixed commit, the same repository OpenWrt builds
  its MT7981 bootloaders from.
- **The build is reproducible.** A Nix flake pins the source by hash and the
  compiler by nixpkgs revision. Building it gives the exact bytes in the
  release, and those are the exact bytes running on my AP.
- **Nothing else is rehosted.** OpenWrt, `mtk_uartboot` and `uow` come from
  their official downloads, and the guide lists the checksum for every file.
- **The writes are a short shell script you can read first.** It checks that
  it's on a U6+ with the stock partition layout, follows OpenWrt's official U6+
  install steps, writes the bootloader last, and reads back every write.

| Release file | sha256                                                             |
| ------------ | ------------------------------------------------------------------ |
| `bl2.img`    | `d817d8b60d5a3e61a62433528417bb8b9c34b9f227179ae032026899477103d4` |
| `bl2.bin`    | `67b4c04ffb717e95d4d7f1a081a3f4896c4ccbc51ff76069090ad983e2fb3d41` |

To rebuild it yourself and compare, with Nix:

```bash
nix build github:dangreco/u6plus-bl2/v1.0.0
cat result/SHA256SUMS
```

Or with Docker, no Nix needed:

```bash
docker run --rm docker.io/nixos/nix:latest sh -c \
  'nix --extra-experimental-features "nix-command flakes" build github:dangreco/u6plus-bl2/v1.0.0 && cat result/SHA256SUMS'
```

The guide follows the same order I did, and nothing gets written until step 7:

1. Wire up a 3.3 V serial adapter.
2. Capture the boot log and confirm the `MSDC: CRC error ... arg=0x3400`
   failure. A different error means a different problem, and this won't fix it.
3. Download everything and check the hashes.
4. Run the patched BL2 from RAM with `mtk_uartboot`. This writes nothing. Carry
   on only if it reaches `Located partition 'u-boot'` and U-Boot.
5. Boot OpenWrt from RAM.
6. Back up every partition, including the Wi-Fi calibration data and MAC
   addresses.
7. Write OpenWrt and the patched BL2 with `install-on-ap.sh`.
8. Cold boot, then optionally install `uow` and adopt the AP in UniFi.

Once it's flashed, never install Ubiquiti firmware on it or use Ubiquiti's TFTP
recovery. Either one puts the 8-bit bootloader back and bricks it again. OpenWrt
upgrades are fine, because they never touch the bootloader.

## Working this way

I didn't type a single command on the AP. What I did was decide what was allowed
to happen and when. Claude never touched the hardware without a "go" from me. It
read before it wrote, tested from RAM before flashing, and stopped to ask before
the one step that couldn't be taken back casually. Where it went in a direction
I didn't want, like defaulting to an RMA or an OpenWrt install that UniFi
couldn't manage, one sentence was enough to change course.

From a dead AP to all my networks back took under two hours, with time to spare
for Survivor.
