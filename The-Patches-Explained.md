# The Patches, Explained

## What is a "patch"?

The Linux kernel is a giant piece of software. This project needs it to know
about *these specific devices* and to work around some *specific hardware quirks*.
A **patch** is a small, surgical change to the kernel source that does exactly
that — nothing more.

You never apply these by hand. When the firmware is built, the build system
applies all of them automatically, in numeric order. They live in
[`msm89xx/patches/`](https://github.com/akbar-npj/msm8916-openwrt/tree/main/msm89xx/patches).

There are **53 patches**. The numbers have gaps (some experimental patches were
removed), so don't worry that they don't run 1…53.

They fall into four groups. Each line below is the *plain-English* version of
what the patch does.

---

## Group A — Board support (teaching Linux about each device)

Device trees are files that describe the hardware: what chips are present, which
pins do what. These patches add/repair them.

| # | What it does |
| :--- | :--- |
| **801** | Adds the new board files to the kernel's build list, so they get compiled in. |
| **802** | Gives the "reserved memory" region a name, so other parts of the system can point at it. |
| **803** | Fixes the UZ801 dongle's LEDs (its Wi-Fi/WAN lights are wired the opposite way round). |
| **804** | Adds the **UF02** board definition. |
| **805** | Adds the **HMUF02-V5** (formerly HMU05) board definition. |
| **806** | Adds the **UFI001B** board definition. |
| **807** | Adds the **MF800B** board definition. |
| **818** | Widens the PM8916 **L13** regulator's voltage range (3.05–3.30 V) — the rail that feeds Wi-Fi/Bluetooth. |
| **824** | Adds the RPM "master stats" node, which exposes the modem's power-collapse counters (used for debugging). |
| **834** | Adds CPU↔memory bandwidth scaling, so the chip can vote for DDR bus speed per CPU operating point. |
| **849** | Marks the HMUF02-V5 board as wanting the modem's **A2 power rail held on** (see Group B, patch 848). |
| **851** | Extends the **A2 power rail hold** to the UF02 and UZ801 boards (same HiMI baseband line). |
| **852** | Adds the **UFI003_MB_V02** board definition. |
| **853** | Adds the **HM-MIFIB-V12** board definition — the battery-equipped MiFi (4.2 V cell, PM8916 charger + voltage-mode fuel gauge, battery LEDs, thermal mitigation, and the A2 power rail hold). |

---

## Group B — The modem data pipe (`qcom_bam_dmux`)

`qcom_bam_dmux` is the kernel driver that carries IP packets between the main CPU
(the AP) and the baseband. It's the busiest and most fragile part of the system,
and most of the "modem stability" work lives here.

| # | What it does |
| :--- | :--- |
| **808** | Adds traffic statistics **and** fixes the shared-memory mailbox ID it uses. |
| **809** | Fixes an ordering bug in the transmit path: take the power reference *before* grabbing a send slot. |
| **810** | Closes a race between the transmit path and the completion sweep. |
| **811** | Adds diagnostics for "deferred" transmits (packets held back while the modem wakes). |
| **812** | Stops the teardown from throwing away deferred packets that were never actually sent. |
| **814** | Retries the modem power-up after a restart instead of permanently giving up. |
| **820** | Makes the subsystem-restart teardown cancel pending work in a **non-blocking** way (avoids a deadlock). |
| **821** | Flushes in-flight work **before** powering the modem down, so nothing is left mid-flight. |
| **825** | Re-reads the modem's power state from the hardware instead of trusting a cached flag (the cache goes stale when an edge is missed). |
| **828** | Acknowledges a "stale deassert" edge — without this, the A2 handshake storms and times out. |
| **831** | Delays releasing the DMA channels until the modem is powered again (releasing them while it's off writes to dead hardware). |
| **832** | Fixes a use-after-free bug when reading transmit statistics. |
| **833** | Serialises the "down-acknowledge" step (HMUF02-V5-only, gated by the board name). |
| **848** | Adds the driver option to **hold the A2 power rail on** (stops the modem being power-collapsed mid-handshake). |
| **850** | Re-attaches the network interface if the driver is told to open a channel that's already open. |

> **A2?** The "A2" (also called AP2MDM) is the handshake line between the AP and
> the modem used to coordinate power collapse. If it gets out of sync, the modem
> can crash. See [Modem Stability](Modem-Stability).

---

## Group C — Modem bring-up, restart & messaging

These patches cover starting/stopping the modem and the message channels
(`rpmsg`) between the processors.

| # | What it does |
| :--- | :--- |
| **813** | Adds **reboot-to-EDL** support (software trigger into Qualcomm recovery mode). |
| **815** | Stops `sysmon` from sending "modem shut down" events to the Wi-Fi chip (WCNSS) — it doesn't handle them and faults. |
| **816** | Validates the mailbox before requesting it, avoiding a crash on a bad configuration. |
| **819** | Guards against a missing endpoint device in the `rpmsg_char` driver. |
| **822** | Drains the SMD pollers before freeing memory (a use-after-free fix). |
| **823** | Avoids a use-after-free in the WWAN control channel. |
| **826** | Fixes the **"restart the modem" debug lever** — it used to silently do nothing because of a reference-counting bug. |
| **827** | Forces the GFMUX clock on during a clock-source switch, matching Android's behaviour. |

---

## Group D — Power, thermal & the CPU voltage rail

These patches bring the CPU's voltage and thermal behaviour in line with stock
Android, which matters because these chips run hot in a tiny enclosure and the
modem is sensitive to the power rails.

| # | What it does |
| :--- | :--- |
| **838** | Caps the CPU at **800 MHz** (removes the top 998.4 MHz step), matching Android. |
| **841** | Adds voltage-setting support to the SPM (the power-management block). |
| **842** | Teaches the mainline **CPR** driver about MSM8916. |
| **843** | Adds the **CPR** (CPU voltage rail) node to the device tree. |
| **844** | Documents the CPR device-tree binding. |
| **845** | Teaches `cpufreq-nvmem` about MSM8916's fused speed bins. |
| **846** | Attaches the CPUs to the CPR power domain so the rail is actually managed. |
| **854** | Makes the voltage-mode fuel gauge report a usable **state of charge** (derived from voltage, preferring the captured open-circuit reading). |
| **855** | Makes the fuel gauge report **battery temperature** from the PMIC thermistor channel. |
| **856** | Exposes the PMIC ADC's battery-thermistor channel as a temperature, not a raw voltage. |
| **857** | Adds a `CHARGE_ENABLED` switch to the PM8916 charger so the battery can be **held at a set level** instead of always charging. |
| **858** | Fixes the temperature read — the old code discarded every good sample (success returns `IIO_VAL_INT` = 1, not 0). |
| **859** | Makes the charger report an **honest charge status** (Not-charging when held at the limit, instead of "Charging" forever). |
| **861** | Adds **Wi-Fi + PMIC thermal throttling** on **every board** — the maps moved out of the HMUF02-V5-only 847 into the shared `msm8916-ufi.dtsi` (mirrors Android's `thermal-engine` "wlan" action). |
| **999** | Makes the temperature-sensor driver retry cleanly when it's probed too early. |

> **What is CPR?** *Core Power Reduction* — a block that lets the chip run at a
> lower, "just enough" voltage for its specific silicon, instead of a fixed safe
> value. Android uses it; this port brings it to OpenWrt.

---

## The kernel is not the only thing we change

The patches above (Groups A–D) all change the **Linux kernel**. But the firmware
also contains other big programs, and sometimes they need fixing too. Every kind
of change has its own folder, so nothing gets lost when the tree is rebuilt:

| What needs changing | Where the change lives | Plain-English example |
| :--- | :--- | :--- |
| The Linux kernel | `msm89xx/patches/` | the Groups A–D above |
| The **Wi-Fi driver** (wcn36xx) — it is *not* part of the kernel build, it comes from a separate "backports" package | `openwrt-overlay/package/kernel/mac80211/patches/ath/` | 459: stop the Wi-Fi survey code from reading a radio band the chip doesn't have (this was causing reboots when switching station mode on and off) |
| **Other built-in programs** (hostapd, wpa_supplicant, …) | `openwrt-overlay/package/<where-it-lives>/patches/` | 900: let `wpa_cli` report a wrong Wi-Fi password to our scripts, so LuCI can warn you |
| The OpenWrt system itself (very rare) | `openwrt-patches/` | — |
| **Brand-new programs we wrote** | `packages/<name>/` | the Wi-Fi station page in LuCI, the SMS app, the battery app … |
| Defaults, scripts and settings baked into the image | `msm89xx/base-files/`, `msm89xx/Makefile` | which programs are installed, what runs at boot |

The one rule that matters: **never edit anything inside the `openwrt/` folder** —
that folder is rebuilt from the folders above on every build, so a change made
there is silently thrown away.

Want to add a patch or package yourself? The full how-to — including the trick
for writing a patch that applies cleanly (write it with `git diff`, never by
hand) and how to check the finished image before flashing — is in the
**Patches & Packaging** guide in the `Docs/` folder of the repository
(`Docs/PATCHES_AND_PACKAGING.md`).

---

## See also

* **[Modem Stability](Modem-Stability)** — the story behind Group B.
* **[Custom Packages](Custom-Packages)** — the userspace tools that go with these.
* The raw patches:
  <https://github.com/akbar-npj/msm8916-openwrt/tree/main/msm89xx/patches>
* The full developer guide: `Docs/PATCHES_AND_PACKAGING.md` in the repository.
