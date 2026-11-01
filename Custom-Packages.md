# Custom Packages

Besides the standard OpenWrt packages, this project ships a set of its own tools
in [`packages/`](https://github.com/akbar-npj/msm8916-openwrt/tree/main/packages).
They're the glue that makes a generic OpenWrt build into a working 4G modem.

**Legend:** 📦 = included in the firmware image by default ·
⬇️ = optional, install from the feed with `apk add <name>`.

> **Every tool on this page answers `--help`** with its options, the `uci` keys
> it reads and the `logread` tag to watch — e.g. `sim-hotplug --help`,
> `diag-bind --help`, `modem-bearer-watchdog --help`.

---

## Core system services

These make the device *work* as a modem/router. They're running all the time.

### 📦 `rmtfs` — Remote Filesystem service
**What:** a daemon that serves files to the modem processor on request (the modem
asks for things like calibration and, in some cases, storage).
**Why:** without it, the modem can't start or complete its boot.
**Usage:** runs automatically at boot. Nothing to configure.

### 📦 `qrtr` — Qualcomm IPC Router (userspace)
**What:** the library/daemon that lets the AP talk to the modem over Qualcomm's
internal "IPC Router" transport — the channel QMI (modem control) rides on.
**Why:** ModemManager and the carrier/QMI tools need it to reach the modem.
**Usage:** automatic; it's a dependency, not a user tool.

### 📦 `qcom-carrier-autocfg` — SIM carrier auto-provisioning
**What:** the daemon that detects your SIM, matches it to a carrier, writes the
right APN, and brings up the 4G bearer — **live, with no reboot**.
**Why:** makes a fresh SIM "just connect" instead of needing manual APN setup.
**Usage:**
```bash
logread -f -e carrier-autocfg      # watch it work
```
Add unknown carriers in `/etc/qcom-carrier-autocfg/custom-apns.tsv`
(tab-separated; survives upgrades). See the
[README carrier section](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md#-sim-detection-carrier-auto-provisioning--reboot-behavior).

### 📦 `sim-hotplug` — physical SIM swap detection
**What:** notices that the SIM card was physically replaced, re-announces it to
the baseband, forces ModemManager to re-read it, and brings the bearer back up.
**Why:** these sticks have no card-detect line and the modem firmware is built
with hot-swap disabled — it notices a **removal** but never an **insertion**, so
the AP must pulse the `sim_hotplug` line before the modem will look at the slot.
**Usage:** automatic (~15 s end to end). Manual control:
```bash
/etc/init.d/sim-hotplug status
/etc/init.d/sim-hotplug rescan      # force a re-read now
logread -e sim-hotplug
```
Tuning in `/etc/config/sim-hotplug` (`idle_interval`, `active_interval`,
`absent_interval`, `pulse_ms`).

### 📦 `qcom-time-daemon` — QMI time sync (HMUF02-V5 only)
**What:** anchors the modem's clock before LTE attaches.
**Why:** the modem's time base (ATS) must be valid or some network operations
misbehave; this is HMUF02-V5-specific.
**Usage:** automatic on HMUF02-V5. Inspect state at `/etc/qcom-time/ats`.

### 📦 `msm-firmware-dumper` — firmware partition dump utility
**What:** copies the modem/Wi-Fi firmware out of their stock partitions into a
usable location.
**Why:** the firmware lives on the device's own flash; OpenWrt needs to point the
drivers at it. This runs on first boot.
**Usage:** automatic. The dumped firmware is preserved across upgrades.

---

## Modem & DIAG tools

For inspecting and troubleshooting the baseband. Optional — use them when you
need to look "inside" the modem.

### 📦 `diag-efs` — read/write the modem's EFS
**What:** reads (and can write) the modem's EFS — the file system where the modem
keeps its settings, including IMEI and NV items.
**Why:** needed to inspect or repair modem settings.
**Usage:**
```bash
diag-efs ls /              # list EFS root
diag-efs cat /nv/item_files/...
```

### 📦 `diag-logtool` — Qualcomm DIAG log client
**What:** captures the modem's internal log stream (F3 messages) over the DIAG
channel, and can set log masks.
**Why:** the modem's own logs are the only window into its firmware.
**Usage:**
```bash
diag-logtool --help
```

### ⬇️ `ats-probe` — QMI time/ATS probe
**What:** a tiny, **read-only** tool that queries the modem's time counters.
**Why:** diagnostics for time-sync issues; safe because it only reads.
**Usage:** `ats-probe`

### ⬇️ `diag-bind` — bind the DIAG endpoints
**What:** exposes the modem's DIAG channels as device nodes (`/dev/rpmsg0`, …).
**Why:** some DIAG tools need these nodes; a helper for the tools above.
**Usage:** automatic/one-shot.

---

## Bluetooth

### 📦 `bt-ssp-guard` — Secure Simple Pairing feature-bit guard
**What:** checks (and repairs) the single NVM bit that enables modern Bluetooth
pairing.
**Why:** if that bit is ever cleared, pairing silently falls back to legacy PIN
mode and fails.
**Usage:**
```bash
bt-ssp-guard status     # show the feature bit / SSP mode
bt-ssp-guard repair     # check and repair (add --wait to poll for hci0)
```

### 📦 `bt-spp` — Bluetooth Serial Port Profile
**What:** a Bluetooth **serial port** — a paired phone/PC can open a serial
console (or a TCP bridge) to the device.
**Why:** convenient out-of-band access and integration.
**Usage:**
```bash
uci show bt-spp
uci set bt-spp.server.bridge='tcp'
uci set bt-spp.server.tcp_port='5000'
uci commit bt-spp
/etc/init.d/bt-spp restart
```
See the [README Bluetooth section](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md#-bluetooth).

---

## USB & recovery

### 📦 `uci-usb-gadget` — USB gadget manager
**What:** manages what the device's USB port *presents* to the host — Ethernet
(CDC-NCM/ECM), serial (ACM), mass storage, etc.
**Why:** this is how the stick gives you networking + a serial console over the
single USB port.
**Usage:** configured via UCI (`uci show usb_gadget`); the LuCI app is below.

### 📦 `reboot-edl` — reboot into recovery modes
**What:** software trigger to reboot into **EDL** (Qualcomm Emergency Download)
or **Fastboot**.
**Why:** recovery without opening the case or shorting test points.
**Usage:**
```bash
reboot-edl            # into EDL  (USB 05c6:9008)
reboot-bootloader     # into Fastboot
```

---

## Web interface (LuCI) apps

### 📦 `luci-app-sms-manager`
**What:** a LuCI page to read and send **SMS**, run USSD codes and send AT
commands via ModemManager.
**Where:** *Services → SMS* in the web UI.

### 📦 `luci-app-usb-gadget`
**What:** web UI for the USB gadget manager (RNDIS, ECM, NCM, ACM, mass storage).
**Where:** *Network → USB Gadget* (menu location may vary).

### 📦 `luci-app-cpu-perf`
**What:** shows CPU frequency/performance info and lets you tune it.
**Where:** *Status → CPU Performance*.

### 📦 `luci-app-battery`
**What:** battery status, **charge limit** and battery LEDs for the two battery
boards (mifib-v12, mf800b) — a LuCI page with capacity/voltage/temperature/health
and the battery session, the 85 %/80 % charge-limit monitor, the LED monitor, and
`battery-ctl`.
**Where:** *System → Battery*.

### 📦 `luci-app-modem-watchdog`
**What:** web UI for the **modem bearer watchdog** — monitors the data bearer and
recovers the modem (SSR / SIM re-read / zombie nudge) when it gets stuck.
**Where:** *Services → Modem Watchdog*.

### 📦 `luci-app-tailscale`
**What:** web UI for Tailscale (a mesh VPN) — preinstalled, and the
`tailscale` daemon comes with it.

### 📦 `luci-app-wifi-sta`
**What:** web UI for **Station Mode** — the device joins an existing Wi-Fi
network as a client *while still running its own Access Point* (concurrent
AP+STA).
**Where:** *Network → Station Mode*.

### 📦 `luci-app-firmware-upgrade`
**What:** the **in-device firmware upgrade** page — shows the running version,
the published version for this board, the download size and the release notes,
then downloads, SHA-256-verifies and flashes the image. A **Keep settings**
box is ticked by default; untick it for a clean install (`sysupgrade -n`).
**Where:** *System → Firmware Upgrade*.
**Note:** only exists from **r3** on — older images must be flashed to r3 by
hand once. See [Releases & Hotfixes](How-Releases-and-Hotfixes-Work).

### 📦 `msm89xx-firmware-upgrade` — the upgrade engine behind it
**What:** the CLI the page drives. `firmware-upgrade check` prints availability
as JSON, `download` fetches and verifies the image, `apply [--no-keep]` flashes
it, and `upgrade` does all three. Reads `firmware.json`, the manifest the
release pipeline publishes next to the images.

---

## Other

### 🧱 `kmod-nft-queue` + `kmod-ipt-nfqueue` — NFQUEUE (zapret / zapret-manager / steer)

**What:** the kernel side of **NFQUEUE** — handing packets to a userspace program
for inspection or rewriting. Traffic-shaping and DPI-bypass tools need it: they
copy each packet out, decide what to do with it, and put it back.
**Why:** `zapret`, `zapret-manager` and `steer` do not work without it — the
firewall rule loads, but packets are never delivered to the userspace helper.
**Install:** both backends are published in the kmod feed (not pre-installed):

```bash
apk update
apk add kmod-nft-queue kmod-ipt-nfqueue
```

`kmod-nft-queue` is the **nftables** backend (`queue` statement),
`kmod-ipt-nfqueue` the legacy **iptables** one (`-j NFQUEUE`). Install the one
your tool uses — installing both is harmless.

> These are kernel modules, so they must match the running kernel. If you are on
> an older release, flash the current **full image** first — a bare `apk upgrade`
> will not match the kernel ABI.

### 📦 `kmod-sched-bbr` — faster TCP for mobile links
**What:** Google's **BBR** congestion control. Normal TCP slows down only when
packets are lost; on a 4G link that means it fills the carrier's buffers and your
latency spikes (laggy video calls and SSH). BBR measures the link's real speed and
round-trip time and paces traffic to match — lower latency at the same throughput.
**Install:** nothing to install — the module ships in every firmware image and
loads at boot. To use it, run
`sysctl -w net.ipv4.tcp_congestion_control=bbr` (the kernel default stays cubic
until you switch, so nothing changes unless you ask for it).

### ⬇️ `cups` — printing server
**What:** the Common UNIX Printing System server (`cupsd`).
**Why:** optional — turns the device into a tiny print server.
**Usage:** install, then configure via `http://192.168.8.1:631`.

---

## Installing optional packages

The firmware is signed and the feed is hosted on GitHub Pages. To enable it and
install extras:

```bash
cat << 'EOF' > /etc/apk/repositories.d/customfeeds.list
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/targets/msm89xx/msm8916/packages/packages.adb
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/base/packages.adb
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/packages/packages.adb
EOF
apk update
apk add kmod-usb-net-rtl8152     # example: USB Ethernet driver
```

> If `apk update` reports `UNTRUSTED signature`, your device's embedded signing
> key is stale — the `apk-key-refresh` boot service should fix it automatically.
> See the [FAQ](FAQ-and-Troubleshooting).
