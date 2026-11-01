# Flashing Your Device

This page is a gentle, step-by-step guide to putting this firmware onto your
device. If you want the exhaustive technical reference, see the
[Build & Flashing Reference](Build-and-Flashing-Reference)
and the [main README](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md).

> ⚠️ **Read this first.** Flashing replaces the device's software. Do it wrong and
> you can wipe your device's unique calibration data (IMEI, Wi-Fi MAC, radio
> tuning) — which cannot be regenerated. The project's flash script is designed to
> protect that data **for you**; the danger comes from *ignoring it* and flashing
> partitions by hand.

---

## The one big rule

**Do not flash boot/rootfs partitions by hand on a device that still has stock
Android on it.**

Stock Android and OpenWrt use **completely different partition layouts**, and the
stock layout contains precious per-device data:

* `fsc`, `fsg`, `modemst1`, `modemst2` — modem calibration & IMEI
* `modem` — the baseband firmware
* `persist` — Wi-Fi NVRAM / calibration
* `sec` — security data

Overwrite the partition table carelessly and that data is gone forever. The
**all-in-one flash script** (below) backs all of it up first and restores it
afterwards.

---

## What is EDL mode?

**EDL** = *Emergency Download* mode. It's a low-level Qualcomm mode where the
device waits for a host computer to send it firmware. When the device is in EDL,
your PC sees a USB device with the ID **`05c6:9008`** ("Qualcomm HS-USB QDLoader
9008").

You get into EDL one of four ways:

* **Short the EDL test points** on the board while plugging it into USB
  (hardware method — always works).
* From **stock Android**: `adb reboot edl`.
* From a **running OpenWrt**: `reboot-edl`.
* From **LuCI**: **System → Reboot to EDL** (installed by the `reboot-edl` package; on boards with a recovery partition you also get **System → Reboot to Recovery**).

Check it worked on the host:

```bash
lsusb | grep 05c6:9008
# 05c6:9008 Qualcomm HS-USB QDLoader 9008
```

---

## Step 1 — Get the flash script

The build produces an **all-in-one flash script** next to the firmware image:

```
openwrt/bin/targets/msm89xx/msm8916/msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh
```

You also need the Qualcomm **EDL tool** (`edl` or `qdl`) on your host, and
`python3`. The script uses the device's firmware `.zip` too.

---

## Step 2 — Choose your scenario

The script shows a menu:

```
=== OpenWrt MSM8916 EDL Flash Script ===

  1) Migrate from stock Android to OpenWrt
     (DESTRUCTIVE: repartitions the eMMC, flashes the bootloader, wipes Android)
  2) Update an existing OpenWrt install
     (flashes boot + rootfs only; partition table left untouched)
  3) Repartition an existing OpenWrt install
     (rewrites the GPT, adds misc + recovery, wipes the overlay; boot + rootfs are kept)
  4) Back up the whole device (EDL dump - do this FIRST; named after the device)

Choice [1/2/3/4]:
```

### Before anything — back up the whole device (option 4)

Option **`4`** copies the **entire device** to your computer and writes nothing
to it. Pick one of two styles:

* **full raw image** — `edl rf` → `./<device>-dump.bin`
  (restore later with `edl wf <device>-dump.bin`)
* **partition-wise** — `edl rl` → `./<device>-dump/<part>.bin`
  (restore one partition with `edl w <part> <device>-dump/<part>.bin`)

The dump is **named after the device**: the script asks for a name (or takes
`--device-name`), so a backup from one dongle is never confused with another's.
Copy it somewhere safe — it lives on the device you are about to flash.

If you skip it, the script warns before any destructive step and asks you to
confirm first.

### Scenario 1 — First time (migrating from stock Android)

Pick **`1`**. The script:

1. **Backs up** all the critical per-device partitions (`fsc`, `fsg`, `modemst1`,
   `modemst2`, `modem`, `persist`, `sec`) into a local `saved/` folder.
   Every read is checked — **if any backup fails, the script aborts before
   writing anything**, leaving your device untouched.
2. **Repartitions** the eMMC to the OpenWrt layout.
3. **Flashes** the bootloader pieces (`aboot`, `hyp`, `rpm`, `sbl1`, `tz`).
4. **Installs OpenWrt** (kernel + root filesystem).
5. **Restores** all your backed-up calibration/radio data.
6. **Reboots** into OpenWrt.

### Scenario 2 — Already running OpenWrt

Pick **`2`**. This only touches `boot` + `rootfs` — it never repartitions or
touches the bootloader/radio data. It then asks:

```
Config overlay (rootfs_data):
  y) KEEP  - preserve /etc, packages and the dumped modem/Wi-Fi firmware
  n) ERASE - wipe the overlay for a factory-clean first boot
Keep configuration? [Y/n]:
```

* **KEEP** (default) is like a normal upgrade — your settings survive.
* **ERASE** gives a clean slate (fast; the overlay is reformatted on next boot).

> For a normal upgrade you'll usually use **sysupgrade** instead (next section),
> which is the standard OpenWrt way and preserves your config.

Unattended equivalents:
`./...flash.sh --mode migrate --yes` or
`./...flash.sh --mode update --keep-config --yes`.

---

## Upgrading later (sysupgrade)

> **From r3 on you don't have to download anything by hand.** *System →
> Firmware Upgrade* checks the published manifest, downloads the image for your
> board, verifies its SHA-256 and flashes it — with a **Keep settings** box
> (untick for `sysupgrade -n`). The same thing from the shell:
> `firmware-upgrade check`, then `firmware-upgrade upgrade`. Devices on **r1/r2**
> have no such client and need one manual flash to r3. Details:
> [Releases & Hotfixes](How-Releases-and-Hotfixes-Work).

The manual route still works, and it is exactly what the upgrade page runs:

* **From LuCI:** *System → Backup / Flash Firmware*.
* **From the shell:**

  ```bash
  sysupgrade /tmp/msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-sysupgrade.bin
  ```

Your settings (in the persistent overlay) are kept. Add `-n` to *not* keep them
(factory-clean). The firmware performs a clean service teardown before upgrading,
which avoids a class of reboot/crash problems seen with naive upgrades.

> **Heads-up:** sysupgrade keeps the overlay, so a hand-copied file in
> `/overlay` will keep *shadowing* the newer file from the image. If you've been
> tinkering, see the FAQ.

---

## Recovery

If a flash goes wrong and the device won't boot:

* **Back to EDL** — re-enter EDL (test points if necessary) and re-run the flash
  script in **update** mode.
* **From a running system:** `reboot-edl` (Qualcomm EDL) or `reboot-bootloader`
  (Fastboot). See the [README recovery section](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md#-recovery-and-reboot-modes).

---

## Common mistakes

| Don't… | Why |
| :--- | :--- |
| Flash boot/rootfs by hand onto a stock-Android device | You'll destroy the partition table and your IMEI/calibration |
| Skip the backup step | The `saved/` backup is your only copy of the device's unique data |
| Use `edl e` / `edl ep` to wipe | They silently no-op on this device's loader — the script uses a raw write instead |
| Assume a sysupgrade changes the baseband | It doesn't — the modem firmware lives on a separate partition |

Next: **[The Patches, Explained](The-Patches-Explained)** →
