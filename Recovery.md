# Recovery Partition

Three boards — **hmuf02v5**, **mf800b**, **mifib-v12** — are built with the
17-partition layout, which appends a **`misc`** (1 MiB) and a **`recovery`**
(16 MiB) partition after the normal rootfs. The recovery partition holds a
self-contained rescue image you can boot into.

> Full detail (layout, key per board, failover counter): [`Docs/RECOVERY/README.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/Docs/RECOVERY/README.md).
> The image itself: [`msm89xx/recovery/README.md`](https://github.com/akbar-npj/msm8916-openwrt/blob/main/msm89xx/recovery/README.md).

## How to enter recovery

| Method | How |
| :-- | :-- |
| **Reset button at power-on** | Hold the reset button while plugging in (mf800b & mifib-v12: GPIO 102, active-low). On hmuf02v5 the same button is also the EDL strap, so it drops to EDL instead. |
| **From a running system** | `reboot-recovery` (or `reboot recovery`), or **System → Reboot to Recovery** in LuCI (only shown when the partition exists). |
| **After 3 failed boots** | `aboot` keeps a counter in `misc`; at 3 it boots recovery instead. A healthy boot clears the counter via `S99recovery-bootcount`. |

The recovery image gives you SSH on `192.168.10.1`, a USB NCM+ACM gadget, a
browser uploader and a Wi-Fi AP (`OpenWrt-Recovery`) — enough to reflash the
boot/rootfs or pull logs.

## Enabling it on an existing install

Adding the partitions is **not** a `sysupgrade` operation — the GPT has to be
rewritten with `flash.sh` (`GPT_RECOVERY=1`) against a device profile that
ships it, plus an `aboot` built with the failover counter and
`recovery-<board>.img` flashed into `recovery`.

> A recovery partition without the patched `aboot` is just dead space — the key
> and the counter both live in `aboot`; `lk2nd` alone cannot boot `p17`.
