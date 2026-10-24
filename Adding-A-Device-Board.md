# Adding a New Board (Device)

**In one sentence:** if you have an MSM8916 4G stick or MiFi that this project
doesn't support yet, this page shows you exactly which files to add or edit so
the firmware builds and runs on it — using the real **MF800B** addition as a
worked example.

> This is the plain-English companion to the technical
> [`Docs/ADDING_A_DEVICE_BOARD.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/ADDING_A_DEVICE_BOARD.md)
> in the main repository. Start here for the "why"; go there for the exact
> code templates.

---

## Why this page exists

Every supported device uses the **same Qualcomm chip**, so about 95% of the
firmware is identical across them. "Adding a board" really just means telling
the build system about the few things that differ from one device to the next:

| Piece | What it is (plain English) |
| :--- | :--- |
| **Device tree** | A small description of *how the board is wired* — which GPIO pins drive the LEDs and the reset button, whether there's a battery/charger, etc. Linux reads this at boot. |
| **Build profile** | The recipe that gives your board's image a name and decides which extra software packages get baked in. |
| **Board config** | The saved settings used to *produce* your board's image and its optional driver feed. |
| **LED/button scripts** (sometimes) | Tiny tweaks so the status lights and the power button behave on your specific wiring. |

You almost **never** have to touch the kernel code or the networking setup —
those are shared by every board.

---

## Before you start — gather these facts

You'll need to know a few things about the target hardware. If you don't know
them, you can usually read them from the device's **stock** device tree or by
booting the stock firmware.

| What | Why it's needed | Where to find it |
| :--- | :--- | :--- |
| It really is an **MSM8916** | The whole firmware targets this one chip | Board label / stock firmware |
| It uses the common **`msm8916-ufi`** layout | All current boards share this base wiring | Confirm it boots a ufi-style Linux/Android |
| **LED GPIO pins** (and active-high/low) | The device tree must map them | Stock device tree, or probe the board |
| **Reset button** GPIO + polarity | Drives failsafe + the reset handler | Stock device tree `gpio-keys` node |
| **eMMC size** (in 512-byte sectors) | Sets the disk layout size | `cat /sys/block/mmcblk0/size` on stock |
| **Battery / charger** present? | Decides the battery/charger nodes | Stock device tree |
| **EDL entry method** (test pads / key combo) | You must be able to flash & recover | Look for an `FB` test point |

If your board is *not* a ufi-layout device, the device-tree step gets harder
(different base file, possibly different peripherals). The rest of this page
assumes the common stick / MiFi form factor.

---

## The recipe — one new file and five edits

Here is the complete list, in the order the MF800B pull request did it.

### 1. The device tree — a new kernel patch

Create a patch that adds one new file under the kernel's device-tree directory:

```
msm89xx/patches/8XX-arm64-dts-qcom-add-msm8916-generic-<board>.patch
```

Pick the **next free number in the `8xx` range** (MF800B used `807`; `801` is
already taken by the device-tree Makefile, so don't reuse it). Inside, the patch
adds a `.dts` file that:

* includes the shared `msm8916-ufi.dtsi` base;
* sets a `model` name and a `compatible` string like `"<board>,generic", "qcom,msm8916"`;
* reserves a **ramoops** region (so kernel crashes can be recovered);
* defines your **named LEDs** (the shared base ships generic tri-colour LEDs that you replace);
* defines the **reset button** GPIO;
* sets up the **charger / battery monitor / USB** (the shared base enables two
  mutually-exclusive charger drivers, so disable the one you don't use).

👉 See the actual file as a template:
[`807-arm64-dts-qcom-add-msm8916-generic-mf800b.patch`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/patches/807-arm64-dts-qcom-add-msm8916-generic-mf800b.patch)

> **Tip:** the *first* word of the `compatible` string (e.g. `mf800b,generic`)
> becomes the device's "board name" inside OpenWrt. Several scripts look for it,
> so pick something stable and don't rename it later.

### 2. Register the device tree

The kernel only builds device trees that are listed in its Makefile. Add your
board to the existing patch that maintains that list:

[`msm89xx/patches/801-arm64-dts-qcom-add-devices-makefile.patch`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/patches/801-arm64-dts-qcom-add-devices-makefile.patch)

```diff
+dtb-$(CONFIG_ARCH_QCOM)	+= msm8916-generic-<board>.dtb
```

Forgetting this step is the #1 mistake — the tree exists but is never compiled.

### 3. The build profile

Tell the image builder about your board in
[`msm89xx/image/msm8916.mk`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/image/msm8916.mk).
Add a block that inherits the shared defaults and only overrides what's yours:

```makefile
define Device/generic-<board>
	$(Device/msm8916)
	DEVICE_VENDOR := Generic
	DEVICE_MODEL  := <Board>
	DEVICE_DTS    := msm8916-generic-<board>
	SUPPORTED_DEVICES := <board>,generic
	FILESYSTEMS   := squashfs
	# only if your eMMC size differs from the 4 GB sticks:
	# GPT_TOT_SECTORS := <cat /sys/block/mmcblk0/size>
	DEVICE_PACKAGES := wpad-basic-wolfssl rmtfs uci-usb-gadget \
		block-mount f2fs-tools tar \
		msm-firmware-dumper reboot-edl qcom-carrier-autocfg \
		diag-efs diag-logtool
endef
TARGET_DEVICES += generic-<board>
```

* `DEVICE_DTS` must match the `.dts` filename from step 1.
* `SUPPORTED_DEVICES` must match the device tree `compatible` — if it doesn't,
  future `sysupgrade`s will refuse to apply.
* `GPT_TOT_SECTORS` only needs changing for a different-size eMMC.
* `DEVICE_PACKAGES` starts from the common set; add board-only packages only if
  your board truly needs them (example: `qcom-time-daemon` is HMUF02-V5-only).

### 4. The board configuration — `diffconfigs/<board>`

This file is your board's **saved OpenWrt settings**. The build tool
([`build.sh`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/build.sh))
lists every board by reading this folder, and the release process builds one
image + driver feed per file here.

The easiest path is to copy an existing one and adjust it:

```sh
cp diffconfigs/uf02 diffconfigs/<board>
```

The file already selects the target (`CONFIG_TARGET_msm89xx=y` and
`CONFIG_TARGET_msm89xx_msm8916=y`). Change the **device** line to name *your*
board:

```sh
CONFIG_TARGET_msm89xx_msm8916_DEVICE_generic-<board>=y
```

Keep the failsafe block (`CONFIG_IMAGEOPT` / `CONFIG_PREINITOPT` /
`CONFIG_TARGET_PREINIT_*`) so the 7-second rescue window and the
`192.168.10.1` rescue address stay explicit. The large `=m` section is the
**optional driver feed** — modules built and offered for install but not baked
into the image, so users can `apk add` them on demand. Copy it verbatim; those
modules stay external on purpose.

The rest of the file is deliberately small: every package shared by all boards
(including the whole LuCI web stack) lives in **`DEFAULT_PACKAGES`** in
[`msm89xx/Makefile`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/Makefile),
so a new board needs only the `=m` driver feed, the option symbols, the failsafe
block, the device line and any board-only packages. `./build.sh guard` checks
that the `=m` block stays identical on every board and that no diffconfig
re-selects a default package.

### 5. (Sometimes) LED / button script tweaks

Most runtime scripts are already shared and need no change:

* [`etc/board.d/02_network`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/etc/board.d/02_network)
  — sets up networking; works for every board.
* [`etc/uci-defaults/99-msm89xx-firstboot`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/etc/uci-defaults/99-msm89xx-firstboot)
  — first-boot setup; works for every board.

You only touch these if your hardware really differs:

* [`etc/hotplug.d/ieee80211/99-wifi-led`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/etc/hotplug.d/ieee80211/99-wifi-led)
  — lights a Wi-Fi LED when the radio appears. If your board has no suitable
  LED, add a `case` branch that skips it (MF800B does this).
* [`etc/rc.button/power`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/etc/rc.button/power)
  — powers the device off on a long button press and blinks a "goodbye" LED
  first. If your board names its power/charging LED differently, add it to the
  fallback list.
* Two services already branch on the board name —
  [`lib/himi-ok.sh`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/lib/himi-ok.sh)
  (the modem "HiMI OK" guard, **only** for HiMI-baseband boards) and
  [`usr/sbin/modem-led-monitor`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/base-files/usr/sbin/modem-led-monitor).
  Add your board to those only if it needs them.

### 6. Document it

Add one row to the supported-devices table in
[`README.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/README.md)
so users can find the board.

---

## Build, flash, verify

**Build** (the build tool reads `diffconfigs/<board>` to configure OpenWrt):

```sh
./build.sh list                 # confirm <board> is now listed
./build.sh prepare              # first time only: fetch & prepare the OpenWrt tree
./build.sh guard                # confirm the source tree matches what you edited
./build.sh build <board>        # build the image + driver feed
```

**Flash** (see [Flashing Your Device](Flashing-Your-Device) for the full,
safe method):

```sh
# first time, stock Android -> OpenWrt:
./flash.sh --mode migrate --yes
# later updates:
./flash.sh --mode update --keep-config --yes
```

`flash.sh` automatically backs up the radio/calibration partitions *before*
writing anything, so a failed flash can't brick the modem.

**Verify on the device:**

* `cat /tmp/sysinfo/board_name` → should print `<board>,generic`
* `ls /sys/class/leds/` → your named LEDs are present
* long-press the reset button → the device powers off
* the modem shows up (`mmcli -L`) and the `OpenWrt` Wi-Fi AP broadcasts
* **failsafe:** hold the button ~7 s while connecting USB → you can reach
  `192.168.10.1`

---

## Common mistakes

1. **Forgot to register the device tree** in the Makefile patch (step 2) → the
   tree exists but is never compiled.
2. **Wrong `GPT_TOT_SECTORS`** → set it from `cat /sys/block/mmcblk0/size` if
   your eMMC isn't 4 GB.
3. **LED names don't match the scripts** → the Wi-Fi LED and power-off blink
   look for specific names (`green:wlan`, `green:wan`, `*:power`,
   `*:charging`). Name your LEDs to match, or add a board branch.
4. **`SUPPORTED_DEVICES` ≠ device-tree `compatible`** → `sysupgrade` will
   refuse the new image.
5. **Copied a diffconfig but forgot to change the `DEVICE_*` line** → you build
   the wrong board's image.
6. **HiMI-baseband boards need the `himi-ok` allow-list** in `lib/himi-ok.sh`,
   or the modem-OK guard won't run.

---

## Checklist

- [ ] Device-tree patch `msm89xx/patches/8XX-...-generic-<board>.patch`
  (include `msm8916-ufi.dtsi`, `model` + `compatible`, ramoops, LEDs, button, charger/USB)
- [ ] Device tree registered in `801-...-makefile.patch`
- [ ] Build-profile block in `msm89xx/image/msm8916.mk`
- [ ] `diffconfigs/<board>` (copied from `uf02`, device line fixed)
- [ ] LED/button script tweaks only if hardware differs
- [ ] `README.md` supported-devices row
- [ ] `./build.sh build <board>` succeeds; flash + verify on hardware

---

*Worked example: [PR #2 — MF800B](https://github.com/akbar-npj/msm8916-openwrt/pull/2).*
