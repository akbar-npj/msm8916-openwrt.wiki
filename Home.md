# OpenWrt for Snapdragon 410 (MSM8916) 4G Sticks

**In one sentence:** this project turns a cheap 4G LTE USB dongle or pocket
router into a real, fully open-source Linux router running **OpenWrt**.

Most of these little sticks ship with a locked-down Android build. This project
replaces that with a modern, open system that you fully control.

---

## What is this, really?

Inside one of these sticks is a tiny computer:

| Part | What it is |
| :--- | :--- |
| **CPU** | Qualcomm Snapdragon 410 (**MSM8916**) — a quad-core 64-bit ARM chip |
| **RAM** | 512 MB |
| **Storage** | 4 GB eMMC (soldered flash) |
| **Baseband** | the **4G LTE modem** that talks to the mobile network |
| **Radio** | a Qualcomm **WCNSS** chip providing **Wi-Fi + Bluetooth** |
| **Port** | one **USB** connector — for power, networking *and* a serial console |

This project provides a complete **OpenWrt 25.12.5** firmware for these devices:
a **Linux 6.12** kernel, a web admin panel (**LuCI**), 4G data, Wi-Fi (including
**WPA3**), Bluetooth, and a set of stability fixes for the Qualcomm baseband.

> **New to the jargon?** *Firmware* = the software stored on the device.
> *Kernel* = the core of the operating system. *Baseband/modem* = the separate
> processor that handles cellular radio. *AP* = "application processor", the main
> CPU — i.e. the part running OpenWrt.

---

## What can it do?

* **📶 Plug in and go** — the stick becomes a router. It hands out addresses over
  USB Ethernet at `192.168.8.1` and, on first boot, broadcasts an open `OpenWrt`
  Wi-Fi network.
* **📟 Instant console** — a root shell appears on `/dev/ttyACM0` (115200 baud)
  the moment you plug it in. No setup.
* **🌐 4G LTE internet** — ModemManager connects to your carrier automatically,
  detects the SIM, and applies the right APN. **No reboot required** when you swap
  SIMs.
* **🔐 WPA3-SAE Wi-Fi** — modern Wi-Fi security, plus **two SSIDs** on the one radio.
* **🔵 Bluetooth** — BlueZ 5.83 with a serial-port (SPP) server/client.
* **🌡️ Sane power & thermals** — the CPU voltage rail is managed like Android's,
  the CPU is capped at 800 MHz, and Wi-Fi/PMIC thermal throttling is wired up.
* **🛡️ Modem stability guards** — the baseband has known quirks; this firmware
  ships automatic AP-side fixes (see [Modem Stability](Modem-Stability)).
* **💾 Persistent storage** — a proper writable filesystem survives upgrades.
* **🚑 Recovery** — reboot straight into **EDL** or **Fastboot** from software.
* **📦 Signed package feed** — install extra drivers/apps with `apk`.

---

## Which devices are supported?

| Board target | Device | SoC | RAM | Storage |
| :--- | :--- | :--- | :--- | :--- |
| **`hmu05`** | Generic HMU05 (250605 V0S) | MSM8916 | 512 MB | 4 GB eMMC |
| **`ufi001b`** | Generic UFI001B 4G stick | MSM8916 | 512 MB | 4 GB eMMC |
| **`uz801`** | YiMing UZ801 v3 dongle | MSM8916 | 512 MB | 4 GB eMMC |
| **`uf02`** | Generic UF02 / UF2 stick | MSM8916 | 512 MB | 4 GB eMMC |
| **`mf800b`** | Generic MF800B 4G MiFi | MSM8916 | 512 MB | 4 GB eMMC |

These are all the same chip family, so the firmware is nearly identical across
them — only the board wiring (LEDs, pins) differs. A few board-specific extras
are enabled just where they apply: the Wi-Fi/PMIC **thermal cooling maps** are
HMU05-only, and the modem **A2 power-rail hold** is enabled on the three
HiMI-baseband boards (HMU05, UZ801, UF02).

---

## Getting started

1. **Flash the firmware** — see **[Flashing Your Device](Flashing-Your-Device)**
   for the safe, step-by-step method (including the mandatory first-time migration
   from stock Android).
2. **Open the web panel** — browse to `http://192.168.8.1` (no password on first
   login; set one).
3. **Or use the console** — `ssh root@192.168.8.1`, or `screen /dev/ttyACM0 115200`
   over USB.
4. **Insert a SIM** and watch it connect. Follow progress with
   `logread -f -e carrier-autocfg`.

The full, detailed reference (every feature, every command) lives in the
**[main README](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md)**.

---

## Digging deeper

| Page | What's in it |
| :--- | :--- |
| **[Flashing Your Device](Flashing-Your-Device)** | How to safely flash, migrate and recover |
| **[Build & Flashing Reference](Build-and-Flashing-Reference)** | The full technical guide: build, flash, release |
| **[The Patches, Explained](The-Patches-Explained)** | All 43 kernel patches, in plain English |
| **[Custom Packages](Custom-Packages)** | The 18 bundled tools and how to use them |
| **[Adding a Board](Adding-a-Board)** | How to port the firmware to a new MSM8916 device |
| **[Modem Stability](Modem-Stability)** | The baseband's ~15-minute problem and its fix |
| **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** | Common questions and gotchas |

---

## Project & license

* **Source:** <https://github.com/akbar-npj/msm8916-openwrt>
* **Package feed:** <https://akbar-npj.github.io/msm8916-openwrt/>
* **License:** GPL-2.0 (firmware dumper components: BSD-3-Clause)

Built on the work of the OpenWrt project and the upstream Linux MSM8916
community. Qualcomm and Snapdragon are trademarks of Qualcomm Incorporated.
