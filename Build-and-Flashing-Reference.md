# Build & Flashing Reference

> **Canonical copy.** This is the full technical reference for **building**,
> **flashing** and **releasing** the firmware. The repository file
> `FLASHING_AND_RELEASE_GUIDE.md` is now only a pointer that redirects here.
>
> For a gentler, step-by-step walkthrough aimed at first-time users, see
> **[Flashing Your Device](Flashing-Your-Device)** instead.

---

## 1. Prerequisites & Build Environment

The build is orchestrated using Docker for reproducible compilation.

```bash
# Verify Docker and Git
docker info
git status

# Prepare build tree and sync BSP
./build.sh prepare
```

---

## 2. Building Firmware Images

You can build firmware for individual boards or build all supported boards concurrently:

```bash
# Build all boards in diffconfigs/ (hmuf02v5, ufi001b, ufi003, uz801, uf02, mf800b, mifib-v12)
./build.sh build all

# Or build specific boards individually:
./build.sh build hmuf02v5
./build.sh build ufi001b
./build.sh build uz801
./build.sh build uf02
./build.sh build mf800b

# Clean and rebuild (runs `make clean` before compiling):
./build.sh rebuild hmuf02v5
./build.sh rebuild all
```

All compiled binaries, flash scripts, manifests, and checksums are generated in:
`openwrt/bin/targets/msm89xx/msm8916/`

---

## 3. Building Extra Kernel Modules & CUPS

When building external kernel modules or packages (like CUPS Network Print Server) to match the exact running kernel checksum (`vermagic`):

### Enable Packages in `.config`
```bash
docker compose -f devenv/docker-compose.yml exec -T builder bash -c "
cd /repo/openwrt
cat << 'EOF' >> .config
CONFIG_PACKAGE_kmod-usb-printer=m
CONFIG_PACKAGE_kmod-fs-btrfs=m
CONFIG_PACKAGE_kmod-fs-f2fs=m
CONFIG_PACKAGE_kmod-fs-exfat=m
CONFIG_PACKAGE_kmod-gre=m
CONFIG_PACKAGE_kmod-vxlan=m
CONFIG_PACKAGE_kmod-veth=m
CONFIG_PACKAGE_kmod-bonding=m
CONFIG_PACKAGE_kmod-8021q=m
CONFIG_PACKAGE_kmod-l2tp=m
CONFIG_PACKAGE_kmod-sched-cake=m
CONFIG_PACKAGE_kmod-sched-bbr=m
CONFIG_PACKAGE_kmod-ipt-tproxy=m
CONFIG_PACKAGE_kmod-nft-tproxy=m
EOF
make defconfig
"
```

### Compile Kernel Packages & Package Index
```bash
docker compose -f devenv/docker-compose.yml exec -T builder bash -c "
cd /repo/openwrt
make package/kernel/linux/compile package/index V=s
make package/msm8916/cups/compile package/index V=s
"
```

---

## 4. Setting Up & Deploying Online Feeds (GitHub Pages)

> **This is the manual equivalent of what CI does on its own.** A normal
> release (`build-and-release.yml`) publishes the feed, the `firmware.json`
> manifest and the GitHub release; a package hotfix (`publish-package.yml`)
> rebuilds one package into the existing feed. Run the steps below only when
> reproducing a release by hand. See [Releases & Hotfixes](How-Releases-and-Hotfixes-Work)
> and the repo's [`Docs/RELEASING_FIRMWARE.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/RELEASING_FIRMWARE.md).

OpenWrt 25.x uses `apk` package manager with `packages.adb` binary index databases. We serve them publicly via GitHub Pages on the `gh-pages` branch.

### Sync Packages to GitHub Pages Working Tree
```bash
# Prepare a temporary workspace for gh-pages
rm -rf /tmp/gh-pages-site/releases
mkdir -p /tmp/gh-pages-site/releases/25.12.6/targets/msm89xx/msm8916 /tmp/gh-pages-site/releases/25.12.6/packages

# Copy target kmod packages and generic packages
cp -a openwrt/bin/targets/msm89xx/msm8916/packages /tmp/gh-pages-site/releases/25.12.6/targets/msm89xx/msm8916/
cp -a openwrt/bin/packages/aarch64_generic /tmp/gh-pages-site/releases/25.12.6/packages/

# Commit and push to gh-pages branch
cd /tmp/gh-pages-site
git add -A
git commit -m "feat(repo): update 25.12.6 package repositories and kmod packages"
git push origin gh-pages
```

The online repository becomes instantly available at:
- `https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/targets/msm89xx/msm8916/packages/packages.adb`
- `https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/base/packages.adb`
- `https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/packages/packages.adb`

---

## 5. Packaging & Publishing GitHub Releases

> **CI owns this step.** Pushing a `v*` tag — or dispatching the
> `build-and-release.yml` workflow — builds every board plus the kmods and
> publishes the release automatically (see `Docs/RELEASING_FIRMWARE.md` in the
> repo). The manual commands below are kept for reference and recovery only;
> substitute the current version everywhere.

### Create Offline Kmod Bundle & Calculate Checksums
```bash
cd openwrt/bin/targets/msm89xx/msm8916

# Package offline kmods bundle
tar -czvf kmods-msm8916-25.12.6.tar.gz packages/

# Calculate SHA256 checksums
sha256sum msm8916-openwrt-msm89xx-msm8916-generic-hmuf02v5-* \
          msm8916-openwrt-msm89xx-msm8916-generic-ufi001b-* \
          msm8916-openwrt-msm89xx-msm8916-yiming-uz801v3-* \
          msm8916-openwrt-msm89xx-msm8916-generic-uf02-* \
          kmods-msm8916-25.12.6.tar.gz > sha256sums
```

### Upload All Assets to GitHub Release using `gh` CLI
```bash
gh release upload -R akbar-npj/msm8916-openwrt v25.12.6-r1 \
  msm8916-openwrt-msm89xx-msm8916-generic-hmuf02v5-squashfs-boot.img \
  msm8916-openwrt-msm89xx-msm8916-generic-hmuf02v5-squashfs-system.img \
  msm8916-openwrt-msm89xx-msm8916-generic-hmuf02v5-squashfs-sysupgrade.bin \
  msm8916-openwrt-msm89xx-msm8916-generic-hmuf02v5-firmware.zip \
  msm8916-openwrt-msm89xx-msm8916-generic-ufi001b-squashfs-boot.img \
  msm8916-openwrt-msm89xx-msm8916-generic-ufi001b-squashfs-system.img \
  msm8916-openwrt-msm89xx-msm8916-generic-ufi001b-squashfs-sysupgrade.bin \
  msm8916-openwrt-msm89xx-msm8916-generic-ufi001b-firmware.zip \
  msm8916-openwrt-msm89xx-msm8916-yiming-uz801v3-squashfs-boot.img \
  msm8916-openwrt-msm89xx-msm8916-yiming-uz801v3-squashfs-system.img \
  msm8916-openwrt-msm89xx-msm8916-yiming-uz801v3-squashfs-sysupgrade.bin \
  msm8916-openwrt-msm89xx-msm8916-yiming-uz801v3-firmware.zip \
  msm8916-openwrt-msm89xx-msm8916-generic-uf02-squashfs-boot.img \
  msm8916-openwrt-msm89xx-msm8916-generic-uf02-squashfs-system.img \
  msm8916-openwrt-msm89xx-msm8916-generic-uf02-squashfs-sysupgrade.bin \
  msm8916-openwrt-msm89xx-msm8916-generic-uf02-firmware.zip \
  msm8916-openwrt-msm89xx-msm8916-*-squashfs-gpt_both0.bin \
  msm8916-openwrt-msm89xx-msm8916-*-squashfs-gpt-7405568.bin \
  msm8916-openwrt-msm89xx-msm8916-*-flash.sh \
  kmods-msm8916-25.12.6.tar.gz \
  sha256sums \
  --clobber
```

> **Every release MUST include `*-squashfs-gpt_both0.bin`, `*-squashfs-gpt-7405568.bin` and `*-flash.sh` for each board.**
> The first two are the partition table and its fallback, and together with the flasher they are the
> artifacts required to flash a device **from stock Android** (Scenario A).
> Without them the release is unusable for first-time migration, and a unit with the smaller
> eMMC is refused instead of flashed.

---

## 6. Flashing Firmware to Device

The generated `msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh` offers an interactive menu with four choices — **Backup** (full-device EDL dump, do this first), **Migrate** (stock Android → OpenWrt, Scenario A), **Update** (existing OpenWrt → OpenWrt, Scenario B) and **Repartition** (add the recovery partition to an existing install, Scenario C). Run `./msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh --help` for the non-interactive flags (`--mode backup|migrate|update|repartition`).

### Scenario 0: Back up the whole device first (recommended)

`./...flash.sh --mode backup` (menu `4`) reads the **entire device** over EDL and
writes nothing:

| Method | `edl` command | Output | Restore later with |
| :--- | :--- | :--- | :--- |
| Full raw image | `edl rf` | `./<device>-dump.bin` (whole flash, can be several GB) | `edl wf <device>-dump.bin` |
| Partition-wise | `edl rl` | `./<device>-dump/<part>.bin` per partition | `edl w <part> <device>-dump/<part>.bin` (one) or `edl wl <device>-dump` (all) |

Dumps are **named after the device** so a backup from one unit is never mistaken
for another's: the name comes from `--device-name <name>`, a previously saved
`.flash-device-name`, or a prompt at backup time. Before **migrate**, **update**
or **repartition** the script looks for a dump **for this device** and, unless
`--yes` is passed, refuses to continue without one.

Force the method non-interactively with `--dump-mode full` or
`--dump-mode partitions`; override the partition-wise directory with
`--dump-dir <path>`.

> Copy the dump somewhere safe (PC / USB stick). It lives on the very device you
> are about to flash.

### Scenario A: Migrating from Stock Android to OpenWrt (Mandatory First-Time Flash Script)

> [!CAUTION]
> **Do NOT directly flash individual `boot` and `rootfs` partitions when migrating from stock Android.**
> Stock Android devices have a completely different partition table (GPT) layout, different bootloader/firmware partitions, and critical radio/calibration data (`fsc`, `fsg`, `modemst1`, `modemst2`, `modem`, `persist`, `sec`) that must be preserved. Directly flashing OpenWrt partitions over stock Android will cause bootloops, soft bricks, or permanent loss of IMEI, MAC addresses, and RF calibration.

To migrate from stock Android to OpenWrt safely, **you MUST use the automated flash script** generated during compilation in `openwrt/bin/targets/msm89xx/msm8916/`:

- `msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh` — the flasher (mandatory)
- `msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-gpt_both0.bin` — the OpenWrt GPT partition table
- `msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-gpt-7405568.bin` — the same table for units with the smaller 7,405,568-sector eMMC
- `msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-boot.img` — the kernel/boot image
- `msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-system.img` — the rootfs image
- `msm8916-openwrt-msm89xx-msm8916-<board>-firmware.zip` — `aboot/hyp/rpm/sbl1/tz` blobs flashed by the script

All six are published as GitHub Release assets for every board (see §5). Put them in the
same directory and run the script from there.

#### What the Script Automatically Handles:
1. **Safety Backup**: Backs up all critical device-unique radio/calibration partitions (`fsc`, `fsg`, `modemst1`, `modemst2`, `modem`, `persist`, `sec`) into a local `saved/` directory. Every read is validated; if any backup fails (error, or an empty/short file) the script **aborts before writing anything**, leaving the device untouched.
2. **GPT Repartitioning**: Reads the medium's real sector count first, then flashes the OpenWrt partition table (`*-squashfs-gpt_both0.bin`, or `*-squashfs-gpt-7405568.bin` when the unit has the smaller eMMC) via raw sector writes (`primary.bin`, `backup_entries.bin`, `backup_header.bin`) to repartition the eMMC safely. A table that would end past the last sector is refused before anything is written.
3. **Firmware Extraction & Flashing**: Extracts `aboot.mbn`, `hyp.mbn`, `rpm.mbn`, `sbl1.mbn`, and `tz.mbn` from the board's `*-firmware.zip` and flashes them to the newly repartitioned layout.
4. **OpenWrt Installation**: Flashes the OpenWrt kernel/boot image (`*-squashfs-boot.img`), the rootfs system image (`*-squashfs-system.img`), and wipes `rootfs_data` (fast 2 MiB superblock wipe, reformatted on next boot).
5. **Partition Restoration**: Restores all previously backed-up calibration and radio partitions back to the device.
6. **Automatic Reboot**: Reboots the device straight into OpenWrt (`edl reset`).

#### Step-by-Step Migration Instructions:

1. **Enter Qualcomm Emergency Download (EDL) Mode (9008)**:
   - **Method 1 (Hardware Test Points)**: Short the board's hardware EDL test pad / button to ground while inserting the USB dongle into your computer.
   - **Method 2 (via ADB on Stock Android)**: If ADB is enabled in stock firmware, run:
     ```bash
     adb reboot edl
     ```
   - **Method 3 (from LuCI)**: open **System → Reboot to EDL** (installed by the `reboot-edl` package). On boards with a recovery partition (`hmuf02v5` / `mf800b` / `mifib-v12`) the same menu also offers **System → Reboot to Recovery**.
2. **Verify EDL Connection**:
   Ensure the host recognizes the Qualcomm 9008 USB device:
   ```bash
   lsusb | grep 05c6:9008
   ```
   *Expected output: `Bus XXX Device YYY: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)`*

3. **Run the Automated Flash Script**:
   Navigate to the build target directory and execute the script corresponding to your target board:
   ```bash
   cd openwrt/bin/targets/msm89xx/msm8916

   # Make script executable
   chmod +x msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh

   # Run the flasher (migrate | update | repartition | backup)
   ./msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh
   ```
   *(Replace `<board>` with your target device board name: `generic-hmuf02v5`, `generic-ufi001b`, `generic-ufi003-mb-v02`, `yiming-uz801v3`, `generic-uf02`, `generic-mf800b`, `generic-mifib-v12`, or `generic-uf896`)*

   The script shows an interactive menu. For a first-time migration choose **`1` (Migrate from stock Android to OpenWrt)**:
   ```
   === OpenWrt MSM8916 EDL Flash Script ===

     1) Migrate from stock Android to OpenWrt
        (DESTRUCTIVE: repartitions the eMMC, flashes the bootloader,
         wipes Android)
     2) Update an existing OpenWrt install
        (flashes boot + rootfs only; partition table left untouched)
     3) Repartition an existing OpenWrt install
        (rewrites the GPT, adds misc + recovery, wipes the overlay;
         boot + rootfs are kept)
     4) Back up the whole device (EDL dump - do this FIRST; named after the device)

   Choice [1/2/3/4]:
   ```
   *(For unattended use, `--mode migrate --yes` selects the same path.)*

4. **Confirm the Prompts**:
   The script will verify the required `.img` and `.zip` files, print a loud **destructive-action warning** (type `yes` to proceed), execute the backup, flash all partitions, restore the radio data, and reset the device into OpenWrt.

---

### Scenario B: Flashing / Upgrading a Device Already Running OpenWrt

If your device is **already running OpenWrt**, the OpenWrt GPT layout and bootloader/firmware partitions are already configured. You can use direct EDL flashing or standard Sysupgrade:

#### Option 1: Fast Direct Flash via Qualcomm EDL (9008)
When the device is already partitioned for OpenWrt, the **same all-in-one `*-flash.sh`** handles the update: it flashes only `boot` + `rootfs` and leaves the partition table, bootloader and radio/calibration partitions untouched.

1. Put the device into EDL mode:
   - Run `reboot-edl` from SSH terminal on the device, **OR**
   - Short the board's EDL test pad while plugging into USB, **OR**
   - Open **System → Reboot to EDL** in LuCI (installed by the `reboot-edl` package).
2. Verify EDL mode:
   ```bash
   lsusb | grep 05c6:9008
   ```
3. Run the flasher and choose **`2` (Update an existing OpenWrt install)**:
   ```bash
   cd openwrt/bin/targets/msm89xx/msm8916
   chmod +x msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh
   ./msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh
   ```
   It first confirms the device already has an OpenWrt GPT (`edl printgpt` must list `boot` + `rootfs`); if not, it refuses and points you at Migrate — update mode never writes a partition table.

   It then asks whether to keep or wipe the config overlay:
   ```
   Config overlay (rootfs_data):
     y) KEEP  - preserve /etc, packages and the dumped modem/Wi-Fi firmware
     n) ERASE - wipe the overlay for a factory-clean first boot
                (fast: 2 MiB superblock wipe, reformatted on boot;
                 modem firmware is re-dumped automatically)
   Keep configuration? [Y/n]:
   ```
   - **KEEP** is the default and matches a normal `sysupgrade` (config, packages and `/lib/firmware` are preserved).
   - **ERASE** gives a factory-clean first boot. It is fast: instead of erasing the whole multi-GiB overlay it wipes just the primary ext4 superblock (2 MiB); the boot hook `79-check-rootfs-data` reformats it on the next boot and the modem/Wi-Fi firmware is re-dumped automatically. (The wipe is a raw zero-write — see the manual alternative below for why `edl e`/`edl ep` cannot be used.)

   *(Unattended: `--mode update --keep-config --yes` or `--mode update --erase-config --yes`.)*

4. The script flashes `boot` + `rootfs` (and wipes the overlay if chosen) and reboots with `edl reset`.

> **Prefer `sysupgrade` for routine upgrades** (Option 2/3 below): it is safer and preserves state. Reserve the EDL Update path for recovery or an unbootable device. A KEEP update leaves the entire overlay in place, so stale overlay files can shadow the new rootfs (a known `/lib/modules/*.ko` shadowing incident) — ERASE avoids that.

**Manual alternative** (equivalent to update mode with KEEP):
```bash
edl w boot  openwrt/bin/targets/msm89xx/msm8916/msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-boot.img
edl w rootfs openwrt/bin/targets/msm89xx/msm8916/msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-system.img
# optional: force a factory-clean overlay on next boot.
# NOTE: `edl e`/`edl ep` do NOT work with this device's firehose loader
# (target replies "No storage drive number", nothing is written, yet edl
# still exits 0) — wipe the superblock with a raw write instead:
START=$(( $(edl printgpt | sed -n 's/^rootfs_data:.*Offset 0x\([0-9a-f]*\),.*/\1/p') / 512 ))
dd if=/dev/zero of=/tmp/zeros.bin bs=512 count=4096
edl ws "$START" /tmp/zeros.bin
edl reset
```

#### Option 2: Non-Destructive Sysupgrade (SSH Command Line)
Upgrade live over Wi-Fi or USB ethernet while preserving configurations and network settings:

```bash
# Transfer sysupgrade image to device
scp openwrt/bin/targets/msm89xx/msm8916/msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-sysupgrade.bin root@192.168.8.1:/tmp/sysupgrade.bin

# Perform sysupgrade
ssh root@192.168.8.1 "sysupgrade -v /tmp/sysupgrade.bin"
```

#### Option 3: Non-Destructive Sysupgrade (LuCI Web GUI)
1. Open [http://192.168.8.1](http://192.168.8.1) in your browser.
2. Navigate to **System -> Backup / Flash Firmware -> Flash image...**.
3. Upload `msm8916-openwrt-msm89xx-msm8916-<board>-squashfs-sysupgrade.bin` and click **Continue**.
4. Review the verification screen and click **Flash**. The device will write the new firmware and reboot cleanly.

---

### Scenario C: Repartition an Existing OpenWrt Install (add the recovery partition)

If a device is already running OpenWrt but its image was built **without** the
recovery partition (the 15-partition layout) and you want the rescue partition
described in [Recovery](Recovery), this mode rewrites the GPT to add `misc` +
`recovery` and flashes the rescue image — **without touching `boot`/`rootfs`**.

> **Only applies to boards whose image ships a `recovery` partition.**
> `hmuf02v5`, `mf800b` and `mifib-v12` are built with `GPT_RECOVERY=1`.
> On a board whose image has no `misc` + `recovery` the script aborts *before
> writing anything*, so this mode is a no-op there.

**What it does** (`--mode repartition`, menu `3`):

1. Safety-checks that the GPT really carries `misc` + `recovery` (fails otherwise).
2. Rewrites the GPT and wipes the `rootfs_data` overlay (factory-clean; the same fast 2 MiB superblock wipe as Scenario B `ERASE`).
3. Flashes `recovery-<board>.img` into the new `recovery` partition.
4. Leaves `boot` and `rootfs` untouched.

Because `boot`/`rootfs` are kept, follow a repartition with a normal
**update** (Scenario B, Option 1) if you also want to change the running
firmware:

```bash
./msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh --mode repartition --yes
./msm8916-openwrt-msm89xx-msm8916-<board>-flash.sh --mode update --keep-config --yes
```

The boot-count failover hook (`S99recovery-bootcount`, from `reboot-edl`)
lives in userspace and clears the counter once the system is up; after that the
reset button or `reboot recovery` reaches the rescue image. See
[Recovery](Recovery) for the full layout, the per-board key, and the 3-strike
failover.

---

## 7. Device Configuration & Testing Package Installation

Once the device boots up at `192.168.8.1`:

### 1. Default Access Details
- **IP Address**: `192.168.8.1`
- **SSH**: `ssh root@192.168.8.1` (no password)
- **LuCI Web GUI**: `http://192.168.8.1`
- **Wi-Fi SSID**: `OpenWrt` (2.4 GHz, Open)

### 2. Verify Repository Configuration on Device
Repository configuration is automatically set in `/etc/apk/repositories.d/customfeeds.list`:
```
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/targets/msm89xx/msm8916/packages/packages.adb
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/base/packages.adb
https://akbar-npj.github.io/msm8916-openwrt/releases/25.12.6/packages/aarch64_generic/packages/packages.adb
```

### 3. Update Package Index & Install Drivers / CUPS
```bash
ssh root@192.168.8.1

# Update local package cache
apk update

# Search for any driver or package
apk list 'kmod*'
apk search cups

# Install CUPS Print Server and USB Printer Kernel Driver
apk add cups-daemon cups-client kmod-usb-printer

# Start and enable CUPS service
/etc/init.d/cupsd enable
/etc/init.d/cupsd start

# Install other kernel drivers (e.g. CAKE SQM, BTRFS, etc.)
apk add kmod-sched-cake kmod-fs-btrfs
```

CUPS Web Management interface is accessible at:
👉 **[http://192.168.8.1:631](http://192.168.8.1:631)**
